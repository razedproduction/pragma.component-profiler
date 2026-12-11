<p align=center>
<img width="200" alt="KairosAsset-25@4 167x" src="https://github.com/user-attachments/assets/928e0371-c7d1-4aac-a6d9-59e969e50e1e" />
</p>


# Kairos

![License](https://img.shields.io/badge/license-Apache--2.0-blue)

**Kairos** (repository `pragma.plugins-profiler`) is a pure-Rust profiler plugin for the pragma
engine, built on **Moment Replay**: any slow frame is captured with its inputs and replayed
exactly, as many times as you need to measure it. It collects stable-named scopes, counters and
GPU timings from the pragma components into one timeline, shows and exports them, and makes
profiles comparable between builds by profiling **deterministic replays** instead of live
sessions.

## Place in the pragma ecosystem

This plugin is part of the **pragma engine**, not an extension of a single component. It uses the
components' public APIs and owns the domain logic that belongs to none of them; none of them
depends on it. The profiler used to be part of the renderer's design (renderer DECISIONS #43) and
was moved out on 2026-12-09 (renderer DECISIONS #52): the renderer keeps only what it alone can
measure — scopes with stable names, counters, GPU timings, recording and replay — and this plugin
consumes it. Plugin support (finding, loading, versions, enabling per project) belongs to the
pragma asset component.

| Component | What the plugin uses it for |
|---|---|
| [pragma.component-renderer](https://github.com/razedproduction/pragma.component-renderer) | Scopes frame → stage → feature → pass through `ProfileSink`; `FrameReport` counters and GPU timings per pass; capture streams for replay benchmarks and hitch capture (renderer DECISIONS #42, #52) |
| [pragma.core](https://github.com/razedproduction/pragma.core) | Runs as tasks of the core's pool and executor, no own threads; pool task and frame-graph scopes (asked from the core, design §9) |
| [pragma.component-rhi](https://github.com/razedproduction/pragma.component-rhi) | Submission and present timings, through the renderer |
| [pragma.component-ecs](https://github.com/razedproduction/pragma.component-ecs) | System scopes (asked from the ECS, design §9) |
| [Physis — pragma.component-physics](https://github.com/razedproduction/pragma.component-physics) | Step and stage timings from `PhysicsFrame` (design §9) |
| [pragma.component-assets](https://github.com/razedproduction/pragma.component-assets) | Plugin loading; profile captures as files |
| [pragma.component-editor](https://github.com/razedproduction/pragma.component-editor) | Profiler panel: timeline, flame graph, counters, comparison of two profiles |
| [pragma.component-ui](https://github.com/razedproduction/pragma.component-ui) | In-game overlay (frame time, top scopes) |
| [pragma.component-audio](https://github.com/razedproduction/pragma.component-audio), others | Their scopes once they expose them through their public APIs |

Full details: [design](docs/design.md), section "Working with the pragma components".

## Status

**0.0.1 — M0, design.** The profiling part of the renderer's design (renderer DECISIONS #43) was
moved here on 2026-12-09 (renderer DECISIONS #52); there is no code yet. Implementation starts
with the renderer's M1, which ships the scopes and counters this plugin reads (see the
[roadmap](docs/roadmap.md)).

## Design at a glance

**Moment Replay** (DECISIONS #6) is the name of the approach. Kairos (Greek καιρός) is the
decisive moment, as opposed to χρόνος, time that simply flows: the plugin catches the moment a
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
- **Out of the frame's way.** The plugin only listens: a frame is the same with or without it,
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
