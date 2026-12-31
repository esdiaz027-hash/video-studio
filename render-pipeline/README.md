# grokbot-render-pipeline

A free, open-source, hardware-adaptive parallel renderer for browser-based animations (HTML/CSS/JS, Canvas 2D, PixiJS, Three.js, GSAP/HyperFrames-style compositions). It renders deterministic, time-seekable compositions to H.264 MP4 with FFmpeg, splitting frames across CPU cores locally or across standard GitHub Actions runners. No paid services, APIs, or GPUs are required.

## How it works

1. **Detect hardware** (`src/detect.mjs`): CPU count, available RAM, whether a real GPU device exists, and available FFmpeg encoders. Worker count is chosen automatically and capped by available memory.
2. **Probe the composition**: one headless Chrome page loads the HTML and detects the seek protocol, duration, whether the page is a single full-size `<canvas>`, and WebCodecs H.264 support.
   Supported seek protocols (auto-detected):
   - `window.seekTo(t)` (+ `window.READY`, optional `window.DUR`)
   - HyperFrames-style `hf-seek` events and GSAP `window.__timelines.main`
   - frame-indexed `window.at(frameIndex)` (+ `window.ready`, `window.info.n`)
   - `window.__renderFrame(t, frameIndex)`
3. **Choose the browser GL backend**: if the HTML uses WebGL/Three.js/PixiJS and no GPU exists, Chrome runs with ANGLE SwiftShader. For 2D Canvas/DOM scenes on CPU-only machines it uses `--disable-gpu`, which measured about 5.4x faster per frame than SwiftShader on the benchmark machine (834.8 ms vs 153.5 ms per frame, single page).
4. **Render chunks in parallel**: frames are split evenly across worker Chrome instances. Each worker encodes its own MP4 chunk.
   - `cdp` mode (default on CPU-only machines): Chrome DevTools `Page.captureScreenshot` (JPEG q92) piped to FFmpeg `libx264` (CRF 18, preset veryfast), converted to TV-range `yuv420p`.
   - `mediabunny` mode: in-browser WebCodecs H.264 encoding straight from the `<canvas>` via [Mediabunny](https://github.com/Vanilagy/mediabunny), no screenshot round-trip. Faster, slightly lower similarity to the reference (see benchmarks).
5. **Skip identical frames (optional)**: if the composition defines `window.getFrameKey(t, frameIndex)`, consecutive frames returning the same key reuse the previous frame instead of re-drawing and re-capturing. Output frames are unchanged.
6. **Join**: chunks are concatenated with FFmpeg stream copy (`-f concat -c copy`, no re-encode). Optional audio is muxed as AAC 192k.

Extra shared assets (for example a Three.js runtime served at `/three/...`) can be exposed with `RENDER_ASSET_ROOTS=/path/one:/path/two`. The browser executable can be overridden with `RENDER_BROWSER`.

## Measured benchmarks

Benchmark machine: Linux x86_64, 8 CPU cores (Intel Xeon), 15 GB RAM, no GPU, Node 24, Google Chrome 157, FFmpeg 7.1.6.
Test content: a 1080x1920, 30 fps Canvas 2D animated episode.

### 10-second clip (300 frames)

| Method | Workers | Wall clock | ms/frame | Speedup | Size | Quality vs baseline |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| Baseline: single-page Playwright JPEG screenshots piped to FFmpeg | 1 | 120.11 s | 400.4 | 1.0x | 10.62 MB | reference |
| Parallel CDP + libx264 CRF 18 | 8 | 15.35 s | 51.2 | 7.8x | 8.83 MB | SSIM 0.9773, PSNR 39.55 dB |
| Parallel Mediabunny WebCodecs | 8 | 9.83 s | 32.8 | 12.2x | 10.22 MB | SSIM 0.9561, PSNR 38.44 dB |

### Full episode, 44.93 s (1,348 frames) with audio mux

| Method | Workers | Wall clock | ms/frame | Size | Quality vs the existing episode MP4 |
| --- | :---: | :---: | :---: | :---: | --- |
| Baseline (estimated from the measured 400.4 ms/frame) | 1 | ~540 s | 400.4 | 30.04 MB | reference |
| Parallel CDP + libx264 | 8 | 55.28 s | 41.0 | 40.31 MB | SSIM 0.9785, PSNR 40.61 dB |
| Parallel Mediabunny (12 Mbps) | 8 | 26.11 s | 19.4 | 67.67 MB | SSIM 0.9639, PSNR 39.69 dB |

Resolution, frame rate, and frame count were identical in every output. The small SSIM/PSNR differences come from the JPEG capture step, encoder choice, and color-range conversion; CDP mode is the default when quality matters most.

### Bundled templates (with frame-key skipping)

| Template | Length | Rendered / skipped frames | Wall clock |
| --- | --- | --- | :---: |
| `templates/pixi-starter/index.html` (PixiJS v8, WebGL) | 6.0 s, 180 frames | 123 / 57 | 21.01 s |
| `templates/hyperframes-starter/index.html` (HTML/CSS) | 5.0 s, 150 frames | 93 / 57 | 8.23 s |

## Usage

```bash
npm ci

# Default (auto-selects mode and workers)
./render path/to/index.html --aspect 9:16 --fps 30 --out output.mp4

# With audio
./render path/to/index.html --aspect 9:16 --fps 30 --audio path/to/mix.wav --out output.mp4

# Force a mode
./render path/to/index.html --mode cdp --crf 18 --out output.mp4
./render path/to/index.html --mode mediabunny --bitrate 12000000 --out output.mp4

# Compare quality
node src/quality.mjs reference.mp4 candidate.mp4

# Show detected hardware
node src/detect.mjs
```

Requirements: Node 20+, FFmpeg/ffprobe, and Chrome or Chromium.

## GitHub Actions (free standard runners on public repositories)

`.github/workflows/render-video.yml` runs on standard `ubuntu-latest` runners:

1. **Render chunks**: 4 parallel jobs, each rendering one quarter of the frames (`--chunk-index` / `--chunk-count 4`) and uploading its chunk as an artifact (1-day retention).
2. **Assemble**: downloads the chunks, concatenates them with stream copy, muxes optional audio, and uploads the `final-video` artifact (7-day retention).

Start it from the **Actions** tab, choose **Parallel Animation Render (Free CPU Matrix)**, then **Run workflow**. Inputs: `target` (default `templates/hyperframes-starter/index.html`), `aspect`, `fps`, `duration`, `audio`, `mode`. It can also be started from the GitHub mobile app or a phone browser, and the artifact can be downloaded there.

The workflow uses the runner's preinstalled Chrome and FFmpeg and installs them only if missing.

## Licenses and free-tier limits (checked December 2026)

| Tool | License | Notes |
| --- | --- | --- |
| PixiJS | MIT | Free, open source |
| HyperFrames | Apache-2.0 | Free, open source |
| Mediabunny | MPL-2.0 | Free, open source |
| FFmpeg | LGPL-2.1+ / GPL-2.0+ | Free, open source |
| GitHub Actions | GitHub terms | Standard runners are free and unlimited for public repositories (Linux `ubuntu-latest`: 4 vCPU, 16 GB RAM). Private repositories on GitHub Free draw from included compute usage. Each job can run up to 6 hours. |

## Free fallback

If GitHub Actions is unavailable or a limit is reached, run the same command locally on any Linux/macOS machine with Node, Chrome, and FFmpeg: `./render path/to/index.html --out output.mp4`. It uses the same chunking and concat logic, so results match.
