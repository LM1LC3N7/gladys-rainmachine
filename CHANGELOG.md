# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Cover: the official logo of RainMachine (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Fixed

- Test helper: certificate serial numbers are always valid DER (a test failed about once in 100 runs).
- Manifest test: compares the version with package.json instead of a hardcoded 0.1.0.

## [0.1.1] - 2026-10-29

### Added

- RainMachine sprinkler controllers read over their local HTTPS API (port
  8080, the password of the controller, the certificate pinned at the first
  connection; the RainMachine cloud is never used): one device for the
  controller (keyed by its MAC address), one per active zone, one per program.
- Watering, rain delay, freeze protection, rain sensor and calendar
  restrictions (read only); zones watering and time remaining; programs
  running. The programs, restrictions, flow sensor, name and versions never
  hold the zones back.
- Water used (litres, from the flow sensor) behind a counter guard: never 0,
  drops and jumps held back (kept in `/data`, never confirmed by time) until
  "Accept the held water counter", in two clicks.
- Stops of a zone, of a program and of every zone, never held back (option,
  reads, a start in progress, pauses), kept in `/data` until seen applied,
  never given up before they left.
- Starting a zone behind "Allow watering" (off by default), for 1 to 60
  minutes, decided on a fresh read and confirmed by a read back.
- "Test the connection" and "Trust the new certificate" (two clicks).

### Changed

- Review r1: a hung /data never holds a read, a configuration nor a kept
  stop; "Stop all" is never let go by a start (starts are refused while it is
  kept); stops clicked together are all written first, then read back once;
  modern TLS first, the legacy handshake only for a controller that refuses it
  at its first connection (kept with the pin).
- Review r2: nothing pinned nor sent while /data is still being read;
  "Stop all" let go by two reads of every zone dry when the programs cannot
  be read; the TLS fallback only on a TLS alert.

[Unreleased]: https://github.com/LM1LC3N7/gladys-rainmachine/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-rainmachine/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-rainmachine/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-rainmachine/releases/tag/v0.1.1
