# Profiler plugin roadmap

The engine's profiler ([design](design.md)), moved out of the renderer (renderer DECISIONS #52).

Legend: ✅ done · 🚧 in progress · 📋 planned

The plugin has its own versions (DECISIONS #5). Every milestone lists the component milestones
that ship the instrumentation it reads; work on a milestone starts when they are released.

| Milestone | Version | Essence | Needs | Status |
|---|---|---|---|---|
| M0 | 0.0.1 | Design | — | 🚧 |
| P1 | 0.1.0 | Renderer scopes and counters, timeline, Chrome trace, `tracing` / `puffin` | renderer M1 | 📋 |
| P2 | 0.2.0 | Replay benchmarks and gate, hitch capture | renderer M2 (recording), M8 (stable stream API) | 📋 |
| P3 | 0.3.0 | GPU timings per pass on the timeline | renderer M8 | 📋 |
| P4 | 0.4.0 | Other components' scopes; editor panel and overlay | core, ECS, Continuum, editor, UI (design §9) | 📋 |
| — | 1.0.0 | API review, stable profile format | — | 📋 |

## M0 — Design (0.0.1)

- [x] Design moved from the renderer ([design](design.md), DECISIONS #1–#5)
- [x] Instrumentation asked from the renderer accepted there (renderer DECISIONS #52)
- [ ] Instrumentation asked from core, ECS, Continuum, audio, assets (design §9)
- [ ] Workspace skeleton: `pragma_profiler`, toolchain, lints, `deny.toml`, CI against the renderer

## P1 — Renderer timeline (0.1.0)

- [ ] `ProfileSink` implementation; per-thread preallocated rings; frame assembly as a pool task
- [ ] Stable scope ids; profile format (versioned); bounded history
- [ ] Counters and warnings from `FrameReport` next to the times
- [ ] Chrome trace export; `tracing` layer; `puffin` feature
- [ ] Tests: golden hashes identical with and without the profiler; dropped-event accounting
- [ ] Bench: per-event cost within budget

## P2 — Replay benchmarks and hitch capture (0.2.0)

- [ ] Replay runner on the null backend through the renderer's replay API; repeated runs
- [ ] Per-scope diff by stable name; noise thresholds; the gate as a CLI for components' CI
- [ ] Bisect helper: the same capture on each commit
- [ ] Hitch ring through the capture stream API; threshold; cut and write with the live profile

## P3 — GPU timings (0.3.0)

- [ ] GPU spans per pass from `FrameReport`, aligned to the frame on the timeline

## P4 — The whole engine (0.4.0)

- [ ] Sources: core pool and frame graph, ECS systems, Continuum's step, audio, as each exposes them
- [ ] Editor panel (timeline, flame graph, counters, comparison of two profiles); in-game overlay
- [ ] Replay benchmarks for other components that offer recording and replay
