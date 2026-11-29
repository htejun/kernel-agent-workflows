# Formal model checks

- **Load when:** `$FORMAL_MODEL` is `on` and a patchset adds or changes a
  protocol in which concurrent contexts coordinate through shared state, or
  the user asks for a TLA+ model or a herd7 litmus test.
- **Parameters:** `$FORMAL_MODEL`, `$MODEL_CHECKER`, `$MODEL_CHECK_HOST`,
  `$PLAN_DIR`, `$SCRATCH`
- **Depends on:** [core/evidence-discipline](../core/evidence-discipline.md),
  [core/validation-scope](../core/validation-scope.md),
  [core/waits-and-long-ops](../core/waits-and-long-ops.md),
  [patches/patch-descriptions](../patches/patch-descriptions.md),
  [patches/cover-letters](../patches/cover-letters.md)

The agent translates the protocol's C into a PlusCal model, and a model
checker checks every interleaving of it
([checkers](#choosing-the-checker)).

## Checklist
### Before trusting a model result
- [ ] The model was written from the C code paths, not from the patch
      description. A list next to it names every abstraction: what was
      dropped, what was merged into one step, and which constants bound it.
      Each entry of the form "X always leads to Y" names the C lines that
      make it true and was checked against them.
- [ ] The model failed a falsification run before its pass counted: with
      the protective mechanism removed (the lock, the check, the order of
      two steps), the model checker reported a violation whose trace reads
      like the bug the mechanism prevents. A weak model passes anything.
- [ ] The exhaustive run is recorded with its constants, distinct states,
      depth and wall time. A sampled or bounded run, such as `-simulate`,
      can find bugs but is never a pass, and the report says "sampled".
- [ ] Every counterexample replays on the C: each step maps to a C line
      and the context executing it. A step with no C counterpart, or words
      that change together in the model and separately in the C or the
      reverse, is a model defect, not a finding.
- [ ] The report states the sequential-consistency assumption. Ordering
      claims went to [herd7](#memory-ordering-with-herd7) or are marked
      UNKNOWN.

## Procedure
1. Decide whether the patchset needs a model by the
   [trigger](#when-a-patchset-needs-a-model). Reviewers name the candidate
   protocols. After the review round, the main agent or one dedicated
   sub-agent writes the model.
2. Pick the actors and the shared words. Each concurrent context is one
   process, and the shared state is the set of words they read or write in
   the protocol. Everything else is process-local or dropped. A variable
   earns its place only when leaving it out hides an interleaving, because
   each variable multiplies the state space.
3. Abstract the data.
   - Identities are model values (`CPUS = {p1, p2}`, `TASKS = {t1, t2,
     t3}`), never integers, so that `SYMMETRY` can collapse permutations.
   - Counters are bounded, with a `MAXVAL` and a wrapping increment, or
     with a `CONSTRAINT` that stops exploring past the bound.
   - A multi-field word is a record, such as `[locked |-> FALSE, pending
     |-> FALSE, tail |-> NoCPU]`. Read or write it as one value where the C
     does so atomically, and as separate fields where it doesn't.
   - A per-CPU array is a function `[c \in CPUS |-> ...]`, a queue is a
     set or a sequence depending on whether order matters, and a
     pointer-linked structure is a function over a small set of addresses.
4. Translate the code paths, following the C control flow. Start from the
   [crib](#pluscal-crib).
   - Write each atomic, such as cmpxchg(), xchg(), atomic_inc() or
     fetch_or(), as a macro. A macro can't contain labels, so it stays one
     step.
   - A spinlock is `await ~l; l := TRUE;` and `l := FALSE;`.
   - Interrupt enable state is a per-CPU flag. An interrupt is either a
     separate process that `await`s the flag, or an `either { call irq(); }
     or { skip; }` branch at every point where one can land.
   - Nondeterministic choices, such as which task runs next, whether a
     trylock succeeds or whether a timer fires, are `either`/`or` or `with
     (x \in S)`. Timing, such as a sleep, is a nondeterministic step too,
     never a value.
   - Put a label at every access to a shared word and nowhere else, by
     hand: `pcal -label` adds a minimal labeling that hides interleavings.
     This is the coarsest grain with one shared access per step. It keeps
     the state space small, and every interleaving of the shared accesses
     still exists in the model. The labels are the model's central claim,
     so a reviewer checks them first.
   - Exception: a lock acquire or release may share a step with the first
     or last access of its critical section, because no other process can
     touch the protected words in between. This doesn't hold when some
     process reads the lock word without taking the lock, as
     spin_is_locked() does.
   - A notification that a waiter relies on for progress, such as a
     resched, a kick, a wakeup, an IPI or an irq_work, is modeled from the
     code that consumes it, never assumed. Find in the C where it is
     raised, where it is cleared and where the woken work reads the shared
     state, and model all three in the code's order. A model that clears it
     before the work, where the code clears it after, keeps the ones raised
     during the work that the code loses: `__schedule()` clears
     need_resched after the whole pick, and a model that consumed the flag
     first hid a hang that a reviewer then found on the posted patchset.
     Every lock release between the work's read and the clear is a window,
     outside the patch too.
5. State the properties.
   - Always include `TypeInv`, which says every variable is in its value
     set. It catches translation slips.
   - State the patch's correctness claim as a state predicate: mutual
     exclusion over `pc` (`~(pc[a] = "cs" /\ pc[b] = "cs")`), "no free
     while referenced" (`count = 0 =>` no task points at it), "at most one
     owner". An invariant true by construction, the end state as an
     invariant, or a property that restates the implementation is vacuous,
     and the falsification run exposes it.
   - An `assert` inside a step checks what the code assumes at that point.
   - A history variable checks a concurrent structure: keep an abstract
     copy, such as a plain `queue`, update it in the same step as the real
     linearization point, and assert that the concrete result matches.
     Model devices such as `pc` and history variables are never
     implementation state.
   - Progress claims, such as "every waiter eventually proceeds", are
     `PROPERTIES` with `~>` on `fair` processes. Check them separately and
     last.
6. Translate and parse until both are clean
   ([commands](#running-the-checker)). Then read the generated TLA+ for the
   steps that matter: which variables each action changes, where each
   `await` landed, and what `UNCHANGED` covers.
7. Run the [falsification](#before-trusting-a-model-result) before the
   exhaustive runs, because it takes seconds. A knob constant such as
   `LOCKED` makes the two runs one cfg apart.
8. Run exhaustively, small first: two actors, then three, with symmetry on
   the identity sets and constraints on the counters. Review models stay at
   two or three actors and finish in minutes, within the review's effort
   budget ([core/validation-scope](../core/validation-scope.md)). A larger
   model is a separate task with its own budget. Add liveness only when the
   claim is about progress, and expect it to take orders of magnitude
   longer. If the size that matters is out of reach, TLC's `-simulate
   -depth N` samples random behaviors.
9. Clean up each run as soon as its result is recorded
   ([cleanup](#cleanup)).
10. Replay every trace on the C. TLC's `-difftrace` prints only what
    changed in each step. A trace that fails the replay means the model is
    wrong: fix it and rerun. Report one that replays with the interleaving
    written out, labeled "model-derived, replayed on the code", never as an
    observed failure
    ([core/evidence-discipline](../core/evidence-discipline.md)).
11. Record and report. Store the model as `$PLAN_DIR/tla/<topic>.tla` with
    its cfgs. Add a paragraph to the plan notes: what was modeled, the
    abstractions, the constants, the falsification run, the distinct
    states and the result. The review report has one line per model, or a
    "model: no" line with the reason when the patchset needs none, so that
    a skipped check is visible:

    ```
    model: yes <protocol>: <actors and constants>, <N> distinct states, depth <D>, <time>;
      falsified by removing <mechanism>; sequential consistency assumed
    model: no <reason>
    ```

    Patch descriptions and cover letters mention the model only as
    [patches/patch-descriptions](../patches/patch-descriptions.md#what-stays-out)
    and [patches/cover-letters](../patches/cover-letters.md#testing-summary)
    allow.

## Reference

### When a patchset needs a model

A patchset needs a model when any of these holds:

- It adds or changes a protocol in which two or more actors coordinate
  through shared state, and the correctness argument spans more than one
  step of more than one actor. Actors are CPUs, tasks, hardirq or softirq
  contexts, a BPF program against the kernel, or a userspace sampler
  against the kernel. Typical shapes are enable or disable counting paired
  against the state the disable path can see, refcount handoff, ownership
  or claim-flag queues, state machines with transitions from more than one
  context, lockless single-word schemes
  ([code/kernel-idioms](../code/kernel-idioms.md#lockless-is-for-one-word))
  justified by step order ("A can't observe X because B checks Y first"),
  and generation or rollover schemes.
- A reviewer reports an interleaving it can't settle by reading, or two
  reviewers disagree about one.
- The user asks for a model.

A patchset doesn't need a model for:

- pure refactors and code moves
- state touched only inside one lock's critical sections, because the lock
  makes the protocol single-actor at the model level
- data structure or arithmetic changes with no concurrent transitions
- memory-ordering questions, which are
  [herd7 litmus tests](#memory-ordering-with-herd7)
- anything whose state space is a whole subsystem. The model is the
  protocol slice and nothing else. Modeling a whole scheduler path is the
  known anti-pattern.

### PlusCal crib

Copy this model as the starting point for a new one. It has per-actor
loops, lock macros, a knob constant for the falsification run, a type
invariant, a counter constraint and a symmetry set. With `LOCKED = FALSE`,
the model checker reports `SnapInv` violated: the sampler reads the new
value and the old counter between the writer's two stores.

```
---- MODULE pairsnap ----
\* Per-CPU writers advance a pair of words (val, seq) together, and a sampler
\* snapshots one CPU's pair. LOCKED = FALSE must violate SnapInv.
EXTENDS Naturals, Sequences, FiniteSets, TLC

CONSTANTS CPUS,         \* set of model values, such as {p1, p2}
          RD,           \* model value naming the sampler process
          MAXCNT,       \* bound on the counters, keeps the state space finite
          LOCKED        \* TRUE: writer and sampler take the per-CPU lock

ASSUME /\ MAXCNT \in Nat \ {0}
       /\ LOCKED \in BOOLEAN

(* --algorithm pairsnap {
variables
        val = [c \in CPUS |-> 0];
        seq = [c \in CPUS |-> 0];
        lock = [c \in CPUS |-> FALSE];
        snap = [cpu |-> 0, val |-> 0, seq |-> 0];

define {
        TypeInv == /\ val \in [CPUS -> 0..MAXCNT]
                   /\ seq \in [CPUS -> 0..MAXCNT]
                   /\ lock \in [CPUS -> BOOLEAN]
        \* the pair advances together, so a consistent snapshot has val = seq
        SnapInv == pc[RD] = "rd_check" => snap.val = snap.seq
        Constr == \A c \in CPUS : seq[c] < MAXCNT
        Perms == Permutations(CPUS)
}

macro spin_lock(l) { await ~l; l := TRUE; }
macro spin_unlock(l) { l := FALSE; }

fair process (writer \in CPUS)
{
w_loop: while (TRUE) {
                if (LOCKED) spin_lock(lock[self]);
w_val:          val[self] := val[self] + 1;
w_seq:          seq[self] := seq[self] + 1;
                if (LOCKED) spin_unlock(lock[self]);
        }
}

fair process (sampler = RD)
{
rd_loop: while (TRUE) {
                with (c \in CPUS) snap.cpu := c;
                if (LOCKED) spin_lock(lock[snap.cpu]);
rd_val:         snap.val := val[snap.cpu];
rd_seq:         snap.seq := seq[snap.cpu];
                if (LOCKED) spin_unlock(lock[snap.cpu]);
rd_check:       skip;
        }
}
} *)
\* BEGIN TRANSLATION
\* END TRANSLATION
====
```

The next snippet makes cmpxchg() a macro and retries it in a procedure. It
assumes a global `owner` and a model value `NoCPU`.

```
macro cmpxchg(v, old, new, ret) { ret := v; if (v = old) v := new; }

procedure claim()
        variable seen = NoCPU;
{
cl_try: cmpxchg(owner, NoCPU, self, seen);
        if (seen # NoCPU) goto cl_try;
cl_ret: return;
}

fair process (cpu \in CPUS)
{
loop:   while (TRUE) {
                call claim();
cs:             skip;
rel:            owner := NoCPU;
        }
}
```

- A local `v` of a process set is `v[p]` in invariants. Such invariants go
  below `\* END TRANSLATION`, where the locals are declared.
- Procedures can't return values, so pass them through a global indexed by
  `self`. A model with procedures fails SANY without `EXTENDS Sequences`,
  because the translation keeps the call stack as a sequence.
- The cfg of the crib, whose falsification cfg differs in one line:

  ```
  SPECIFICATION   Spec
  CONSTANTS       CPUS = {p1, p2}
                  RD = RD
                  MAXCNT = 3
                  LOCKED = TRUE           \* FALSE in pairsnap-lockless.cfg
  INVARIANTS      TypeInv SnapInv
  CONSTRAINTS     Constr
  SYMMETRY        Perms
  ```

### Model configuration

- `PROPERTIES` lists liveness properties, such as `LockAll == \A p \in
  ProcSet : pc[p] # "cs" ~> pc[p] = "cs"` for the cmpxchg() snippet. Define
  it below `\* END TRANSLATION`, where `ProcSet` exists. Drop `SYMMETRY`
  from a cfg that checks properties, because liveness checking isn't sound
  under symmetry.
- The model checker reports a deadlock only when no process can step. A
  process stuck at an `await` while others still step, or a retry loop that
  never succeeds, is not a deadlock. Only a liveness property catches it.
  Set `CHECK_DEADLOCK FALSE` only when every process legitimately stops at
  the end.
- When a procedure variable has no initial value, the translator emits
  `CONSTANT defaultInitValue`. Then add `CONSTANT defaultInitValue =
  defaultInitValue` to the cfg.
- A model value compared with anything but a model value is unequal, with
  no warning. Typed model values, such as `p_1` with the prefix `p_`, make
  TLC report a comparison between different kinds. tla-mctj has no such
  check, so run a model with typed model values on TLC once.

### Choosing the checker

TLC, from the TLA+ tools, is the reference model checker. tla-mctj reads
the same `.tla` and `.cfg` files, prints TLC's verdict lines and state
counts and is several times faster, but it is young and unproven next to
TLC. Its manual is [ref/tla-mctj](../ref/tla-mctj.md): what it refuses,
how it differs from TLC, its options, generated checkers, memory and
checkpoint settings, and installation.

- With `$MODEL_CHECKER` set to `tla-mctj`, every cfg that tla-mctj accepts
  runs on it, and the rest run on TLC. With `tlc`, everything runs on TLC.
- When a tla-mctj result is in doubt, rerun the instance on TLC.
- Take the result from the verdict line, not from the exit code, because
  the two checkers' exit codes differ.

### Running the checker

Translate and parse where the model is edited. Run the model checker on
`$MODEL_CHECK_HOST` unless the instance is known to finish in seconds,
because run time is hard to predict from a model's size. On a remote host
that doesn't share the working tree's filesystem, copy the model and its
cfgs over, start each instance detached, and copy its result line back into
a local summary file under `$SCRATCH/<topic>/`. Wait for runs as
[core/waits-and-long-ops](../core/waits-and-long-ops.md) describes. TLC's
periodic Progress lines and tla-mctj's `progress:` lines on stderr give the
distinct states found so far.

```
java -cp tla2tools.jar pcal.trans -nocfg <topic>.tla && rm -f <topic>.old   # keep the cfg
java -cp tla2tools.jar tla2sany.SANY <topic>.tla                           # parse
tla-mctj -metadir "$SCRATCH/<topic>/mc" -config <topic>.cfg <topic>.tla
java -XX:+UseParallelGC -Xmx8g -cp tla2tools.jar tlc2.TLC -workers auto \
        -metadir "$SCRATCH/<topic>/tlc" -config <topic>.cfg <topic>.tla
java ... tlc2.TLC -difftrace ... <topic>.tla                    # traces show changes only
java ... tlc2.TLC -simulate -depth 200 ... <topic>.tla          # sampling
```

Distribution packages wrap the TLA+ tools as `pcal`, `tla2sany` and `tlc`,
which take the same arguments.

- A tla-mctj instance that its interpreter doesn't finish within a few
  minutes runs as a generated checker, and a large one needs its worker,
  pinning and memory options ([ref/tla-mctj](../ref/tla-mctj.md)).
- TLC's `-deadlock` turns off deadlock checking, `-continue` keeps going
  after a violation, and `-checkpoint N` with `-recover ID` resumes a long
  run. "Current Versions of the TLA+ Tools" on the TLA+ home page lists its
  options.

Reading the output, the same for both checkers:

- A pass ends with "Model checking completed. No error has been found."
  and the state counts, depth and time. A pass in a fraction of a second,
  or with a few hundred distinct states on a concurrency model, is a sign
  that the model is too small or the invariant too weak.
- A violation prints "Invariant X is violated." and the trace as `State 1`
  to `State n`, with `pc` showing where every process stands.
- "Temporal properties were violated." names no property, and its trace is
  not minimal.

### Cleanup

A TLC run leaves a metadir with fingerprint partitions, the state-queue
spill and trace pages, and a tla-mctj run that was stopped leaves its
spills and checkpoints. On a large instance the metadir grows to tens or
hundreds of gigabytes.

- Point `-metadir` outside the working tree, and delete the translator's
  `.old` backup after each translation.
- Delete each run's metadir as soon as its summary line is recorded: the
  result, distinct states, depth and time, plus the last progress line for
  an aborted run.
- Delete tla-mctj's generated checkers and their cache once the model
  changes ([ref/tla-mctj](../ref/tla-mctj.md)).
- On a remote host, also delete the run's log once its result line, and
  its counterexample trace if it has one, are copied back. The host's run
  directory is empty when the batch of runs ends.
- Keep only the model, the cfgs, the summary file, counterexample traces
  and the report.
- A run suspended with SIGSTOP keeps its metadir until it is killed or
  resumed.

### Memory ordering with herd7

Model-checker steps are sequentially consistent, so a pass says nothing
about whether the C's accesses are ordered. A claim such as "the reader
can't see the new value with the old counter", "this release pairs with
that acquire", "this smp_mb() is needed" or "a READ_ONCE() is enough here"
is a litmus test.

The kernel ships its memory model, the LKMM, in tools/memory-model, and
herd7 runs it. Worked tests are in tools/memory-model/litmus-tests/, such
as MP+pooncerelease+poacquireonce, SB+fencembonceonces and the lock
variants. tools/memory-model/Documentation/litmus-tests.txt describes the
format. A test is a few lines of C per thread plus an `exists` clause that
describes the bad outcome.

```
cd tools/memory-model           # in a kernel tree
herd7 -conf linux-kernel.cfg "$SCRATCH/<topic>/<topic>.litmus"
```

"Never" under `Observation` means the model forbids the bad outcome.
"Sometimes" or "Always" means the ordering argument is wrong.
tools/memory-model/README names the herd7 version it needs. klitmus7 turns
a test into a kernel module that runs it on hardware.

### Installation

- The TLA+ tools are one jar, tla2tools.jar: the SANY parser, TLC, the
  PlusCal translator, TLATeX and a REPL. It needs Java 11 or newer, and a
  headless runtime is enough. Releases are at
  https://github.com/tlaplus/tlaplus/releases. Use the stable release. The
  rolling pre-release is rebuilt from every commit. tla-mctj needs the jar
  too, for the PlusCal translator and SANY.
- tla-mctj: [ref/tla-mctj](../ref/tla-mctj.md#installation).
- herd7 and klitmus7 come from herdtools7, https://github.com/herd/herdtools7.
  Install them with opam as its INSTALL.md describes, or from a
  distribution package.

### Kernel precedents

kernel-tla is a public repository on git.kernel.org with TLA+ models of
kernel code such as the spinlocks, context switch and the arm64 ASID
allocator. Its qspinlock model found the liveness problem fixed by
59fb586b4a07 ("locking/qspinlock: Remove unbounded cmpxchg() loop from
locking slowpath") and 6512276d97b1 ("locking/qspinlock: Bound spinning on
pending->locked transition in slowpath"). Start from its ticketlock.tla,
the smallest model, before writing a new one.

## Pitfalls
- Weakening the spec until it passes: a constraint that the race doesn't
  occur, an interleaving declared acceptable, or labels coarsened until the
  race disappears. Model the mechanism the code has instead. If the code
  has none, that is the finding.
