# Trace ring templates

Templates for [debug/event-tracing](../debug/event-tracing.md): an in-kernel
per-CPU trace ring with a trigger and dump, the same ring in bpftrace, and
one-liners for checking probes. The rules they follow (cursors, the dump
path, stopping after the first trigger) are in that module.

## In-kernel ring

Add this to the target source file in the debug commit. Size the ring to
hold the history a hypothesis needs within the memory budget; the size is a
power of 2.

```c
#define DBG_RING_SIZE   64      /* a power of 2 */
#define DBG_RING_MASK   (DBG_RING_SIZE - 1)

enum dbg_ev {
        EV_INSERT = 1,          /* a1=queue id, a2=queue length */
        EV_REMOVE,              /* a1=queue id, a2=queue length */
        EV_RESCHED,             /* a1=target cpu, a2=reason */
        /* one per observable state transition */
        EV_TRIGGER,             /* a1=observed delta, a2=pid */
};

struct dbg_event {
        u64 ts;
        u32 ev;
        u32 pid;
        u64 a1;
        u64 a2;
};

struct dbg_ring {
        u32 ri;                 /* next slot to write */
        struct dbg_event ev[DBG_RING_SIZE];
};

static DEFINE_PER_CPU(struct dbg_ring, dbg_ring);
static bool dbg_done;           /* set by the first dump */

/* call with preemption disabled, see "Ring cursors" in debug/event-tracing */
static __always_inline void dbg_record(u32 ev, u32 pid, u64 a1, u64 a2)
{
        struct dbg_event *e;
        u32 idx;

        if (dbg_done)
                return;
        idx = this_cpu_inc_return(dbg_ring.ri) - 1;
        e = &this_cpu_ptr(&dbg_ring)->ev[idx & DBG_RING_MASK];
        e->ts = ktime_get_ns();
        e->ev = ev;
        e->pid = pid;
        e->a1 = a1;
        e->a2 = a2;
}

/* one stub per event kind, or call dbg_record() directly if per-site kprobes don't matter */
void foo_dbg_insert(u32 pid, u64 queue_id, u64 queue_len);
__weak noinline void foo_dbg_insert(u32 pid, u64 queue_id, u64 queue_len)
{
        dbg_record(EV_INSERT, pid, queue_id, queue_len);
}

/*
 * Dump every online CPU's ring, oldest entry first. The dbg_done test is not atomic: a
 * concurrent second trigger can pass it, see "Dump path and timebase" in debug/event-tracing.
 */
void foo_dbg_trigger_dump(u32 pid, u64 delta);
__weak noinline void foo_dbg_trigger_dump(u32 pid, u64 delta)
{
        int cpu, i;

        if (dbg_done)
                return;
        dbg_done = true;

        trace_printk("TRIGGER pid=%u delta=%llu\n", pid, delta);
        for_each_online_cpu(cpu) {
                struct dbg_ring *r = per_cpu_ptr(&dbg_ring, cpu);
                u32 ri = READ_ONCE(r->ri);

                for (i = 0; i < DBG_RING_SIZE; i++) {
                        struct dbg_event *e = &r->ev[(ri + i) & DBG_RING_MASK];

                        if (!e->ts)
                                continue;
                        trace_printk("cpu=%d ts=%llu ev=%u pid=%u a1=0x%llx a2=0x%llx\n",
                                     cpu, e->ts, e->ev, e->pid, e->a1, e->a2);
                }
        }
}

/* in the hot path, at each transition */
foo_dbg_insert(p->pid, queue_id, queue_len);

/* in the hot path, the trigger evaluated on every relevant event */
delta = ktime_get_ns() - queued_at;
if (unlikely(delta > NSEC_PER_MSEC && !(p->flags & PF_EXITING)))
        foo_dbg_trigger_dump(p->pid, delta);
```

Read the dump back to the agent's machine and merge every CPU's records
into one timeline, then narrow it to the pid that fired the trigger:

```sh
ssh box1 cat /sys/kernel/tracing/trace > "$SCRATCH/<topic>/dump.log"
grep ' ts=' "$SCRATCH/<topic>/dump.log" |
        sed -E 's/.* ts=([0-9]+) .*/\1 &/' | sort -n | cut -d' ' -f2- \
        > "$SCRATCH/<topic>/timeline.log"
pid=$(grep -o 'TRIGGER pid=[0-9]*' "$SCRATCH/<topic>/dump.log" | head -1 | cut -d= -f2)
grep " pid=$pid " "$SCRATCH/<topic>/timeline.log"
```

## bpftrace ring

A cross-CPU ring with an outlier trigger. It records events from a
hot-path function and, on trigger, prints every CPU's ring and exits. The
ring size is a power of 2, and RMASK is the size minus 1. Add one handler
like the first per probed function, each with its own event code.

```
#!/usr/bin/bpftrace

kprobe:some_hot_function {
        $cpu = (uint64)cpu;
        $idx = (uint64)((++@ri[$cpu] - 1) & 31);        // RMASK = 31
        @r_ts[$cpu, $idx] = nsecs;
        @r_ev[$cpu, $idx] = 1;
        @r_pid[$cpu, $idx] = pid;
        @r_a1[$cpu, $idx] = arg0;
        @r_a2[$cpu, $idx] = arg1;
}

// the trigger: arg0 = start timestamp, arg1 = pid
kprobe:outlier_detector /!@dumped/ {
        $delta = nsecs - arg0;
        if ($delta > 1000000) {
                @dumped = 1;
                printf("OUTLIER pid=%d delta=%ld ns\n", arg1, $delta);
                $cpu = (uint64)0;
                // unroll() needs a constant and silently skips CPUs at or above it
                unroll(8) {
                        $i = (uint64)0;
                        unroll(32) {    // the ring size
                                printf("cpu=%ld i=%ld ts=%ld ev=%ld pid=%ld a1=%lx a2=%lx\n",
                                       $cpu, $i, @r_ts[$cpu, $i], @r_ev[$cpu, $i],
                                       @r_pid[$cpu, $i], @r_a1[$cpu, $i], @r_a2[$cpu, $i]);
                                $i++;
                        }
                        $cpu++;
                }
                exit();
        }
}

// periodic output, since END may not run
interval:s:60 { printf("alive\n"); }
```

Set the outer `unroll()` to the number of CPUs. Run the script and merge
every CPU's records into one timeline:

```sh
ssh box1 bpftrace <path>/ring.bt > "$SCRATCH/<topic>/ring.log" 2>&1
grep '^cpu=' "$SCRATCH/<topic>/ring.log" |
        sed -E 's/.* ts=([0-9]+) .*/\1 &/' | sort -n | cut -d' ' -f2-
```

## One-liners

For checking probes before building a ring:

```sh
# events per second
bpftrace -e 'kprobe:foo_dbg_my_event { @cnt++; } interval:s:1 { print(@cnt); clear(@cnt); }'
# hits for one command name
bpftrace -e 'kprobe:foo_dbg_my_event { $p = (struct task_struct *)arg0;
        if ($p->comm == "stress-ng") { printf("pid=%d cpu=%d val=%llu\n", $p->pid, arg1, arg2); } }'
```
