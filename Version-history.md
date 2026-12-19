# Version history

## 2026-12

### 2.1.84 (2026-12-19)

- **macOS DMG:** optional universal DMG containing `CastDeck.app` (arm64 + x64 launcher) published alongside the existing raw `macos-arm64` and `macos-x64` binaries; raw binaries stay available.
- **DMG updater:** the app bundle checks and downloads the latest DMG from GitHub, verifies SHA-256 and replaces the app automatically; raw binaries keep the site-based updater.
- Cast Call online: ICE/TURN request timeout/fallback fix; same hardening in the app.
- License references normalized to AGPL-3.0-or-later (READMEs, plugins, winget, PR template, AGENTS, SIGNING) and wiki rewritten for 2.1.84.
- Multi-Rec and Advanced audio-bus routing remain as in 2.1.83 / 2.1.82.

### 2.1.83 (2026-12-18)

- **Multi-Rec:** independent audio track per recording, including **Program (Master)** selected for every source; the Program recording uses its own canvas capture instead of competing with Record/Go-live.
- Multi-Rec sources start together; aligned durations and a warning for empty sources.
- Advanced audio-bus routing and multi-language broadcasts remain unchanged.

### 2.1.82 (2026-12-17)

- **Audio per bus (Advanced mode):** each streaming destination and each local recording can select Program or Bus A–G.
- Multi-language broadcasts: different audio buses on the same program video; optional bus labels and safe-mute scope by used bus.
- Normal mode unchanged: Advanced off uses Program; NDI, OBS/vMix and Multi-Rec keep their paths.
- Validated locally with real video and three real audio tracks (PT/EN/ES).

### 2.1.81 (2026-12-15)

- Permanent footer with app name, version and link to cast.flue.live.
- Centralized GA4 analytics loader, lighter startup and lighter footer rendering.
- Privacy text updated.

### 2.1.80 (2026-12-15)

- Complete **API v1** for Companion automation: studio, audio, media, Pad and REST routes.
- CastLink portrait camera fits fully in the horizontal stage.
- API external origin without key blocked.
- Clearer AGPL + optional commercial licensing and third-party notices.

### 2.1.79 (2026-12-12)

- Responsive external Pad: compact timer, side-by-side track on desktop and two-column grid on mobile.

### 2.1.78 (2026-12-12)

- Caption fix with explicit PGM route; PiP robustness and pinned Pad restoration.

### 2.1.77 (2026-12-11)

- License normalized to **AGPL-3.0-or-later**; legal texts and translations revised; minimal GitHub CI.

### 2.1.76 (2026-12-11)

- IFB reflects actual sends, mixer design fixes, configurable video audio and live connection no longer stuck when a destination drops.

### 2.1.73 (2026-12-11)

- OMT integrated with PGM audio; Miracast 1080p capture fixes; app camera 1080p; automatic media audio; per-channel IFB button and PGM mixer fixes.

### 2.1.56 (2026-12-10)

- CastLink download QR and button; Android and desktop share the same version.

### 2.1.51 (2026-12-10)

- Launcher close behavior: other browsers remain open; prompt to exit or minimize to tray.
- CastCall online updated with the new studio layout.

### 2.1.50 (2026-12-10)

- Replay Pro with profiles and deduplication; AirPlay and Android Miracast inputs; redesigned GC/DSK bar; PGM/MON mixer and vertical desk.

## 2026-11

### 1.4.4

- Unified PGM source rail with preview/cut on grouped thumbnails.
- Reorderable groups, media list and free-order default.
- Silent Group icon button.

### 1.4.3

- Native CEF Browser source on Windows with audio and 4K.
- Enlarged Interact panel, mouse wheel scroll and UI-language browser locale.
- Basic adblock ON by default, with ON/OFF toggle.

### 1.4.2

- Browser source with URL, 720p/1080p/4K and Mixer audio.
- Interact panel: click, drag, keyboard, text, URL and reload.
- 4K presets (2160p30/2160p60) for the program and output.
- Thumbnail trash and right-click action menu.
- Local headless renderer; native CEF remains planned.

### 1.4.1

- NDI input/output reconnection: bridge and FFmpeg restart automatically.
- NDI stays enabled after temporary failures; the interface no longer flips off on API errors.
- Output WebSocket/MediaRecorder reconnects after pipeline failures.
- NDI top-bar button: red when inactive, green when active; click toggles and opens the panel.
- NDI panel aligned with the other studio panels and responsive.
- Windows installer offered alongside the portable build.

### 1.4.0

- NDI input and output support in the studio.
- Native Rust NDI bridge; MediaMTX/WHEP for browser input.
- Program published as an NDI source with audio.
- NDI input audio in the Mixer and monitor return.
- NDI disabled by default with activation control.

### 1.3.39

- Soundtrack host-monitor selector in the panel and the mixer.
- Program/recording/stream/guest return keep the soundtrack; only the host monitor changes.
- Preference persisted and synchronized.

### 1.3.38

- Source framing with 10–300% zoom, position and crop.
- DSK layer zoom, pan and crop on horizontal and vertical outputs.
- Fixed viewport option for DSK web pages; legacy area mode preserved.
- Source adjustments reflected in backstage and switcher thumbnails.
- DSK panel fix for older configurations.

### 1.3.37

- Soundtrack panel with ambient audio playlist.
- Repeat one, repeat list or play once; volume, mute, seek and transport.
- Soundtrack channel in the audio mixer.
- Session restoration feedback.

### 1.3.36

- Background video independent from Playout, media library and thumbnails.
- Dedicated muted looping player and restoration on the next session.
- Animated GIF backgrounds for the stage.
- Removing a background removes its GIF asset or IndexedDB file.

### 1.3.35

- Aligned QR codes.
- Top bar no longer clips Record/Go live on desktops and Android.
- Mobile portrait and landscape layouts reviewed.
- Compact QR code on phones in landscape.

### 1.3.34

- Microphone and audio output selection for intercom in the studio and camera page.
- Live switching and persisted preferences.

### 1.3.33

- Production intercom in the host panel and camera page.
- Global/group/individual PTT, IFB and standalone `/intercom/:id` page.
- Mini Intercom + Cut panel.

## 2026-10

### 1.3.32

- Remote camera with centered QR, 1080p/720p and high bitrate.
- Per-link quality and local network selector.

### 1.3.31

- Auto play for videos in program/stage.
- One video at a time and persisted preference.

### 1.3.30

- Graphics hub with accordions.
- Unified banners and an On Air list.
- Template Studio in a separate window.

### 1.3.29

- Speaker/AEC mode and guest pre-check.
- Studio × Program switcher indicators.

### 1.3.28

- Host camera without a watchdog.
- Guest return mirrors the program output.
- Render loop with ACK and backpressure.
