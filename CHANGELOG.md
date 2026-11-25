# Changelog

All notable changes to this project are documented here.

## [1.0.0] — November 2026

### Added

- Optimized graphics presets — Low / Medium / High presets that set every launch option and console variable for the target hardware.
- Low-end PC profile — a dedicated profile that trades visual fidelity for frame time on integrated and older GPUs.
- Config backup — a timestamped copy of your current settings before any change, restored in one click.
- Frame pacing fix — reduces micro-stutter by tuning frame rate limits and GPU buffering to a stable target.
- Stutter logging — a lightweight session log that records frame drops so you can see which change actually helped.
- Portable and offline — runs from one folder, no account, no telemetry, no background service.
- Auto-backup before every change.
- Native C++ build, 6 MB, no runtime dependencies.
