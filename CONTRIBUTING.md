# Contributing

The repository is in M0: the design is written, there is no code yet. Read the
[design](docs/design.md), the [roadmap](docs/roadmap.md) and the [decision log](DECISIONS.md)
before changing anything. A change of direction is a new entry in `DECISIONS.md`, not a silent edit.

## Rules

1. **Lowest layer.** Depend on pragma.core only, never on another component (DECISIONS #7).
   Components emit through this crate's public contract; if one does not emit what the profiler
   needs (a scope, a counter, a timing), open an issue in that component asking for it as
   instrumentation (design §9). Do not work around the gap here.
2. **Listen, never steer.** Nothing the profiler does may change a component's result: sinks return
   nothing, the profiler's clock is never read by a component, and golden hashes must stay the same
   with the profiler attached (DECISIONS #3).
3. **Bounded cost.** No allocation per event, fixed memory per thread, the per-event budget checked
   by a benchmark.
4. **No panics.** No `unwrap`/`expect`/`panic!`/unchecked indexing in library code; failures are
   typed errors or reported recoveries.
5. **No own threads.** Work runs as tasks of pragma.core's pool and executor.
6. **Pure Rust.** No C or C++ dependencies, as in every pragma repository.

## Before a PR

From the M0 skeleton on, as in pragma.core and the renderer:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo deny check
```

## Language

Everything in the repository is written in English.
