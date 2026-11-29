# Crash debugging

- **Load when:** a test machine or VM hangs, stalls or crashes, or a crash
  dump is to be triggered, saved or analyzed.
- **Parameters:** `$MACHINES`, `$SCRATCH`
- **Depends on:** [test/machine-access](../test/machine-access.md),
  [test/remote-testing](../test/remote-testing.md),
  [test/vm-testing](../test/vm-testing.md)

## Always-on rules
- [GATE] Before triggering a crash with SysRq-c: the crash ends the running
  kernel, and only the console log and the dump keep its state
  ([checklist](#before-triggering-a-crash-with-sysrq-c)).
- [GATE] Before a power reset: it destroys the state that explains the
  failure ([checklist](#before-a-power-reset)).

## [GATE] Checklist
### Before triggering a crash with SysRq-c
- [ ] The console monitor is running and capturing
      ([test/machine-access](../test/machine-access.md#console-monitoring)).
- [ ] kdump is loaded
      ([test/machine-access](../test/machine-access.md#crash-dumps)).
      Without it, SysRq-c is a [power reset](#power-resets).
- [ ] When the key goes through the console, kernel.sysrq allows it
      ([SysRq keys](#sysrq-through-the-console)).

### Before a power reset
- [ ] The console log was saved and reviewed.
- [ ] A crash dump was captured, or a crash can't be triggered because the
      machine is fully dead.
- [ ] The user explicitly accepted losing the diagnostic data.

## Checklist
### Before analyzing a crash dump
- [ ] The vmcore is valid and readable: `drgn -c <vmcore>` opens it without
      an error.
- [ ] The vmlinux is from the same build as the crashed kernel. A
      mismatched one gives wrong types and stacks without an error.
- [ ] dmesg was extracted from the vmcore as the first step.

## Procedure
### Machine stall
When ssh hangs or a run on a test machine makes no progress:

1. Read the console log first: a panic, an RCU stall, a soft lockup or a
   hung task report.
2. Only if a BPF scheduler (sched_ext) is running: send SysRq-S, which
   ejects it, and watch the console. If the machine recovers, kill the load
   generators with SIGKILL. Go on only when the machine stays unresponsive.
3. Trigger SysRq-c, never a power reset: SysRq-c keeps the hung machine's
   state through kdump, and a power reset destroys it. Send it through
   /proc/sysrq-trigger when a shell still answers, otherwise through the
   console ([SysRq keys](#sysrq-through-the-console)).
4. Watch the console log while the crash kernel boots, instead of waiting
   a fixed time. A distribution's kdump service may save the dump and
   reboot by itself. Then copy the dump from the service's dump directory
   and skip to step 6.
5. When the crash kernel stays up, log in over ssh and save the dump to the
   machine's persistent directory
   ([test/remote-testing](../test/remote-testing.md#test-machines)). A
   vmcore can't be replaced.

   ```
   makedumpfile -c -d 31 /proc/vmcore <dir>/vmcore-$(date +%Y%m%d-%H%M%S).dmp
   ```

   `-d 31` drops zero, cache, user and free pages. Without makedumpfile,
   `cp /proc/vmcore <dir>/vmcore.raw` saves an uncompressed copy.
6. Copy the dump to `$SCRATCH` on the workstation, and reboot the machine
   only after that.
7. [Analyze the dump](#analyzing-a-crash-dump). The key questions: where
   the tasks are stuck, which run queues hold them, what the stall
   watchdogs reported, and which locks are held.

kdump and kernel.sysrq are set up before the test starts
([test/machine-access](../test/machine-access.md#crash-dumps)): a hung
machine can't load or change them.

### Analyzing a crash dump
1. Run drgn directly, with no wrapper:
   `drgn -c <vmcore> -s <vmlinux> -e '<python>'`. drgn's Linux helpers,
   such as `per_cpu()` and `print_dmesg()`, are in scope.
2. Extract dmesg first and find the CPU that panicked in it.
3. Get each CPU's backtrace through the task running on it.
4. For a lock that a CPU waits on, read its owner CPU.
5. Scan every CPU's backtrace for the paths of interest, and every task's
   for stuck tasks, such as tasks with mutex or rwsem frames.

The idioms for each step are in [drgn notes](#drgn-notes).

### QEMU guest memory dumps
For a hung VM, dump the guest's memory through the QEMU monitor and analyze
it like a vmcore.

1. The VM must have been started with a monitor socket
   ([test/vm-testing](../test/vm-testing.md#monitor-socket)).
2. On a kernel without KASAN, run `dump-guest-memory -p <file>` with the
   file under `$SCRATCH`. It writes an ELF dump with paging.
3. On a KASAN kernel, `-p` walks the KASAN shadow page tables for minutes
   and leaves a 0-byte file. Run a plain `dump-guest-memory <file>`
   instead. With `-device vmcoreinfo` given when QEMU started, it dumps in
   seconds and drgn reads it. Without vmcoreinfo a plain dump may be
   unusable, which is why `-p` stays the choice on other kernels.
4. Analyze it with drgn and the vmlinux of the build the VM ran.

## Reference
### Power resets
The power reset gate covers a power or IPMI reset and anything else that
drops the running state of a hung or crashed machine. SysRq-c without kdump
loaded is one of them: it drops the state and saves nothing.

### SysRq through the console
Send a key with the mechanism `$MACHINES` names for the machine
([test/machine-access](../test/machine-access.md#sending-sysrq)), which
also says which mechanisms kernel.sysrq applies to. A value of 1 enables
every key. As a bitmask, it must include the dump bit (8) for SysRq-c and
the nice bit (0x100) for SysRq-S. systemd's default of 16 blocks both.

### drgn notes
- `prog.stack_trace(N)` is the backtrace of the task with PID N, never of
  CPU N. For CPU N, take the task running there:

  ```
  prog.stack_trace(per_cpu(prog["runqueues"], 15).curr)
  ```

- dmesg: `print_dmesg()` prints it. `get_printk_records()` returns records
  whose message is the `.text` attribute, never `r["text"]`, and it holds
  bytes that need decoding:

  ```
  for r in get_printk_records(): print(r.text.decode("utf-8", errors="replace"))
  ```

- Lock owners: with CONFIG_DEBUG_SPINLOCK, a raw spinlock records its
  owner CPU:

  ```
  Object(prog, "raw_spinlock_t", address=0xaddr).owner_cpu
  ```

- Scanning: walk the CPUs or the tasks and check each backtrace's frames:

  ```
  for cpu in for_each_online_cpu(): st = prog.stack_trace(per_cpu(prog["runqueues"], cpu).curr)
  for t in prog.threads(): frames = [str(f) for f in t.stack_trace()]
  ```

- rhashtable: bit 0 of a bucket pointer is a lock bit. Mask it off, and a
  bucket that is then NULL is empty. Follow the chain until a pointer with
  bit 0 set, the nulls marker, and get each object from its `rhash_head`
  with `container_of()`.
- A vmcore is the state after the panic. CPUs may have moved on from a
  deadlock by the time the dump was taken.

### Bug reports
For a userspace crash, systemd's coredumpctl gives the backtrace, with
symbols from the distribution's debuginfod server set in `DEBUGINFOD_URLS`:

```
coredumpctl debug <pid> -A "-batch -ex 'bt full'" > bt.txt 2>&1
```

A report built from a crash keeps what happened apart from any analysis
([core/evidence-discipline](../core/evidence-discipline.md)): exact
versions, exact timestamps, messages quoted verbatim, and where the
reporter searched for duplicates. If an AI assisted with the report, the
report says so.
