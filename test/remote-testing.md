# Remote testing

- **Load when:** deploying a kernel to a test machine or VM, running tests
  on one, or judging and reporting the results.
- **Parameters:** `$MACHINES`, `$ROOT_OK_HOSTS`, `$MACHINE_LOCK`
- **Depends on:** [test/machine-access](../test/machine-access.md),
  [core/validation-scope](../core/validation-scope.md),
  [core/evidence-discipline](../core/evidence-discipline.md),
  [core/waits-and-long-ops](../core/waits-and-long-ops.md),
  [review/kernel-build](../review/kernel-build.md),
  [review/patchset-review](../review/patchset-review.md),
  [test/test-layout](../test/test-layout.md),
  [test/vm-testing](../test/vm-testing.md),
  [debug/crash-debugging](../debug/crash-debugging.md)

Test machines and VMs are treated alike here, as remote machines. How each
is reached is in [test/machine-access](../test/machine-access.md), and
launching a VM in [test/vm-testing](../test/vm-testing.md).

## Always-on rules
- [GATE] Before a kexec, reboot, power cycle or kernel deploy: the console
  record of the boot, a default kernel that still boots, and other
  people's work on the machine
  ([checklist](#before-a-kexec-reboot-power-cycle-or-kernel-deploy)).

## [GATE] Checklist
### Before a kexec, reboot, power cycle or kernel deploy
- [ ] A console monitor for the machine is running and capturing, because
      only the console records a boot or a crash that ssh can't reach
      ([test/machine-access](../test/machine-access.md#console-monitoring)).
- [ ] The machine is free of other people's and other sessions' work
      ([shared machines](#shared-machines)).
- [ ] For a test kernel, the build exited 0 with no errors
      ([review/kernel-build](../review/kernel-build.md)).
- [ ] When the deploy reads the kernel from the shared filesystem, the
      filesystem is mounted on the machine.
- [ ] A test kernel boots by kexec or a one-shot boot entry, never as the
      default
      ([test/machine-access](../test/machine-access.md#booting-a-test-kernel)).

## Checklist
### Before starting a test on a test machine
- [ ] The console monitor is still capturing.
- [ ] The machine runs the kernel just built: `uname -r` and the build
      number in /proc/version match the build. Results from a stale kernel
      prove nothing.
- [ ] When the machine has kdump, the crash kernel is loaded
      ([test/machine-access](../test/machine-access.md#crash-dumps)).
- [ ] The test is a script file, not commands typed inline over ssh.
- [ ] Every binary the test runs, such as a userspace component under test,
      is on the machine and current.

### Before reporting test results
- [ ] The console log was reviewed for the whole duration of the test, for
      OOM, panic, WARNING and BUG.
- [ ] Every output log was copied off the machine. None is left only in the
      machine's /tmp.
- [ ] dmesg saved before the run was diffed against dmesg after it,
      ignoring firmware and device noise such as ACPI, microcode, PCI and
      USB messages.
- [ ] The run log shows no [setup failures](#setup-failures), and the
      positive markers, the messages a successful run must print, written
      down before the run, are all present, with counters that grew in
      proportion to the wall time and the iterations. A test that ran
      nothing also exits 0 with no warnings.
- [ ] Every planned iteration is accounted for as completed, failed or not
      run. A partial run is never reported as a full pass.
- [ ] Material anomalies were triaged from the saved logs. Unresolved causes
      and incomplete cases are reported as such, within the agreed scope.
- [ ] Once no more runs are planned, a machine that the overlay marks as
      expensive to leave idle was powered off if it was used and nobody
      else's work runs on it ([shared machines](#shared-machines)), the
      power-off was confirmed through its power control, and its console
      monitor was stopped.

## Procedure
### Deploying a test kernel
1. Build the kernel on the workstation
   ([review/kernel-build](../review/kernel-build.md#procedure)).
2. Start the console monitor, and mount the shared filesystem if the deploy
   reads the kernel from it, with the mechanisms `$MACHINES` names for the
   machine ([test/machine-access](../test/machine-access.md#reference)).
3. Check [the gate](#before-a-kexec-reboot-power-cycle-or-kernel-deploy),
   then boot the new kernel
   ([test/machine-access](../test/machine-access.md#booting-a-test-kernel)).
4. Watch the console log for the boot to finish, which is more reliable
   than polling ssh. Then restore what the boot lost, as the same section
   lists, and check the kernel version and build number.
5. When a test kernel hangs the machine, handle the stall first
   ([debug/crash-debugging](../debug/crash-debugging.md#machine-stall)).
   Then bring the machine back on its default kernel, by a reboot from the
   crash kernel or a power reset
   ([test/machine-access](../test/machine-access.md#power-control)) under
   [its gate](../debug/crash-debugging.md#before-a-power-reset), and kexec
   again.

### Running a test
1. Write the test as a script file in the test directory
   ([test/test-layout](../test/test-layout.md#directories)). One-off
   commands, such as a survey, a package install or `uname -r`, run
   directly over ssh. Never edit a script while a machine runs it, because
   bash reads a script as it runs and executes the edited text.
2. Run a smoke test of a few seconds first, which catches flag, config and
   path errors. Then run phase by phase, checking each result before
   starting the next.
3. A run that fits in one foreground shell call may stay in the
   foreground, with its output in a file on the machine. Run anything
   longer detached on the machine, so that it survives a dropped ssh
   connection and a lost agent session. Start it with `setsid -f` through
   bash, never with `&` ([remote shells](#remote-shells)), and log the
   launch itself to the result directory, because an error before the
   script's own logging starts is lost otherwise. The script writes its
   PID and its output there too
   ([test/test-layout](../test/test-layout.md#script-conventions)):

   ```
   ssh box1 'bash -c "setsid -f nohup bash <script> </dev/null >><result-dir>/launch.log 2>&1"'
   ```

4. Check on the run with the deadlines of
   [core/waits-and-long-ops](../core/waits-and-long-ops.md#procedure). On
   every check, confirm that the console monitor still captures and read
   the tail of its log for OOM, panic, BUG, WARNING and the subsystem's
   error messages. On any of them, stop the run and diagnose from the
   console first.
5. When ssh hangs or the run makes no progress, follow the machine stall
   procedure in
   [debug/crash-debugging](../debug/crash-debugging.md#machine-stall).
6. For several runs, copy each run's logs off the machine and check them as
   [the checklist](#before-reporting-test-results) lists while the next
   run executes, never a batch of unwatched runs. Each check decides
   whether to continue, adjust or stop.
7. Triage anomalies run by run: inspect that run's logs and report material
   differences. Stop the affected runs on an invalid setup, and on a kernel
   fault as [core/validation-scope](../core/validation-scope.md#reference)
   requires. Whether an unexplained anomaly needs its cause traced follows
   [core/evidence-discipline](../core/evidence-discipline.md#how-much-proof-a-task-needs).
8. Verify [the checklist](#before-reporting-test-results), then report the
   results in the reply with the log directory. Write no journal, report
   file or write-up in the plan or result directories unless the user asks
   for one.

### VM functional tests in a sub-agent
1. Run functional and regression tests on a VM in a sub-agent, never
   inline, so that the boot, poll and run cycle stays out of the main
   context.
2. Give the sub-agent the VM's ssh target, the expected kernel build
   number, the binaries to sync into the VM
   ([test/vm-testing](../test/vm-testing.md#getting-fresh-binaries-into-the-vm)),
   the path of the test script, the oracle grep (KASAN, lockdep, WARN), and
   whether to power the VM off when done.
3. The sub-agent runs the test as [running a test](#running-a-test) says:
   in the foreground when it fits in one shell call, detached otherwise.
4. It reports the literal PASS, FAIL and TOTAL lines and the full result of
   the oracle scan.

## Reference
### Test machines
- Reboot, kexec, restart or power-cycle a dedicated test machine or VM in
  `$ROOT_OK_HOSTS` without asking, including a VM left from an earlier
  session. [The gate](#before-a-kexec-reboot-power-cycle-or-kernel-deploy)
  still applies. A machine that hung or crashed goes through the
  [machine stall procedure](../debug/crash-debugging.md#machine-stall)
  first, and its power reset through
  [the power reset gate](../debug/crash-debugging.md#before-a-power-reset).
- Keep files that must survive on a test machine in a persistent
  directory, never in /tmp, which a reboot or kexec clears.

### Shared machines
A test machine may serve other people, or other sessions of the same user,
at the same time. Before an action that takes the machine away or loads
it, look for their work:
- logged-in users, with `who`
- long-running processes, such as test scripts and their harnesses,
  schedulers under test, model-check batches and builds, with `ps -eo
  pid,etime,args`
- the working directories those leave behind, such as a model checker's
  state directory
- recent activity in the console log

When something is running that the agent didn't start, stop and ask the
user, naming what runs and since when. Never kill another session's
process or VM. The overlay names what usually runs on each machine.

A scan sees only what runs at that moment: another session can deploy a
kernel or start a run between the scan and the test. With `$MACHINE_LOCK`
set, a per-machine lock arbitrates the machines between agent sessions and
takes the place of the scan:
- Take the machine's lock before the first access, power-on and console
  capture included, take it again before every step, which renews it and
  fails once another session holds it, and release it when the task is
  done with the machine.
- The lock lives on the workstation, not on the machine, because a kexec
  or a power-off would lose it there, and a dead machine is when
  arbitration matters most. It belongs to the agent session and lapses
  when that session exits, the workstation reboots or its idle lease runs
  out, so that no failure strands a machine. A run longer than the lease
  takes a longer one or renews it from its poll loop.
- Held by another session: use another machine or wait. Break a lock only
  when the user says so.
- A session that takes over an expired lease from a live session tells
  that session, or the user when it can't, so that the lapse isn't silent.
  The session told stops touching the machine and takes the lock again
  before any further use.
- After taking a lock another session held since, check the running
  kernel, the shared mount and kdump again before use.

### Remote shells
- A test machine's login shell may not be bash. Run bash syntax over ssh,
  such as an environment prefix (`FOO=x cmd`), `$?`, or `&&` chains with
  redirects, through `ssh box1 'bash -c "..."'`.
- A process that inherits SIGINT blocked or ignored doesn't stop on
  `kill -INT` unless it installs its own handler, and a harness that waits
  for it to stop hangs. Some login shells start background jobs with SIGINT
  and SIGQUIT blocked. Bash without job control, as in `bash -c` and in
  scripts, starts every `&` command with both ignored, which includes a
  component that a test script starts with `&`.
- So start detached work with `setsid -f` through bash, never with `&`,
  neither as `ssh box1 '<script> &'` nor inside `bash -c`, and check that
  bit 0x2 (SIGINT) is clear in both `SigBlk` and `SigIgn` of the PID the
  script wrote: `ssh box1 "grep -E '^Sig(Blk|Ign)' /proc/<pid>/status"`.
  nohup adds only bit 0x1 (SIGHUP) to `SigIgn`.
- Run ssh and copy commands that finish in seconds in the foreground, not
  as background tasks.

### Logs and data
- Never truncate or overwrite (`>`) a log of a running or crashed system.
  Append (`>>`), or copy it aside with a timestamp first. Console, test and
  dmesg logs of a hung system can't be regenerated.
- Keep the full logs of every run, such as the test's output, dmesg and
  phase markers, not only pass or fail, each run in its own file
  ([test/test-layout](../test/test-layout.md#result-directories)).
- Test scripts print as they go, per test and per phase, never only at the
  end, so that a kill or a crash leaves the data so far.
- Take the results of earlier runs from their log files, never from a
  summary earlier in the conversation.
- Strip ANSI color codes from logs before grepping them:
  `sed 's/\x1b\[[0-9;]*m//g'`.

### Setup failures
A broken test that runs nothing also exits 0 with an empty WARN grep. Grep
the run log for setup failures as well:

```
No such file|command not found|Permission denied|cannot access|Failed to|Error:|fatal:|line [0-9]+:
```

### Test design
- Keep workloads running between iterations, and start and stop only the
  component under test. Restarting the workloads adds delays and misses
  races.
- For scheduler tests, use a workload that switches context often, such as
  the stress-ng context or switch stressors. CPU-bound workers schedule too
  rarely.
- A rare race may need 20 to 50 iterations or more
  ([core/validation-scope](../core/validation-scope.md#procedure)). Log the
  completed iterations and report the coverage they give.
- Tests and their harness go into the milestone review of the work they
  test
  ([review/patchset-review](../review/patchset-review.md#running-a-milestone-review)).

## Customization
- This module's overlay lists which machines to power off after use and
  the persistent directory on each.
- The overlay records what the user authorized on each test machine, such
  as read-write access to the shared trees. Don't ask again within that
  scope.
