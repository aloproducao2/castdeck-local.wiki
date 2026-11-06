# NDI input and output

NDI is optional and **off by default** to save CPU, memory and network. The small **NDI** button in the top bar is **red** when inactive and **green** when active. Clicking it toggles the subsystem and opens the NDI panel.

## Output

- Publishes the horizontal program as an NDI source on the local network.
- Independent from streaming, recording and the remote guest studio.
- Program audio is published together with video.
- The source name is configurable in the NDI panel.

## Input

- Lists NDI sources visible on the machine/network.
- Adding a source places it in backstage and opens it in the browser.
- The local pipeline publishes **H.264 + Opus over SRT** and serves it to the browser through WHEP, without an intermediate audio conversion.
- Non-standard sizes are padded to a multiple of 4 to avoid H.264/WebRTC decoder artifacts.

## Audio

- The NDI source appears in the **Mixer** with an **NDI** tag.
- It follows the monitor-return routing by default.
- When the source is on stage/program, its audio follows the normal program mix.

## Reconnection

- If the NDI bridge or FFmpeg exits, the server recreates the pipeline.
- The input source stays registered in the studio during a temporary failure.
- The output WebSocket/MediaRecorder reconnects automatically.
- A temporary status/API failure does not turn the NDI subsystem off.

## Requirements

- **NDI Runtime 6.3+** (NDI Tools) installed on the host.
- The app ships a small Rust bridge but does not redistribute the NDI SDK/runtime.
- Allow the app through the firewall on the first run.

NDI® is a registered trademark of Vizrt NDI AB.
