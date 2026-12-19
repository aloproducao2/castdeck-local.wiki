# Development

## Requirements

- **Node.js 20+** and npm.
- **FFmpeg**, **cloudflared** and **MediaMTX** for local development; official builds bundle them.
- A **Chromium-based browser** (Edge or Chrome) for the studio and browser tests.
- Optional: Rust toolchain for native bridges/launcher, JDK + Android SDK for APK builds, WSL for AppImages when building on Windows.

## Run locally

```bash
npm install
npm start
```

The host opens at `http://localhost:3000`. Guests use the local network (`https://<ip>:3443`) or the tunnel created by the app.

## Repository layout

- `server/` — local server, FFmpeg integration, signaling, recordings, captions, API v1 and tunnel.
- `public/` — web UI, studio engine (`public/js/studio/`), styling and bundled assets.
- `native/`, `crates/` — native bridges and Rust workers (CEF host, caption workers, NDI, OMT, etc.).
- `src-tauri/` — desktop launcher.
- `android/` — Android WebView host and APK project.
- `build/` — build, version, installer and packaging scripts.
- `test/` — unit, integration and browser E2E tests.

## Tests

Useful entry points; run the suite for the area you changed:

```bash
npm run test:unit
npm run test:audio-bus          # unit + streaming + vertical recording
npm run test:multirec           # Multi-Rec with Program/Master audio, tracks and files
npm run test:audio              # local recording E2E
npm run test:audio-pgm
npm run test:guest
npm run test:cohost
npm run test:onair
npm run test:api
```

Headless browser tests use Edge/Chrome via CDP and temporary data directories. Check the first lines of each `test/*.mjs` for ports and prerequisites.

Before publishing: syntax checks (`node --check`), tests for the changed area, static checks and a manual test when the change affects calls, video or audio.

## Build

```bash
npm run build:exe               # Windows portable (current platform)
npm run build:all               # Windows, Linux and macOS binaries
npm run build:android           # Android APK
npm run build:appimage          # Linux AppImages
npm run build:installer         # Windows installer
npm run release -- --notes "…"  # full release: build, publish site, source package, deploy
```

A single version comes from `package.json`; use `npm run version:next` or the release script instead of editing it manually.

## License

CastDeck is **AGPL-3.0-or-later** with an optional commercial license. See [License](License), `LICENSE`, `NOTICE` and `COMMERCIAL-LICENSE.md`. Contributions require the CLA (`CLA.md`).
