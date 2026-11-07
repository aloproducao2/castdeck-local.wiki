# Version history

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
