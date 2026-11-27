# CLIPORA — Video Studio

Responsive, browser-based video clipping, compression, and resizing app. Processing uses FFmpeg WebAssembly in the browser (no server/API key).

## Deploy to GitHub Pages
1. Create a new GitHub repository (for example `clipora`).
2. Upload `index.html`, `style.css`, `app.js`, and this README at the repository root.
3. In repository **Settings → Pages**, select **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then Save.
5. Wait for the Pages deployment and open the generated URL.

## Usage
- Open the site and upload a video.
- Use **Create clips** to split the selected time range into clips (or choose single clip mode).
- **Compress video** compresses a video separately.
- **Resize video** formats the video into 9:16, 1:1, or 16:9.
- Download results individually.

## Notes / limitations
- The first processing session loads FFmpeg WebAssembly from jsDelivr; internet access is required to load the engine.
- Files are processed locally in the browser after the engine loads. No app backend is used.
- Large videos can exhaust browser memory or take a long time; use shorter/smaller source videos if processing fails.
- Clip splitting is interval-based, not AI highlight selection.
- No automatic transcription, animated captions, subject tracking, or true AI upscale is included.
- Output is MP4/H.264 with browser-based FFmpeg; support and performance depend on browser/device.
