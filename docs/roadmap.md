# Profiler roadmap

The engine's profiler ([design](design.md)), moved out of the renderer (renderer DECISIONS #52) and
pinned as a component of the lowest layer (DECISIONS #7).

Legend: ✅ done · 🚧 in progress · 📋 planned

The profiler has its own versions (DECISIONS #5, #7). Every milestone lists the component
milestones that emit through the contract it offers; the contract of a milestone ships first, so
those components can build on it.

| Milestone | Version | Essence | Needs | Status |
|---|---|---|---|---|
| M0 | 0.0.1 | Design | — | 🚧 |
| P1 | 0.1.0 | Instrumentation contract; renderer scopes and counters, timeline, Chrome trace, `tracing` / `puffin` | renderer M1 | 📋 |
| P2 | 0.2.0 | Replay benchmarks and gate, hitch capture | renderer M2 (recording), M8 (stable stream API) | 📋 |
| P3 | 0.3.0 | GPU timings per pass on the timeline | renderer M8 | 📋 |
| P4 | 0.4.0 | Other components' scopes; editor panel and overlay | core, ECS, Physis, editor, UI (design §9) | 📋 |
| — | 1.0.0 | API review, stable profile format | — | 📋 |

## M0 — Design (0.0.1)

- [x] Design moved from the renderer ([design](design.md), DECISIONS #1–#5)
- [x] Instrumentation asked from the renderer accepted there (renderer DECISIONS #52)
- [x] Pinned as a component of the lowest layer; repository renamed `pragma.component-profiler` (DECISIONS #7)
- [ ] Renderer and engine record the reversed dependency: the renderer emits through this contract, `pragma_engine_profiler` wires it (DECISIONS #7)
- [ ] Instrumentation asked from core, ECS, Physis, audio, assets (design §9)
- [ ] Workspace skeleton: `pragma_profiler`, toolchain, lints, `layers.toml` (pragma.core only), `deny.toml`, CI

### Review record: component status (2026-12-21)

- **Change:** branch `docs/profiler-component`, documentation only (DECISIONS #7, README, design,
  roadmap, CONTRIBUTING, CHANGELOG); repository renamed on GitHub to `pragma.component-profiler`.
- **API impact:** none yet (no code). Planned contract direction reversed: components depend on
  `pragma_profiler`, which depends on pragma.core only.
- **Checks:** no code to build; links and decision references checked by hand.
- **Open:** renderer DECISIONS #52 and the engine's README, layers and integration modules still
  describe a plugin; they change in their own sessions. Whether the instrumentation contract
  becomes a separate crate is decided with the P1 skeleton.

## P1 — Renderer timeline (0.1.0)

- [ ] Instrumentation contract: `ProfileSink` trait, scope, counter and GPU-span types; no-op without a sink
- [ ] Sink implementation; per-thread preallocated rings; frame assembly as a pool task
- [ ] Stable scope ids; profile format (versioned); bounded history
- [ ] Counters and warnings from `FrameReport` next to the times
- [ ] Chrome trace export; `tracing` layer; `puffin` feature
- [ ] Tests: golden hashes identical with and without the profiler; dropped-event accounting
- [ ] Bench: per-event cost within budget

## P2 — Replay benchmarks and hitch capture (0.2.0)

- [ ] Capture and replay traits; replay runner on the null backend through the renderer's implementation; repeated runs
- [ ] Per-scope diff by stable name; noise thresholds; the gate as a CLI for components' CI
- [ ] Bisect helper: the same capture on each commit
- [ ] Hitch ring through the capture trait; threshold; cut and write with the live profile

## P3 — GPU timings (0.3.0)

- [ ] GPU spans per pass from `FrameReport`, aligned to the frame on the timeline

## P4 — The whole engine (0.4.0)

- [ ] Sources: core pool and frame graph, ECS systems, Physis's step, audio, as each exposes them
- [ ] Editor panel (timeline, flame graph, counters, comparison of two profiles); in-game overlay
- [ ] Replay benchmarks for other components that offer recording and replay
