---
name: last-town-reel
description: Creates 9:16 vertical isometric survival-town builder reels ("You Build the Last Town" style) with Three.js low-poly fenced compounds, glowing amber/purple top stat HUD pills, mint-bordered interactive rules or vote poll cards, cream top-comment cards, word-synced bold outlined captions, and broadcast -14 LUFS Qwen3-TTS Ryan voiceover + music + SFX. Built with strict model-tier delegation so the best model handles creative 3D/HUD/QA work while lower-tier models handle setup, audio generation, rendering, and mastering.
---
# /last-town-reel — Isometric Survival Town Builder Reel

Produces 1080×1920 (9:16, 30 fps) interactive audience-driven survival-town reels matching the "You Build the Last Town" aesthetic (isometric fenced compound, olive corrugated Scrap Shacks, campfire, survivors, creeping zombies outside the fence, glowing amber/purple stat HUD pills, mint-bordered Rules / `YOU VOTED` bar card, cream Top Comment card, bold outlined word-synced captions, and **Qwen3-TTS `Ryan`** voiceover).

## Model-Tier Routing (Always Follow to Save Usage)

Split every episode cleanly between high-tier and low-tier models:

| Phase | Model Tier | What It Owns |
|---|---|---|
| **1. Environment / Audio Pipeline** | **`flash` subagent** | Install `ffmpeg`/`three`/`qwen-tts`/`soundfile`/`numpy` (with CPU PyTorch wheel on CPU-only machines) if missing; synthesize per-line narration WAV using **Qwen3-TTS `Ryan`** (`Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice`, speaker `Ryan`, English) + silence/breath trim + RMS normalization + word timestamps (`vo.words.json`, `lines.json`); generate `music.wav` (`music-score`) and `sfx.wav` (`sfx-foley`). |
| **2. Script, 3D Town & HUD Design** | **Main / Best Model (`pro` / inherit)** | Write episode beats & `episode.json` (stats, shacks/tents/farms/towers, `"rules"` vs `"vote"` card, top comment); customize Three.js 3D props, camera keyframes, and HUD choreography in `template.html`. |
| **3. Preview Sheet & Full Render** | **`flash` subagent** | Run `render.py --snaps ... --sheet preview_sheet.png`, then run turbo 15→30 fps CPU render (`render.py --render --width 540 --height 960 --render-fps 15 --out-fps 30 --workers 2 --grade cinematic`) and `audio-master/master.py mix` (`-14 LUFS`) + `qa`. |
| **4. Visual Keyframe QA & Polish** | **Main / Best Model (`pro` / inherit)** | Inspect `preview_sheet.png` and final graded frame with `view_file`; fix any framing, card overlap, or HUD spacing issues before final delivery. |

## Reusable Workspace Blueprint

The Episode 1 reference implementation lives in `/home/antigravity/last-town-ep1/`:
- `episode.json` — Episode stats (`survivors`, `beds`, `plots`, `scrap`, `food`, `blueprints`, `defense`, `nextShack`), town scale (`shacks`, `survivors`, `outsideSurvivors`, `zombies`), center card rows (`HOW YOU BUILD IT` or `YOU VOTED`), and cream comment card (`author`, `tag`, `body`, `highlight`, `likes`).
- `template.html` — Three.js isometric wasteland, diagonal highway, fenced compound, procedural corrugated-roof shacks, campfire + embers, survivors, zombies with glowing eyes, hologram blueprints (Scrap Shack / Watchtower), pixel-faithful HUD, and deterministic `window.renderAt(t)`.
- `render.py` — Ephemeral local HTTP server + Playwright headless Chrome SwiftShader renderer (`--snaps` contact sheet mode and multi-worker `--render` turbo 15→30 fps Lanczos + FFmpeg SIMD cinematic grade mode).
- `fonts/` — Bundled `Anton`, `BarlowCondensed`, and `BlackOpsOne` TrueType fonts.

## Creating a New Episode (Ep 2, 3, ... 6+)

1. **Duplicate** `/home/antigravity/last-town-ep1` to `/home/antigravity/last-town-ep<N>` (via a `flash` subagent).
2. **Update `episode.json`** with the real carried-over numbers, built structure counts, top comment, and either `"mode": "rules"` or `"mode": "vote"` (`YOU VOTED` bar chart with `WINNER` / `ONE BEHIND` rows).
3. **Generate narration + audio** via a `flash` subagent using **`voice-studio` with Qwen3-TTS `Ryan`** (`--engine qwen3 --mode custom --voice Ryan --language English`, trimming leading/trailing silence & any brief opening breath artifact and RMS-normalizing to `-16 dBFS`) + `music-score --style zach-d-films` + `sfx-foley`.
4. **Update camera/beat timings** in `template.html` on the main model to match the new `audio/lines.json`.
5. **Snap → Visual QA → Render → `-14 LUFS` Master** via `flash` subagent + main-model visual inspection of `preview_sheet.png`.