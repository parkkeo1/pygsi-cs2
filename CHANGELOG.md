# Changelog

All notable changes to pygsi-cs2 are in this file. The format follows [Keep a Changelog], and the project follows [Semantic Versioning]. Before 1.0, a change that breaks the API raises the minor version.

## Unreleased

## 0.1.1 - 2026-11-28

### Changed

- The README no longer has a status section, and its documentation links point to the book. The code is the same as in 0.1.0.

## 0.1.0 - 2026-11-28

The first release on PyPI.

### Added

- `GSIServer`, which receives CS2 GSI payloads and fires async handlers for round, bomb, map, and local player events.
- Typed Pydantic models for map, round, and player state.
- Tracking for one or more players, routed by `provider.steamid`.

[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
