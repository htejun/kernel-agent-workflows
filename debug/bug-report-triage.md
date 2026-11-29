# Bug report triage

- **Load when:** investigating a reported kernel issue: a bug report, a CI
  or bot finding, or a batch of AI-generated findings.
- **Parameters:** `$SCRATCH`
- **Depends on:** [core/evidence-discipline](../core/evidence-discipline.md),
  [patches/patch-descriptions](../patches/patch-descriptions.md),
  [patches/commit-tags](../patches/commit-tags.md),
  [submit/patchset-posting](../submit/patchset-posting.md),
  [test/vm-testing](../test/vm-testing.md),
  [debug/event-tracing](../debug/event-tracing.md)

This module turns one bug report or a batch of findings into verdicts, and
turns the confirmed, reachable bugs into a patchset with a reproducer for
every patch.

## Always-on rules
- Code inspection alone never confirms a reported bug: a report can quote
  the right code and still rest on one misread line, so a fix needs a
  runtime signal that fires before it and is gone after it.

## Checklist
### Before posting a fix patchset from a triage
- [ ] Each patch has a Tier A or Tier B reproducer, or is flagged as Tier C
      in the cover letter ([Reproducer tiers](#reproducer-tiers)).
- [ ] The verification table lists each patch's tier, its signal before the
      fix and its silence after the fix, because reviewers rely on it.
- [ ] The posting gate of
      [submit/patchset-posting](../submit/patchset-posting.md#before-posting-a-patch-or-patchset)
      passes as well.

## Procedure
Take the findings one at a time, even when the user asked for a fix
patchset over the whole batch: present each with its [verdict](#verdicts)
and wait for the user's confirmation, because a reproducer and a fix built
on a wrong verdict are wasted. A reproducer that comes together quickly
needs no separate go-ahead. When it stretches out, with long setup, many
attempts or machine time, check in with the user.

### Intake
For a batch:
- Read it once and build a flat table of number, subject, claimed severity,
  area and proposed fix, before validating anything. Note recurring themes,
  such as five claims about one global pointer: claims in one theme often
  share one root cause, or one misreading.
- Reuse a finding's own reproducer before writing one. A log in which that
  reproducer doesn't trigger the bug is a strong hint that the claim is
  suspect.
- First-pass checks can fan out to parallel sub-agents, given the verbatim
  finding text and told to verify against the current source, not the
  report's excerpts. Their verdicts only pick the claims that need your own
  close reading.
- Keep a table of every finding, its verdict and its one-line reason in
  `$SCRATCH/<batch>/outcomes.md`, current as the work goes, so the user can
  audit it at any time.

### Verifying
Start with the cheap checks:
- Do the cited line numbers match the named function? Invented claims drift
  on line numbers.
- Does the claimed race need an object freed and reallocated between two
  adjacent statements? It can't be while the path holds a lock that the
  free path also takes, and an RCU-deferred free can't complete while the
  path is in an RCU read-side section or runs with preemption or IRQs
  disabled.
- For an init-order claim, when can each path run? Catches: a function
  claimed broken at init that can't run until much later in boot, and init
  code claimed to race with code that runs only after SMP bring-up, BPF
  program attach or full RCU setup.
- Does the claim hedge on reachability ("latent", "could become a bug if",
  "depends on link order", "may be exploitable in a future config")? It is
  [unreachable](#verdicts) at once.

Then, for each claim still open, in this order:
1. Read the function and its surroundings in the current source, found by a
   fresh search, not through the report's excerpt.
2. Expand every macro on the path. Catches: a wrapper macro whose expansion
   drops the argument the report calls unguarded, the most common false
   positive in one large batch.
3. List every caller and check whether each one already establishes the
   missing precondition: a held lock, a NULL check, an RCU read-side
   section.
4. Check that the invariant the report cites exists, for example as a
   `lockdep_assert_held()`, and that some call site breaks it. Reports
   invent invariants.
5. Search the subsystem's validation, registration and attach code for the
   flags the claim needs. Catches: a flag combination that a validation
   check rejects with -EINVAL.
6. Check that the path exists in a configuration that can be built
   ([core/evidence-discipline](../core/evidence-discipline.md#stating-a-cause)).
   Catches: a claim that needs `CONFIG_Y=n` while `CONFIG_Y` is a
   `def_bool y` that is on whenever `CONFIG_X` is set.
7. For a race on a flag, check whether the flag only ever flips one way.
   Catches: a racy `WARN_ON_ONCE()` read of such a flag, which is benign
   and needs a `data_race()` annotation at most, not a fix.

### Reproducing and fixing
1. For a reachable claim, build a [reproducer](#reproducers) and run it in
   a VM ([test/vm-testing](../test/vm-testing.md)). Trace the claimed path
   with a probe of its exact events, such as the remote operation that
   empties a queue or the wakeup that never comes
   ([debug/event-tracing](../debug/event-tracing.md#choosing-a-tool)): a
   symptom alone proves only the symptom
   ([core/evidence-discipline](../core/evidence-discipline.md#what-counts-as-evidence)).
2. When a reproducer keeps failing, suspect the premise, not the technique.
   Stop varying the test and reread the source for the validation check,
   the precondition or the macro that drops the argument. Widen the window
   only if the premise survives and the window is merely narrow. Otherwise
   the verdict becomes suspect.
3. Match the fix to the shape of the bug: no structural rewrite for a
   missing guard, and no `READ_ONCE()` for missing locking
   ([Bug patterns](#bug-patterns)). Put one bug in one patch, even when two
   fixes touch the same file.
4. Write no kernel patch for a problem outside the kernel's responsibility,
   such as kfunc locking checks against BPF programs that misuse them, or a
   caller that the contract rules out. The kernel only has to stay
   internally consistent.
5. Show the user the result before and after the fix and record the
   reproducer's [tier](#reproducer-tiers).

### Posting
Write each description as
[patches/patch-descriptions](../patches/patch-descriptions.md#by-kind-of-patch)
gives for a fix for a reported bug, credit the reporter with Reported-by:
([patches/commit-tags](../patches/commit-tags.md#attribution-tags)), and
post per
[submit/patchset-posting](../submit/patchset-posting.md#posting-a-patchset)
after the [checklist](#before-posting-a-fix-patchset-from-a-triage).

## Reference
### Verdicts
The reading gives a verdict, and only a reproducer that fires on the base
kernel confirms a bug.
- reachable: the claim survives every check and a caller reaches the path
  today. It goes on to a reproducer, and into the patchset once the fix
  silences that reproducer.
- unreachable: the claim survives every check, but no caller reaches the
  path today, or only a configuration that is hard to build does. It gets
  no reproducer and no defensive-only fix, because a fix for a path nobody
  reaches fixes no bug: an unwind path that leaves a dangling pointer no
  caller dereferences. Report it as deferred. A real bug that is trivial to
  fix when the code is next touched is deferred the same way.
- suspect: the checks settle nothing, or the reproducer never fired. Plan a
  deeper read, an experiment or another reproducer angle, and ship no fix.
- disproved: record in one sentence the validation check, guard or init
  path the report missed.

### Report formats
AI-generated findings come as one markdown file with a section per finding,
or as a directory per finding that can also hold a reproducer and its
output. A finding cites a file, a line and code excerpts, and proposes a
fix. A batch of dozens ranges from real high-severity bugs to confident
fabrications.

### Reproducers
A reproducer produces a kernel-visible signal on the base kernel and none
with the fix. Its injections may change when a path runs, never what it
does, because a forced state proves only the forcing. Allowed:
- `udelay()` or `usleep_range()` to widen a race window, gated by a
  `module_param` knob.
- A `pr_warn()` that fires only when the bad state is detected.
- BPF kfuncs that observe the suspect state or count reads of it.
- Relaxed thresholds that make the racing path run more often, such as a
  lower load-balancing threshold or a shorter timer interval.

Never allowed: reassigning tasks or fields, skipping validation checks,
flipping a branch, or setting a field the way the real code never sets it. A
reproducer that needs one is invalid, and the claim is suspect. When
widening the window can't trigger a race, say that the fix is preventive
instead of fabricating a trigger.

Signals that count: an oops, a lockdep splat, a `WARN_ON_ONCE()`, a KCSAN
or KASAN report, a refcount asymmetry counter such as 0 of 3 release calls
before the fix and 3 of 3 after, or an injected detection `pr_warn()` with N
hits before the fix and none after.

Pick the debug configs by the bug shape instead of turning everything on:
- `CONFIG_KCSAN` for data races. Exclude unrelated noisy functions with the
  KCSAN report filter in debugfs. Virtio queues are common offenders.
- `CONFIG_PROVE_LOCKING` for lock-order and lock-held claims.
- `CONFIG_KASAN` and `CONFIG_DEBUG_OBJECTS` for memory-safety and
  object-lifetime claims.
- A preemptible kernel, which brings preemptible RCU. Some races show up
  only there.

### Reproducer tiers
- Tier A: an observable kernel symptom fires before the fix and is gone
  after it, on the same VM with the same workload.
- Tier B: the unsafe path demonstrably runs before the fix, shown by a
  counter or a printk hit, and is demonstrably rejected after it, shown by
  the guard firing. The race or the corruption itself isn't observed.
- Tier C: the structural change is demonstrated, but no symptom fired, such
  as two distinct pointers showing that an object is now per-instance.

State the tier of each patch. Never blur the tiers: if most patches show the
symptom gone and a few only show the guard firing, say so.

### Bug patterns
- A lock invariant broken from a timer or softirq: a function that must
  hold a lock while it modifies some state is called from a timer or softirq
  holding a different instance of that lock. Check periodic callbacks that
  modify cross-CPU state.
- An out-of-bounds table index: an array sized by its initializer is
  indexed by an enum or an offset with more values than it has entries.
  Fix: size the table with the last enum value and add a `BUILD_BUG_ON()`.
- Mismatched config guards: setup under `CONFIG_X` and teardown under
  `CONFIG_Y`. Fix: enumerate all four combinations of the two symbols and
  decide for each helper whether it needs `#ifdef X`, `#ifdef Y`,
  `#if X || Y` or no guard. Fix all the related guards in the same patch.
- A benign data race, where a stale value is allowed, takes `READ_ONCE()`,
  `WRITE_ONCE()` or `data_race()`. They only silence the tooling and never
  fix missing locking around an invariant that spans several fields.
