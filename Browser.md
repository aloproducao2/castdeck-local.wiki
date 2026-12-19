# Browser source

The **Browser** source opens a web page and uses it as a live video source in the studio.

## Add

1. Open **+ Camera**.
2. Choose **Browser — web page**.
3. Enter a name and an `http(s)` URL.
4. Click **Add Browser**.

The page is rendered locally and enters the stage like any camera. The source follows the studio preset: 720p30/60, 1080p30/60 or 4K30/60.

## Interact

Click the **Interact** action on the thumbnail:

- click and drag the page;
- focus the preview and type with the keyboard;
- send text to page fields;
- change the URL and click **Go**;
- reload the page.

The **Interact** panel in the studio and the dedicated browser window are independent of the program; closing the panel does not stop the source.

## Audio

Page audio appears as a **BROWSER** channel in the Mixer and follows the monitor return and the normal program mix.

## Delete and actions

- Use the **trash** action on the thumbnail.
- Right-click any thumbnail to open the actions panel.

## Limits

- Up to **2 Browser sources** at 720p/1080p, or **1** at 4K.
- On Windows, current builds use the native **CEF** host (shared texture, audio, 4K). Other platforms use the compatibility renderer available in the build.
- Mouse wheel scroll, UI language and basic adblock ON/OFF are available.
- A browser source is still a capture source like a camera: it needs CPU/GPU and should be closed when no longer used.
