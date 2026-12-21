<p align=center>
<img width="200" alt="KairosAsset-25@4 167x" src="https://github.com/user-attachments/assets/928e0371-c7d1-4aac-a6d9-59e969e50e1e" />
</p>


# Kairos

![License](https://img.shields.io/badge/license-Apache--2.0-blue)

**Kairos** (repository `pragma.component-profiler`) is the pure-Rust profiler component of the
pragma engine, built on **Moment Replay**: any slow frame is captured with its inputs and replayed
exactly, as many times as you need to measure it. It owns the engine's one instrumentation
contract — stable-named scopes, counters and GPU timings — collects what the components emit
into one timeline, shows and exports it, and makes profiles comparable between builds by
profiling **deterministic replays** instead of live sessions.

## Place in the pragma ecosystem

Kairos is a **component of the lowest layer** (DECISIONS #7): it sits directly above pragma.core
and below every other component, and depends on pragma.core only. Components emit through its
public API; it depends on none of them. It is assembled into pragma.engine's programs like any
other component (integration module `pragma_engine_profiler`), not loaded as a plugin. The
profiler used to be part of the renderer's design (renderer DECISIONS #43), was moved out as a
plugin on 2026-12-09 (renderer DECISIONS #52, DECISIONS #1) and was pinned as a component on
2026-12-21 (DECISIONS #7).

| Component | How it works with the profiler |
|---|---|
| [pragma.core](https://github.com/razedproduction/pragma.core) | The only dependency: runs as tasks of the core's pool and executor, no own threads; pool task and frame-graph scopes emitted through this API (design §9) |
| [pragma.component-renderer](https://github.com/razedproduction/pragma.component-renderer) | Emits scopes frame → stage → feature → pass, `FrameReport` counters and GPU timings per pass; implements the capture and replay traits for replay benchmarks and hitch capture (renderer DECISIONS #42, #52) |
| [pragma.component-rhi](https://github.com/razedproduction/pragma.component-rhi) | Submission and present timings, through the renderer |
| [pragma.component-ecs](https://github.com/razedproduction/pragma.component-ecs) | System scopes (design §9) |
| [Physis — pragma.component-physics](https://github.com/razedproduction/pragma.component-physics) | Step and stage timings from `PhysicsFrame` (design §9) |
| [pragma.component-assets](https://github.com/razedproduction/pragma.component-assets) | Load and decode timings; profile captures as files |
| [pragma.component-editor](https://github.com/razedproduction/pragma.component-editor) | Profiler panel: timeline, flame graph, counters, comparison of two profiles |
| [pragma.component-ui](https://github.com/razedproduction/pragma.component-ui) | In-game overlay (frame time, top scopes) |
| [pragma.component-audio](https://github.com/razedproduction/pragma.component-audio), others | Their scopes once they emit them |

Full details: [design](docs/design.md), section "Working with the pragma components".

## Status

**0.0.1 — M0, design.** The profiling part of the renderer's design (renderer DECISIONS #43) was
moved here on 2026-12-09 (renderer DECISIONS #52) and pinned as a component on 2026-12-21
(DECISIONS #7); there is no code yet. Implementation starts with the instrumentation contract,
which the renderer's M1 emits its scopes and counters through (see the
[roadmap](docs/roadmap.md)).

## Design at a glance

**Moment Replay** (DECISIONS #6) is the name of the approach. Kairos (Greek καιρός) is the
decisive moment, as opposed to χρόνος, time that simply flows: the profiler catches the moment a
frame went wrong and returns to it. Because a pragma frame is a function of its recorded inputs,
a captured moment replays bit for bit, on any build, as often as needed.

- **One timeline for the engine.** Scopes from every component that exposes them, by thread and
  by frame, with stable names that make profiles diffable across versions.
- **Profiles you can compare.** Live sessions differ run to run because the work differs; a
  recorded session replayed on the null backend does the same work on every build, so two profiles
  differ only by code (**replay benchmarks**), and a regression is bisected by replaying the same
  capture on each commit.
- **Hitch capture.** A ring of the last N seconds of inputs, written out when a frame exceeds a
  threshold, so a stutter seen once is replayed and profiled at will.
- **Out of the frame's way.** The profiler only listens: a frame is the same with or without it,
  and without it nothing is measured. Per-thread preallocated buffers, no allocation per event.
- **Exports.** Chrome trace format; optional `tracing` and `puffin` bridges.

Crate: `pragma_profiler`.

## Reliability

The rules of pragma.core apply:
- **Never changes a result.** Sinks receive events and return nothing; golden hashes of every
  component are the same with the profiler attached.
- **No panics.** Failures are typed errors or reported recoveries; a full buffer drops events and
  counts the drops.
- **Bounded cost.** Fixed memory per thread, an overhead budget per event checked by a benchmark.

## Documentation

- [Design](docs/design.md)
- [Roadmap](docs/roadmap.md)
- [Decision log](DECISIONS.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

## License

Apache-2.0, see [LICENSE](LICENSE).
