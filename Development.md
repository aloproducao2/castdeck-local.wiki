# Development

## Requirements

- **Node.js 20+**.
- **FFmpeg**, **cloudflared** and **MediaMTX**; official builds bundle them.
- A Chromium-based browser for testing guests and the studio.

## Run locally

```bash
npm install
npm start
```

The host opens at `http://localhost:3000`. Guests use the local network (`https://<ip>:3443`) or the tunnel created by the app.

## Repository layout

- `server/` — local server and signaling.
- `public/` — web UI and assets.
- `native/ndi-bridge/` — Rust NDI bridge (uses the installed NDI Runtime).
- `build/` — build, version and packaging scripts (including the Windows installer).
- `test/` — end-to-end tests using a real browser.

## Tests

```bash
npm run test:guest
npm run test:cohost
npm run test:turn
npm run test:tunnel
```

Run the tests for the area changed as well. Before publishing: syntax checks, end-to-end tests and a manual test when the change affects calls or video.

## Build

```bash
npm run build:exe       # Windows
npm run build:android   # Android APK
npm run build:all       # all platforms
```

A single version comes from `package.json`; use the version script instead of editing it manually.
