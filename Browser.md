# Browser source

The **Browser** source opens a web page and uses it as a live video source in the studio.

## Add

1. Open **+ Camera**.
2. Choose **Browser — página web**.
3. Enter a name and an `http(s)` URL.
4. Click **Add Browser**.

The page is rendered by the local server and enters the stage like any camera. The source follows the studio preset: 720p30/60, 1080p30/60 or 4K30/60.

## Interact

Click the **Interact** action on the thumbnail:

- click and drag the page;
- focus the preview and type with the keyboard;
- send text to page fields;
- change the URL and click **Go**;
- reload the page.

## Audio

Page audio appears as a **BROWSER** channel in the Mixer and follows the monitor return.

## Delete and actions

- Use the **trash** action on the thumbnail.
- Right-click any thumbnail to open the actions panel.

## Limits

- Up to 2 Browser sources at 720p/1080p or 1 at 4K.
- On Windows, 1.4.3 uses the native CEF host (shared texture + audio + 4K). Other platforms fall back to Edge headless.
- Mouse wheel scroll, UI language and basic adblock ON/OFF are available.
