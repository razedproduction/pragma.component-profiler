# Profiler plugin: design

The profiler of the pragma engine, as a plugin (DECISIONS #1). It was part of the renderer's
design (renderer DECISIONS #43, architecture §12a) and moved out on 2026-12-09 (renderer DECISIONS
#52). This document says what the plugin does, what it reads from each component, and what it
asks them to expose.

## 0. Goal

Answer "why was this frame slow, and did this commit make it slower?" for the whole engine, with
numbers that can be trusted across runs and builds:

- **where the time goes** — a timeline of scopes with stable names, by thread and by frame, CPU
  and GPU;
- **what the work was** — the components' counters next to the times (draws, uploads, pipeline
  compiles, shadow redraws, contacts, …), since counters explain most slow frames without any
  timing;
- **comparable profiles** — the same work on two builds, from deterministic replays, so a
  difference is the code's;
- **reproducible hitches** — a stutter seen once can be replayed and profiled at will.

Non-goals: sampling profilers of the native code (use the platform's tools), memory leak hunting,
network profiling.

## 1. Capabilities

| Capability | Source | Milestone |
|---|---|---|
| Timeline of renderer scopes (frame → stage → feature → pass), CPU times | renderer `ProfileSink` (renderer M1) | P1 |
| Counters and warnings per frame | renderer `FrameReport` | P1 |
| Chrome trace export; `tracing` layer; optional `puffin` bridge | this plugin | P1 |
| Replay benchmarks and their gate; bisecting by replay | renderer recording and replay (renderer M2, stream API M8) | P2 |
| Hitch capture | renderer capture stream API | P2 |
| GPU times per pass on the timeline | renderer `FrameReport` (renderer M8) | P3 |
| Scopes of the core's pool and frame graph, ECS systems, Continuum's step, audio | each component's public instrumentation (§9) | P4 |
| Profiler panel in the editor, in-game overlay | editor, UI components | P4 |

## 2. Data model

- **Scope**: a stable id from a stable name path (`renderer/frame/visibility/shadows/cascade_0`).
  Names are part of each component's public API, so profiles of two versions are diffed by name.
- **Event**: begin or end of a scope, with the scope id, the thread, the frame index and a
  timestamp from the plugin's monotonic clock. GPU spans arrive afterwards, per pass, with the
  frame index they belong to.
- **Frame**: the events, counters and GPU spans of one frame index, from every source.
- **Profile**: a sequence of frames plus metadata (build id, components' versions, settings,
  adapter, capture id when replayed). Stored in a versioned binary format and exported to the
  Chrome trace format.

## 3. Collection and cost

- The plugin registers a `ProfileSink` with each source. A sink **only receives**: it returns
  nothing and the component never reads the plugin's clock or state (DECISIONS #3). Golden
  hashes of every component are identical with and without the profiler; a test checks it.
- Without a registered sink a component emits nothing and measures nothing.
- Each thread writes into its own **preallocated ring**; no lock and no allocation per event. A
  full ring drops events and counts the drops in the frame. A frame is assembled from the rings
  after the frame's last task, as a task of the core's pool.
- Budget: an event costs at most a few tens of nanoseconds (checked by a benchmark); memory is
  fixed per thread and set in the plugin's settings.

## 4. Live profiling

- Recent frames are kept in a bounded history; the editor's panel and the in-game overlay read it.
- Captures of a frame range are written to disk on request through the core's executor, never on
  the frame thread.

## 5. Replay benchmarks (DECISIONS #2, #4)

A recorded session (renderer DECISIONS #42) is replayed on the null backend: the work is identical
between two builds, so per-scope CPU costs differ only by code.

```
capture ──► replay on build A ──► profile A ─┐
        └─► replay on build B ──► profile B ─┴─► per-scope diff by stable name ──► gate / report
```

- Each scope's cost is a distribution over repeated runs; the gate fails when a scope regresses
  beyond the noise threshold, as the renderer's own bench gate does for synthetic benches.
- A regression is bisected by replaying the same capture on each commit.
- The gate is a tool any component's CI may run on its captures; the renderer is the first.

## 6. Hitch capture (DECISIONS #2, #4)

An optional ring of the last N seconds of inputs, kept through the renderer's capture stream
API. When a frame exceeds a time threshold, the ring is cut to a frame range and written out with
the live profile of those frames. The capture is then replayed and profiled at will.

## 7. Export and integrations

- **Chrome trace format** (viewable in Perfetto and chrome://tracing).
- **`tracing`**: a layer that turns the plugin's scopes into spans for any `tracing` subscriber,
  and optionally collects spans of crates that already use `tracing`.
- **`puffin`**: an optional Cargo feature bridging scopes to `puffin` and its viewers.

## 8. Crate and dependencies

One crate, `pragma_profiler`, until a boundary appears. Pure Rust (no C or C++), edition and
toolchain of the ecosystem. Depends on the public APIs of the components it reads, each behind a
Cargo feature (`renderer`, later `physics`, `ecs`, …), so a game builds only the sources it has.
No own threads: work runs on pragma.core's pool and executor.

## 9. What the plugin asks from the components

Instrumentation only — names, counters, timings, recording — never control:

| Component | Asked | Status |
|---|---|---|
| pragma.component-renderer | `ProfileSink` with stable scope names; `FrameReport` counters; GPU timings per pass; capture stream API (write, read, cut a frame range) | accepted (renderer DECISIONS #52): scopes and counters M1, recording M2, GPU timings and stable stream API M8 |
| pragma.core | Scopes of pool tasks and frame-graph nodes, with stable names where the graph has them | to ask |
| pragma.component-ecs | Scopes per system and per schedule stage | to ask |
| Continuum (pragma.component-physics) | Step and stage timings, counters (contacts, islands, solver iterations) from `PhysicsFrame`; recording and replay for replay benchmarks | to ask |
| pragma.component-audio | Mixer and stream timings | to ask |
| pragma.component-assets | Plugin loading; load and decode timings | to ask |

## 10. Working with the pragma components

This plugin is part of the **pragma engine**, not an extension of a single component. It uses
their public APIs and owns the domain logic that belongs to none of them; none of them depends on
it. Every integration point is agreed with that component's own design; a missing piece of
instrumentation is asked from the component concerned (§9), never worked around. Plugin support
(finding, loading, versions, enabling per project) belongs to the pragma asset component.

Order inside a frame: sources emit events while they work; the plugin assembles the frame after
its last task, reads the `FrameReport` and, a few frames later, the GPU timings of that frame. The
editor and the UI read assembled frames from the plugin's history, never the live rings.
