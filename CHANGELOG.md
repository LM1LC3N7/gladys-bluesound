# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice added (Bluesound and its logo, unofficial integration)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-04

### Changed

- Integration SDK 0.16 (no change for the devices).
- Development only: Prettier, and the GitHub Actions `setup-node` 7 and
  `setup-qemu-action` 4 (Dependabot).

## [0.1.1] - 2026-10-16

### Added

- One device per player that works with BluOS (Bluesound, NAD…), found in
  Discovery over mDNS (`_musc._tcp`, and `_musp._tcp` for the extra zones of
  the multi-zone players) or typed by address: play, pause, previous, next,
  volume 0-100, playback state and notifications like a Sonos in Gladys (the
  Music dashboard box, the "Play a notification" scene action), plus mute,
  source (the inputs and presets of the player), title, artist, album and
  group.
- Live state through the long polling of the BluOS API (`/Status` and
  `/SyncStatus` with etag): no polling clock, the states sent only when they
  change; at most three requests at once per player, never the same one twice
  within a second; offline after two failed polls, retried after 5 s, 10 s,
  20 s… up to 2 minutes, with an "unreachable" badge.
- Announcements: the notifications of Gladys and the "play a sound or a
  stream" scene action play a URL, at the announcement volume if set, then
  put back the volume and resume the play queue (track and second), the
  input or the preset radio that played before.
- Scene triggers "playback changed", "source changed" (filters by kind of
  source and input type) and "new track", silent for the changes made
  through Gladys.
- Scene actions "playback", "play a preset", "change the source", "play a
  sound or a stream", "join a group", "leave its group" and "now playing".
- "Test the players" and "List the sources and presets" buttons.

[Unreleased]: https://github.com/LM1LC3N7/gladys-bluesound/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-bluesound/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-bluesound/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-bluesound/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-bluesound/releases/tag/v0.1.1
