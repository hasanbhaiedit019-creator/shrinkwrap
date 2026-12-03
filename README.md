# Shrinkwrap

Fit a video under a size limit (WhatsApp 16 MB, email 25 MB, Slack 100 MB, or a custom size or bitrate). Everything runs in your browser, so the video never leaves your device.

## How it works

- The browser decodes the video frame by frame and re-encodes it with the WebCodecs API (H.264 or H.265).
- The target size is turned into a video bitrate: `bitrate = target bytes × 8 ÷ duration − audio bitrate`.
- Audio is decoded with the Web Audio API and re-encoded as AAC.
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (MIT) packs the result into an MP4 file.

## Run it

Open `index.html` through a local server (WebCodecs needs `https://` or `localhost`):

```
python3 -m http.server 8000
```

Then visit http://localhost:8000 in Chrome or Edge.

## Deploy with GitHub Pages

Settings → Pages → Deploy from a branch → `main` / `(root)`.

## Limits

- Best in Chrome or Edge on desktop. Other browsers may lack WebCodecs or the AAC and H.265 encoders.
- Frames are read by seeking, so long or 4K videos are slow.
- The audio track is decoded into memory, so very large files can run out of memory.
- Output is always MP4, and the size lands close to the target, not exactly on it.

## License

MIT. Includes `vendor/mp4-muxer.js` (MIT, see `vendor/mp4-muxer.LICENSE`).
