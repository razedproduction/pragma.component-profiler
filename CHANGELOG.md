# Changelog

All notable changes are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Pinned as a **component of the lowest layer**, not a plugin: the repository is renamed
  `pragma.component-profiler` (formerly `pragma.plugins-profiler`); it depends on pragma.core only
  and owns the instrumentation contract the components emit through; replay benchmarks and hitch
  capture work through capture and replay traits the components implement (DECISIONS #7,
  superseding #1).
- Public name **Kairos** (Greek καιρός, "the decisive moment"); the approach is named **Moment
  Replay**; the physics engine is now named Physis (formerly Continuum) (DECISIONS #6).

### Added

- Design moved from the renderer (pragma.component-renderer, renderer DECISIONS #52, superseding
  #43): `docs/design.md`, `docs/roadmap.md`, `DECISIONS.md` (#1–#5; #2 carried from renderer #43).
- What the profiler asks from the components (design §9).
- README, CONTRIBUTING, Apache-2.0 LICENSE.
