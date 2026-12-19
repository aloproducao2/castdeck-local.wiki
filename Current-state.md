# Current state

Updated **2026-12-19**.

| Item | State |
|---|---|
| Stable version | **2.1.84** (released 2026-12-19) |
| Website / downloads | <https://cast.flue.live> |
| Source release | <https://github.com/aloproducao2/castdeck-local/releases/tag/v2.1.84> |
| License | **AGPL-3.0-or-later** + optional commercial license ([details](License)) |
| Platforms | Windows 10/11 (x64), Linux (x64, ARM64), macOS (Intel, Apple Silicon), Android 8+ (ARM64 APK) |

## Current capabilities

- **Production:** scenes and layouts, horizontal 16:9 and vertical 9:16 outputs, media, cameras, screen capture, browser sources, playout, Replay & VAR, DSK/GC, banners and lower thirds.
- **Destinations:** RTMP/RTMPS/SRT multistream, local recording, vertical recording, remote NDI output, webhooks/API and CastLink remote cameras.
- **Audio:** WebAudio mixer with Program (Master) and aux buses A–G, monitoring, IFB/Intercom with PTT, per-channel volume/mute and noise reduction.
- **Audio per bus:** since **2.1.82**, Advanced mode lets each streaming destination and each local recording select Program or Bus A–G. This enables multi-language broadcasts with one video and different audio per output. With Advanced off, everything uses Program and the classic path is unchanged.
- **Multi-Rec (ISO):** since **2.1.83**, each selected source is written to a separate WebM with its own audio track (including Program/Master chosen for every source), independent video capture for the Program recorder, aligned start times and a warning for empty sources. Optional conversion to MP4 (H.264/AAC) is done by the local FFmpeg.
- **Guests and collaboration:** browser guests by link, Chat, Intercom, IFB, CastDeck Pad and Android remote/camera.
- **Captions:** live captions with local Whisper/Parakeet models; translation modes where supported.
- **NDI:** input and output through the native bridge; optional and disabled by default (see [NDI](NDI)).
- **macOS DMG (2.1.84):** optional `CastDeck-<version>-macos-universal.dmg` contains `CastDeck.app` for both Apple Silicon and Intel; drag to Applications. The raw `macos-arm64`/`macos-x64` binaries remain available and keep their site-based updater. The DMG app updates from GitHub releases (DMG download + SHA-256 check + bundle replacement).
- **Broadcast on the web:** the Cast Call online studio at <https://cast.flue.live/call/> runs in the browser without installing the desktop app.
- **Automation:** REST API v1 and Companion commands (local loopback; external access requires a key).

## Recent releases

- **2.1.84** — macOS universal DMG/app as an extra installation option; DMG app updates from GitHub; Cast Call ICE/TURN timeout fix; license/docs normalized to AGPL-3.0-or-later; wiki refreshed. Raw macOS binaries and their updater are unchanged.
- **2.1.83** — Multi-Rec audio independent per recording, PGM no longer competes for the Program video while recording, aligned starts and empty-source notice.
- **2.1.82** — Advanced per-output audio bus routing (Program or A–G) for streaming and recording; bus labels and safe-mute handling; validated with real video and real PT/EN/ES audio.
- **2.1.81** — Footer with app/version/site, centralized GA4 analytics, lighter startup and privacy text.
- **2.1.80** — Complete API v1 for Companion automation, CastLink portrait camera framing and clearer AGPL + commercial licensing.
- **2.1.77** — Legal texts normalized to **AGPL-3.0-or-later**, translations revised and minimal GitHub CI.

Older milestones are in [Version history](Version-history).

## Notes and limits

- Multi-Rec files are **WebM** (VP8/VP9 + Opus). MP4 conversion is optional and runs on the host CPU.
- Audio buses A–G are fed by channel sends in the **Audio mixer**; the Program bus is independent of the aux buses.
- NDI requires the **NDI Runtime / NDI Tools** installed on the host; the app does not redistribute the NDI SDK.
- Browser sources use the native CEF host on Windows; other platforms use the available compatibility renderer.
- Android builds target ARM64; desktop and Android share the same version number.

## Support

- Downloads and release notes: <https://cast.flue.live/#downloads>
- Issues and source: <https://github.com/aloproducao2/castdeck-local>
