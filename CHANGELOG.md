# Changelog

All notable changes to pygsi-cs2 are in this file. The format follows [Keep a Changelog], and the project follows [Semantic Versioning]. Before 1.0, a change that breaks the API raises the minor version.

## Unreleased

## 0.1.2 - 2026-11-28

### Fixed

- An assist or MVP earned while the player was dead and spectating was never reported. The local player events now compare with the player's own last data, so it fires once their data comes back.
- `on_map_start` didn't fire when a player left a match early and joined another. pygsi now also treats a live payload as a new map when the map's name changes or its round count goes down.
- A `gameover` payload carrying a spectated teammate's data was stored as the tracked player's.
- `on_map_end` ran before the `gameover` payload was stored and before its `on_state_update`. It now runs after both, like every other event.

## 0.1.1 - 2026-11-28

### Changed

- The README no longer has a status section. The code is the same as in 0.1.0.

## 0.1.0 - 2026-11-28

The first release on PyPI.

### Added

- `GSIServer`, which receives CS2 GSI payloads and fires async handlers for round, bomb, map, and local player events.
- Typed Pydantic models for map, round, and player state.
- Tracking for one or more players, routed by `provider.steamid`.

[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
