# Security Policy

## Reporting a Vulnerability

If you discover a security issue in **Rust FPS Optimizer**, please report it responsibly:

1. Open an issue in this repository describing the problem in as much detail as possible.
2. Include the version you are running (1.0.0), your Windows build, and steps to reproduce.
3. Expect an initial response within 48 hours.

Do **not** post working exploits or weaponized examples. Keep the report factual so the maintainer can triage and fix it quickly.

## Scope

Rust FPS Optimizer is deliberately narrow in what it does:

- It edits **local configuration files and launch options** for Rust only.
- It does **not** inject DLLs, modify process memory, or hook the game.
- It does **not** alter the game installation or any save files.
- It does **not** access the network, send analytics, or collect telemetry.
- It writes a **timestamped backup before every change**, so any modification is reversible in one click.

Anything outside that scope — remote code execution vectors, installer behavior, or network activity — is treated as a priority issue and investigated as soon as it is reported.
