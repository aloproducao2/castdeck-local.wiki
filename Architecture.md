# Architecture

CastDeck Local is a live production studio that runs on the host device. The browser UI, studio engine and local server work together; media only goes to destinations chosen by the operator.

## Components

| Layer | Responsibility |
|---|---|
| Local server | Node/Express HTTP API, WebSocket signaling and ingest, FFmpeg/RTMP/SRT, recordings, captions, NDI bridge, tunnel and update metadata |
| Web UI | Studio, guest room, Cast Call online, projector, replay, remote control, audio popout and output pages |
| Studio engine | Canvas compositor, WebAudio mixer with Program + buses A–G, scenes, media, cameras, captions, intercom and replay |
| Capture and encoding | Browser MediaRecorder streams for the main output and Multi-Rec; local FFmpeg encodes/muxes destinations and MP4 recordings |
| Native bridges | NDI, DeckLink, browser host (CEF), AirPlay/Miracast/OMT and desktop launcher |
| Android app | WebView host with the same studio UI, signaling and local recording |
| Build and site | Cross-platform builds, landing page, release metadata and public documentation |

## Media flow

```text
cameras / mic / screen / media / browser / guests
        |
        +--> WebAudio mixer: Program bus + aux buses A-G
        |         |
        |         +--> program audio track(s) --> MediaRecorder / WebSocket
        |
        +--> canvas compositor (horizontal 16:9 and optional vertical 9:16)
                  |
                  +--> main Broadcaster --> WebSocket --> local server --> FFmpeg --> RTMP/SRT/MP4
                  |
                  +--> Multi-Rec: one MediaRecorder per source --> WebSocket --> server --> WebM files
```

The browser encodes the main program (H.264/VP8/VP9 + Opus in WebM) and sends it over a local WebSocket to the server, which feeds FFmpeg for streaming and recording. Multi-Rec uses a separate WebSocket per source; the server writes the bytes and optionally converts to MP4 with FFmpeg.

## Audio routing

- **Program (Master):** stage audio goes through the Program bus and limiter; this feeds the classic recording/streaming path.
- **Buses A–G:** existing aux sends, post-fader/mute. They are used by Multi-Rec, physical outputs and — since 2.1.82 — Advanced streaming/recording groups.
- **Advanced per-output audio:** one encoder group per orientation + bus, with its own audio track; the default remains the single Program path.
- **Isolation:** every Multi-Rec recording gets an independent audio tap (Program, bus or mic) and the Program recording uses its own canvas capture. This avoids concurrent MediaRecorders sharing the same audio/video track.

## NDI path

```text
NDI source --> native bridge --> FFmpeg (H.264 + Opus) --> SRT --> MediaMTX --> WHEP --> browser
program canvas --> WebSocket --> FFmpeg (UYVY + float32) --> native bridge --> NDI output
```

NDI is optional and disabled by default. Input and output keep independent processes; a failed bridge or FFmpeg is recreated automatically without turning off the subsystem.

## macOS app/DMG (2.1.84)

`build/build-macos-dmg.sh` wraps the raw arm64 and x64 binaries in one universal `CastDeck.app` (launcher selects `uname -m`), signs it ad-hoc and creates a UDZO DMG with an Applications shortcut. The GitHub Actions `macOS DMG` workflow builds it on `macos-latest`; `build/publish-macos-dmg.mjs` downloads the DMG from GitHub, verifies SHA-256, and publishes it on cast.flue.live as an extra option. The app bundle uses update target `macos-dmg` (GitHub); raw binaries keep `macos-arm64`/`macos-x64` (site).

## Invariants

- Program audio is independent from video visibility.
- Optional modules cannot take down the live program.
- With Advanced audio off, streaming and recording use only the Program path, unchanged.
- Multi-Rec does not replace the main Record/Go-live path and never stops the original source streams.
- No media is sent to third parties beyond configured destinations and outputs.
- Local interfaces listen on loopback; guests use HTTPS or the configured tunnel.
