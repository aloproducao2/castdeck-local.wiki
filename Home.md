# CastDeck Local

**Local-first live streaming studio:** the server, compositor and recordings run on your computer or phone. Guests join through a link without installing anything. Media only leaves to the RTMP/SRT destinations and outputs you choose.

- Website and downloads: <https://cast.flue.live>
- Source code: <https://github.com/aloproducao2/castdeck-local>
- Source releases: <https://github.com/aloproducao2/castdeck-local/releases>
- Current stable version: **2.1.84** (2026-12-19)
- License: **[AGPL-3.0-or-later](License)** — free and open source; an optional commercial license is available.

## Current highlights

- Multistream RTMP/SRT, independent horizontal and vertical outputs, local recording in MP4/WebM and Replay & VAR.
- **Audio per bus (2.1.82):** in Advanced mode, each streaming destination and each recording can use Program or an aux bus A–G — including different languages in the same broadcast.
- **macOS DMG (2.1.84):** optional universal DMG with `CastDeck.app` (Apple Silicon + Intel) alongside the existing raw macOS binaries; the DMG app updates from GitHub.
- **Multi-Rec ISO (2.1.83):** each source is recorded to its own WebM with an independent audio track, aligned start times and optional MP4 conversion.
- Browser guests, Intercom/IFB, NDI input/output, browser sources, live captions, CastLink remote cameras, CastDeck Pad, plugins and API v1/Companion.

## Start here

| Page | Content |
|---|---|
| [Architecture](Architecture) | Components, media flow and invariants |
| [Current state](Current-state) | Stable version, capabilities and supported platforms |
| [Development](Development) | Requirements, local run, tests and builds |
| [Release](Release-process) | How a version is validated, built and published |
| [License](License) | AGPL-3.0-or-later, commercial license and third-party notices |
| [NDI](NDI) | NDI input/output, audio, latency and reconnection |
| [Browser](Browser) | Browser source, interaction, audio and limits |
| [Intercom](Intercom-guide) | Production intercom for directors, cameras and reporters |
| [Version history](Version-history) | Recent product milestones |

## Principles

- **Local-first:** data and media stay on your device.
- **One version everywhere:** app, website and release tags share the same version.
- **No guest account:** guests join with a studio link.
- **Audio independent from video:** the program keeps running if an optional module fails.
- **Conscious publishing:** site and source releases are published only after validation.
