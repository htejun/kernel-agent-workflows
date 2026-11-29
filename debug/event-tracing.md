# Event tracing

- **Load when:** instrumenting the kernel with kprobes, bpftrace, probe stubs
  or an in-kernel trace ring, including to catch a rare event with its
  history.
- **Parameters:** `$SCRATCH`
- **Depends on:** [core/evidence-discipline](../core/evidence-discipline.md)

For a rare event in a high-rate stream, each CPU keeps its recent events in
a ring, and a check at the moment of the event dumps the rings. Dumps are
analyzed round by round until one operation explains the symptom.

## Checklist
### Before trusting probe data
- [ ] Every probe target is in the running kernel's `/proc/kallsyms`. On a
      VM, check inside the guest, because the guest may run a different
      build.
- [ ] For a new probe stub, `nm vmlinux` shows the symbol and the
      disassembly shows the arguments loaded before each call
      ([probe stubs](#probe-stubs)).
- [ ] A probe with zero hits was checked with the ftrace function tracer,
      which tells a broken probe from a function that never runs.
- [ ] bpftrace prints the data that matters from `interval` probes, not only
      from `END` ([bpftrace notes](#bpftrace-notes)).
- [ ] bpftrace ring cursors are keyed by the current CPU and written only
      from kprobe or tracepoint probes, and kernel ring cursors follow
      [ring cursors](#ring-cursors).

## Procedure
When kernel behavior needs a causal answer, add probes and read the data
instead of reasoning from incomplete data: a probe round takes minutes.
Debug probes, trace rings and triggers go in a separate debug commit that
is never posted or merged. A broken probe loses or corrupts data without an
error, so run the [checklist](#before-trusting-probe-data) before reading
any.

### Set up a trigger ring
1. Check that a trigger ring fits ([choosing a tool](#choosing-a-tool)).
2. Define the trigger in one sentence: "dump when X happens". The check runs
   on every event, so make it one comparison. Examples:
   - a cpumask check fails on a dispatch path
   - a task stays queued for more than 1ms without exiting
   - a CPU runs its idle task for more than 5s while it has runnable tasks
3. Seed the [hypothesis ledger](#round-report) with every candidate
   explanation.
4. Record one event for every state transition that any hypothesis depends
   on: for a scheduler latency problem that spans queue changes, context
   switches, IRQs, softirqs, IPIs and cpuidle. Over-instrument from the
   start, because each added probe costs a rebuild.
5. Make each record readable on its own: a timestamp, an event code listed
   in an enum at the top of the debug commit, the pid for filtering, and two
   event-specific arguments holding the state a hypothesis depends on, such
   as the queue length, the state flags or a mask. "Was the queue empty at
   insert?" has no answer if the record left out the length.
6. Add the probes as [probe stubs](#probe-stubs), and the ring and its dump
   from the templates in [ref/trace-ring](../ref/trace-ring.md), under the
   rules in [dump path and timebase](#dump-path-and-timebase). Starting from
   an earlier investigation's debug commit and renaming its events is
   faster than writing one. Save each trace off the test machine, under
   `$SCRATCH`, so that it survives a crash.
7. Run a workload that reproduces the problem often enough for many rounds.
   If the trigger rarely fires, fix the trigger or the workload before
   adding instrumentation.
8. [Analyze the dump](#analyze-a-dump), write the
   [round report](#round-report), rebuild with the next probes and repeat
   from step 7 until [declare a root cause](#declare-a-root-cause) holds. A
   round that neither narrows the gap nor decides a hypothesis was aimed
   wrong.
9. Carry working instrumentation forward. Read the earlier rounds' scripts
   and dumps before writing a new script, and add the new probes to them or
   run a new tracer next to the old ones, never in place of one that works,
   because the live hypotheses still need what the earlier probes record.
10. If the user keeps an investigation log, add one entry per round: the
    dump excerpt, the dead hypotheses, the next probe and why. End the log
    with the debug commits inlined verbatim, so that they survive branch
    rewrites.

### Analyze a dump
1. Filter out the events that behave as designed, such as exiting tasks
   that take a shortcut path, with one-line filters, and work on the rest.
2. Extract the observed facts before reasoning, as the
   [round report](#round-report) requires.
3. Cluster by timestamp. Outliers on several CPUs that resolve at the same
   moment share one system-wide cause, such as an SMI, a console write or a
   stalled lock holder. Outliers spread evenly in time are per-task.
4. Identify the gap: the start event, the end event and the duration. Count
   the events of each type inside it. Zero poll-exit events during an
   alleged idle-poll stall is a strong lead. A gap whose event mix matches
   the rest of the trace is not the problem.
5. Update the [ledger](#round-report): decide entries, add the ones the data
   suggests, and check it for drift.
6. Check every finding against a run that lacks the suspected cause: with
   no instrumentation on the suspect path, with the workload parameter that
   the hypothesis depends on changed, or on another machine or boot
   configuration to catch hardware and firmware effects.
7. Only then choose the next probes. A probe either narrows a gap, with
   probes at the entry, the exit and every sub-function of the function
   that holds it, or tells live hypotheses apart. Never add a probe for
   general coverage.

When the trigger fires many times, give each dump to a sub-agent with a
short protocol, such as "classify as A, B or C and report the timestamps and
fields that decided it", and aggregate the results yourself.

### Declare a root cause
Declare a root cause only when all of these hold. Otherwise report the data
and the cause as unknown.
- The current round's ledger has exactly one ALIVE entry.
- That entry names one primitive operation as the cause, such as one slow
  console write ([pitfalls](#pitfalls)).
- A dump shows that operation's behavior directly. Being the last entry left
  from the seed list, or "nothing else fits", doesn't count. An A/B run that
  flips the symptom, or timing that matches the operation's physical
  parameters, corroborates what the dump shows and never replaces it
  ([core/evidence-discipline](../core/evidence-discipline.md#what-counts-as-evidence)).

## Reference
### Choosing a tool
A trigger ring fits when all four hold:
- The event rate is too high to log every event (millions per second).
- The interesting case is a rare outlier, failure or unexpected path.
- Code in the kernel or in BPF can detect the deviation when it happens.
- The history leading up to the deviation matters, not only the deviation.

Otherwise a simpler tool fits:
- Low event rate: tracepoints or kprobes that print each event.
- No detectable trigger: histograms or `perf record`.
- Only the event itself matters: the ftrace function tracer, filtered to the
  function.

### bpftrace or in-kernel
Start with bpftrace. It needs no rebuild, and it attaches to any function
that is not inlined or on the kprobe blacklist, and to probe stubs added in
a quick debug commit.

Switch to an in-kernel ring in a debug commit when:
- bpftrace perturbs the measurement: the outlier depends on latency or
  disappears when bpftrace stops ([pitfalls](#pitfalls)).
- The code paths are out of BPF's reach, such as parts of the idle loop and
  of cpuidle, IRQ-disabled regions without a probeable function, or early
  boot.
- The data must survive a crash of the test machine. With kdump, drgn reads
  the ring from the vmcore. With `ftrace_dump_on_oops`, an oops prints the
  trace buffer to the console.
- The dump must happen atomically with the triggering event, in the same
  context under the runqueue lock or with IRQs off.

### Round report
What may be claimed from a dump is governed by
[core/evidence-discipline](../core/evidence-discipline.md#what-counts-as-evidence).
The round report applies it by keeping data and reasoning apart:

- OBSERVED holds facts, each quoting the dump line it rests on, never a
  paraphrase. INFERRED holds reasoning from those facts, including every
  sentence with "likely", "consistent with" or "points to". Nothing moves
  from INFERRED to OBSERVED without new data that shows it directly. A gap
  in the data is a probe target, never a place for "it must be X".
- The ledger lists every candidate explanation in one sentence with its
  decisive observable: the event, or its absence, that a dump would show.
  "The reschedule IPI entry is absent on the target CPU within 100us of the
  matching `smp_send_reschedule()`" is a hypothesis. "Something in the idle
  path is broken" has no decisive observable, so refine or reject it.
- An entry is ALIVE, DEAD or MERGED into a finer entry, and leaves the
  ledger only as DEAD or MERGED, citing the dump line that decided it.
  Without the ledger, one candidate gets confirmed while the others are
  never ruled out.
- Each round adds the entries the data suggests: from gaps, from surprising
  or absent events, from paths that were not probed, and from splitting a
  coarse entry into entries tied to specific call sites. When every entry
  is DEAD, the set was incomplete.
- The investigation is drifting when the ledger only shrinks or holds only
  seed entries (the candidates were pruned, not investigated), or when an
  entry stays ALIVE across rounds with no probe aimed at its decisive
  observable. Add entries from the dump, and aim a probe at the entry or
  downgrade it.

```
Round N: <trigger in one sentence>, dump <file>
OBSERVED
- cpu=3 ts=... ev=... pid=... a1=... a2=...: <what the line shows>
INFERRED
- <reasoning, naming the OBSERVED lines it uses>
LEDGER
- H1 <one sentence>. Decisive: <event or absence>. ALIVE | DEAD | MERGED into Hn (<dump line>)
GAP
- <start event> -> <end event>, <duration>
NEXT PROBES
- <probe>: narrows <gap> | separates H1 from H2
```

### Probe stubs
A probe stub is an empty `__weak noinline` function that bpftrace or a
kprobe attaches to. An empty `static noinline` function loses its calls,
because the compiler sees no side effects. A `__weak` body can be replaced
at link time, so the compiler keeps the calls. `bpf_rstat_flush()` in
kernel/cgroup/rstat.c is an example.

```c
/* the prototype silences -Wmissing-prototypes */
void foo_dbg_my_event(struct task_struct *p, int cpu, u64 val);

__weak noinline void foo_dbg_my_event(struct task_struct *p, int cpu, u64 val)
{
}

/* at the point of interest */
foo_dbg_my_event(p, cpu, val);
```

- Name stubs `<subsys>_dbg_<event>`, so that one grep of `/proc/kallsyms`
  finds all of them.
- Pass all relevant state, such as the task, the CPU, flags and counters,
  which bpftrace reads without further kernel changes. Pack booleans into
  one u32 reason bitfield documented above the stub.
- Place stubs at every decision point, lock boundary and state transition
  on the path.
- Stubs only observe. They have no side effects and no conditionals that
  change control flow.

Verify after every rebuild. For a probe with zero hits, trace the function
with ftrace: hits there mean the kprobe is broken, and no hits mean the
function never runs.

```sh
nm vmlinux | grep foo_dbg_my_event                          # the symbol exists
objdump -d vmlinux | grep -B 10 'call.*foo_dbg_my_event'    # rdi, rsi, rdx... loaded on x86-64
grep foo_dbg_ /proc/kallsyms                                # on the running kernel
echo foo_dbg_my_event > /sys/kernel/tracing/set_ftrace_filter
echo function > /sys/kernel/tracing/current_tracer
```

### Ring cursors
Two writers that share a cursor must not interleave, or their slots collide
and the ring becomes unreadable.

- bpftrace `++` on a map is not atomic. Key the cursor by the current CPU
  and use kprobe or tracepoint probes, which don't nest on one CPU
  (`bpf_prog_active`, kernel/trace/bpf_trace.c). Raw tracepoint probes can
  nest from IRQ context and collide, and a nested kprobe is dropped
  silently.
- Kernel: `this_cpu_inc_return()` is safe against preemption by itself,
  but the task can migrate between it and the `this_cpu_ptr()` lookup of
  the slot. Hot paths under a runqueue lock or with IRQs off are fine.
  Elsewhere, wrap the pair in `preempt_disable()` and `preempt_enable()`.
- Writing another CPU's ring needs an atomic cursor such as
  `atomic_inc_return()` on a per-CPU variable.
- The cursor points at the next slot to write. The oldest entry is at
  `(ri + 0) & MASK` and the newest at `(ri - 1) & MASK`. Print from the
  cursor forward for chronological order.

### bpftrace notes
- Maps and `$` variables need one type across every probe. Cast
  everything, with `(uint64)` the safest. Mixing a kprobe's u64 `arg0` with
  a tracepoint's s32 `args->pid` fails to load with a confusing error.
- Literals default to int64, so `@map % literal` is int64. Write
  `(uint64)(@ri[$cpu] & 31)` instead of `@ri[$cpu] % 32`.
- SIGKILL skips `END`, so `END` is best effort. Print histograms and rings
  from `interval:s:N` probes. In long runs, print progress there too, so
  that the output so far survives a kill or a crash.
- To stop bpftrace from a script, send SIGINT to its PID, give `END` a few
  seconds, then send SIGKILL, and set a flag so that the cleanup trap
  doesn't signal it again. Use the PID, because `pkill bpftrace` hits every
  bpftrace on the machine.

### Dump path and timebase
- Dump every online CPU's ring, never only the current CPU's: the trigger
  often fires on one CPU while the bug is on another.
- Stop recording after the first trigger. Otherwise a trigger that fires
  often lets the rings overwrite the first hit's history before it is read;
  tightening the trigger or enlarging the ring also helps. A plain flag is
  enough: a concurrent second trigger can pass it, and the worst case is
  two interleaved dumps. Use cmpxchg only if concurrent triggers turn out
  to be common.
- Dump with `trace_printk()`, which writes straight into the ftrace ring
  buffer and is safe under the runqueue lock. `printk()` is not: releasing
  the console lock wakes a waiter, and the wakeup takes the runqueue lock.
  The scheduler uses `printk_deferred()` under the runqueue lock for that
  reason (kernel/sched/core.c).
- `bpf_ktime_get_ns()` and `ktime_get_ns()` read the same monotonic clock,
  and `bpf_printk()` and `trace_printk()` write to the same ftrace buffer.
  Records from BPF and from kernel probes therefore merge into one timeline
  when sorted on their timestamp field. A BPF-side record looks like
  `bpf_printk("EVENT pid=%d val=%d ts=%llu", p->pid, val, bpf_ktime_get_ns())`.
- The default ftrace buffer is 1408 KB per CPU and can truncate a large
  dump. Raise it with the `trace_buf_size=` boot parameter or by writing
  `buffer_size_kb` in tracefs.
- Reading the `trace` file doesn't stop tracing unless the `pause-on-trace`
  option is set, which is off by default. With it set, or with tracing
  switched off by hand around a read, the events of that gap are lost and a
  later read shows no overrun for it. A second read of a paused buffer once
  cost a full investigation of a test failure that wasn't real, so leave
  the option off, or read each buffer once per run.

## Pitfalls
- Instrumentation perturbs what it measures. bpftrace probes on scheduler
  hot paths once made the investigated stall about 25 times more frequent,
  which is why [analyze a dump](#analyze-a-dump) reruns without them.
- Console output stalls the CPU that prints it. A printk, warning or WARN_ON
  to a 115200-baud serial console with IRQs disabled blocks for about 87us
  per byte, so an 85-byte warning takes about 7.4ms. Before chasing
  multi-millisecond stalls on a machine with a serial console, check how
  much the kernel logged during the run, and consider booting with `quiet`
  or with the console on ttynull.
- Rate-limited printks such as `pr_warn_ratelimited()` print a burst and
  then go quiet. A cluster of about ten warnings followed by silence is the
  rate limit, not the condition going away.
