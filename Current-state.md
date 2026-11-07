# Current state

Updated **2026-11-06**.

| Item | State |
|---|---|
| Stable version | **1.4.4** |
| Website / downloads | <https://cast.flue.live> |
| Source release | <https://github.com/aloproducao2/castdeck-local/releases/tag/v1.4.4> |
| Platforms | Windows 10/11, Linux x64/ARM64, macOS Intel/Apple Silicon, Android 7+ |

## 1.4.4

- Unified PGM source rail: grouped backstage is the only source surface.
- Click thumbnail for preview, double-click for direct cut, right-click for actions.
- Reorderable collapsible groups and media list view.
- CEF browser audio/4K/scroll/adblock retained.

## 1.4.3

- Windows Browser source now uses the native CEF host (shared texture, audio, 4K).
- Interact panel enlarged; mouse wheel scroll works.
- Browser language follows the CastDeck UI language.
- Basic adblock enabled by default with ON/OFF toggle.
- 4K source reached 30+ fps in local tests.

## 1.4.2

- **Browser source**: open a URL as a live source in the studio.
- **Interact panel**: click, drag, type, send text, change URL and reload the page.
- Browser source follows the studio preset, including **720p, 1080p and 4K**.
- **4K presets** `2160p30` and `2160p60` for the program, switching, recording and stream.
- Thumbnail **trash** action and **right-click** actions menu.
- Browser audio appears as a **BROWSER** channel in the Mixer.
- Local renderer is Edge headless (compatibility mode); native CEF is still pending.

## 1.4.1

- NDI **input and output** with a dedicated top-bar button (red = off, green = on).
- NDI panel redesigned to match the other studio panels.
- Input uses **SRT H.264 + Opus** with low latency; NDI audio enters the Mixer and monitor return.
- Input bridge and output pipeline reconnect automatically after failures.
- Temporary status/API errors no longer switch NDI off in the interface.
- Windows installer is available next to the portable build.

## 1.4.0

- NDI source/output support in the studio, camera menu and top bar.
- NDI input via the native Rust bridge, MediaMTX and WHEP.
- Program published as an NDI source with audio.
- NDI disabled by default and enabled from the NDI panel.

## 1.3.39

- Soundtrack host-monitor selector in the **Trilha** panel.
- **FONE / FONE OFF** button on the Trilha channel in the audio mixer.
- The soundtrack stays in the program, recording, stream and guest return; only the host monitor changes.
- Preference is saved and synchronized between panel and mixer.

## 1.3.38

- Source framing supports **10–300% zoom**, position and crop.
- DSK layers have independent zoom, pan and crop on horizontal and vertical outputs.
- Web pages inside a DSK can use a **fixed viewport** (1280×720, 1920×1080 or 1024×576) instead of reflowing with the layer area.
- Legacy DSKs without the new page setting keep their original area behavior.
- Backstage and switcher thumbnails reflect source framing.
- Fixed the DSK panel error caused by older configurations.

## 1.3.37

- **Soundtrack** panel with an ambient audio playlist.
- Repeat one track, repeat the list or play once.
- Independent volume, mute, seek, previous/next and progress.
- The soundtrack appears as **Trilha** in the audio mixer.
- Session restoration shows progress and completion feedback.

## 1.3.36

- Background video is independent from Playout, the media library and thumbnails.
- Dedicated muted looping player for the stage background.
- Background video is restored on the next session.
- Animated GIF support for stage backgrounds.
- Removing a background removes its GIF asset or IndexedDB video file.

## 1.3.35

- Aligned QR codes.
- Top bar no longer clips Record/Go live on desktops and Android.
- Mobile portrait and landscape layout reviewed.
- Compact QR code on phones in landscape.

## Planned

- **DSK:** expand from 2 to a maximum of **4 layers** (2 by default + “Add DSK”). No plans for 6 or 8.

## Support

- Guests join from a browser without an account.
- Downloads: <https://cast.flue.live/#downloads>
