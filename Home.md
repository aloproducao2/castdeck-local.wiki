# CastDeck Local

**Local-first live streaming studio**: the server, compositor and recordings run on your computer or phone. Guests join through a link without installing anything. Audio/video only leaves to the RTMP/SRT destinations you choose.

- Website and downloads: <https://cast.flue.live>
- Source code: <https://github.com/aloproducao2/castdeck-local>
- Source releases: <https://github.com/aloproducao2/castdeck-local/releases>
- License: **AGPL-3.0-only**

## Start here

| Page | Content |
|---|---|
| [Architecture](Architecture) | Components, media flow and invariants |
| [Current state](Current-state) | Stable version and supported platforms |
| [Development](Development) | Requirements, local run and tests |
| [Release](Release-process) | How a version is validated, built and published |
| [NDI](NDI) | NDI input/output, audio, latency and reconnection |
| [Browser](Browser) | Web page source, interaction, 4K and limits |
| [Intercom](Intercom-guide) | Production intercom for directors, cameras and reporters |
| [Version history](Version-history) | Recent product milestones |

## Principles

- **Local-first:** data and media stay on your device.
- **One version everywhere:** app, website and release tags share the same version.
- **No guest account:** guests join with a studio link.
- **Audio independent from video:** the program keeps running if an optional module fails.
- **Conscious publishing:** site and source releases are published only after validation.
