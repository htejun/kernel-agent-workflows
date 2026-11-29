# tla-mctj operations

The manual for running tla-mctj under
[review/formal-model-check](../review/formal-model-check.md#running-the-checker).
tla-mctj (https://github.com/htejun/tla-mctj) is a model checker in Rust
that reads TLC's `.tla` and `.cfg` files and prints TLC's verdict lines and
state counts. It is about twice as fast as TLC on its interpreter and four
times or more as a generated checker, and it keeps scaling past the few
dozen workers where TLC stops.

## Differences from TLC

- tla-mctj refuses a cfg it can't check in full: arbitrary temporal
  formulas, `ACTION_CONSTRAINT` and modules that TLC implements in Java,
  such as `Graphs`. Those cfgs run on TLC. Community modules written in
  TLA+ load through `-lib DIR`.
- It has no `-difftrace`, `-simulate`, `-deadlock` or `-continue`. Set
  `CHECK_DEADLOCK FALSE` in the cfg, and use TLC for a diff trace or for
  sampling.
- When an invariant and an action property fail at the same depth, tla-mctj
  reports the action property and TLC the invariant.
- The exit codes differ. tla-mctj exits 0 for a pass, 12 for every kind of
  violation, 10 for a false `ASSUME` and 2 for an error, a failed PlusCal
  `assert` included. TLC has a code for each kind of violation.

## Running

```
tla-mctj -metadir "$SCRATCH/<topic>/mc" -config <topic>.cfg <topic>.tla    # interpreter
tla-mctj -compile -metadir "$SCRATCH/<topic>/mc" -config <topic>.cfg <topic>.tla
tla-mctj -codegen "$SCRATCH/<topic>/gen-<cfg>" -config <cfg>.cfg <topic>.tla
```

`tla-mctj -version` prints the version. There is no help option, and the
usage line an unknown argument prints leaves out the disk and memory
options below.

- tla-mctj uses every CPU by default (`-workers N`), and `-pin` keeps each
  worker on one CPU. `-pin=compact`, which a bare `-pin` means, fills one
  NUMA node before the next, `-pin=spread` deals the workers to the nodes
  in turn, and `-pin=llc` to the last-level caches in turn. Measure the
  worker count and the order on a new host.
- Without `-metadir`, the metadir is `states/<spec>-<time>` beside the
  spec. A run that finishes removes what it wrote there.
- The fingerprint set (`-fpmem MB`) and the state queue (`-queue-mem MB`)
  each take an eighth of the memory available at start by default, and no
  less than 1024 MB and 256 MB, and spill to the metadir past that.
- `-checkpoint MIN` sets the checkpoint interval, 30 minutes by default
  and never with 0, and `-recover DIR` resumes from a metadir. It refuses a
  checkpoint written for another version of the spec or the cfg.

## Generated checkers

- tla-mctj runs a small instance on its interpreter. A generated checker,
  faster again and more so on many CPUs, is only for an instance the
  interpreter doesn't finish within a few minutes, because each generated
  checker covers one cfg of one version of the model, and its build takes
  longer than a small instance's whole run.
- `-compile` generates, builds and runs the checker in one step and needs
  cargo. It caches every crate and binary under `$TLAMC_CACHE`, by default
  `.cache/tla-mc` in the home directory. Point it at `$SCRATCH/<topic>/` so
  that the cleanup finds them.
- For a host without cargo, `-codegen DIR` writes the checker's crate.
  Build it with `RUSTFLAGS="-C target-cpu=<cpu>" cargo build --release
  --target <triple>`, naming the host's CPU and target triple, because the
  crate builds for the local CPU by default, and `--target` keeps the build
  scripts on the local CPU. Copy `target/<triple>/release/tlcgen-<module>`
  over with the model. The binary takes tla-mctj's arguments and refuses a
  `.tla` or `.cfg` other than the ones it was generated from.
- Delete generated checkers, the `-codegen` crates and the `$TLAMC_CACHE`
  directory, once the model changes, because each checker refuses every
  other version of the model.

## Installation

tla-mctj builds from a clone of its repository with Rust's cargo: `cargo
build --release --locked`. The binary keeps the name of the project it
forks, so install `target/release/tla-mc` as `tla-mctj`. A generated
checker's crate depends on the clone by path, so keep the clone at the
installed commit. It needs tla2tools.jar too, for the PlusCal translator
and SANY
([installation](../review/formal-model-check.md#installation)).
