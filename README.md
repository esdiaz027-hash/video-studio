# Video Studio (`video-studio`)

A **unified, CPU-first, zero-GPU optimized** video production monorepo combining **29 deduplicated animation, explainer video, campaign/story, free open-source audio/voice AI, and 3D upgrade skills**, a shared multi-core rendering kit (`kit/`), and the parallel Chrome + FFmpeg render pipeline (`render-pipeline/`).

> Consolidated from `video-studio-skills`, `video-studio-skills-cpu`, `grokbot-render-pipeline`, and all custom Antigravity skills — deduplicated to keep the latest CPU-optimized engines and skill instructions.

---

## Repository Structure

| Path | Description |
|---|---|
| `skills/` | **29 unique skills** (visual animation styles, campaign/reel builders, story structure, 10-pass 3D upgrade, and 5 open-source audio/voice AI skills). |
| `kit/` | Shared CPU-optimized Three.js + GSAP + Playwright multi-core rendering kit, `cpu_upgrade.js`, and ASR word alignment (`words.py`). |
| `render-pipeline/` | Standalone free open-source parallel Chrome + FFmpeg rendering pipeline (local CLI + GitHub Actions matrix in `.github/workflows/render-video.yml`). |
| `tests/` | End-to-end verification suite (`verify_all.py`) covering metadata, syntax, live rendering, and audio/video mastering. |
| `install.sh` | One-command installer to symlink or copy all 29 skills into `~/.gemini/skills` or `~/.claude/skills` and set up `kit/`. |

---

## Why This CPU-First Architecture Is Dramatically Faster

| Bottleneck | CPU Optimization | Impact |
|---|---|---|
| Single sequential Chromium worker | **Engine-aware multi-core parallel worker pool** (`kit/render.mjs`, `zach-d-films/engine/render.mjs`, and `render-pipeline/`): all cores for 2D, `floor(cores/2)` for SwiftShader 3D + lossless `ffmpeg -c copy` concat | **2×–4× faster** with 50% less RAM on 3D |
| Lossless PNG compression per frame (`type: 'png'`) | **Fast CDP JPEG capture** (`optimizeForSpeed: true`) piped as `mjpeg` + optional `window.getFrameKey` duplicate-frame skip | **5×–8× faster** frame capture on CPU |
| Full 30fps native 1080p software WebGL + MSAA + heavy shadows | **CPU Quality Presets (`--preset turbo \| draft \| balanced \| final`)**: `turbo` captures 540p @ 15fps → Lanczos 1080×1920 + SIMD `framerate=fps=30` smooth interpolation | **6×–15× faster** per 3D output frame |
| Heavy GPU `/upgrade` (`Reflector`, per-frame 2048px shadows, Three.js `EffectComposer`) | **CPU-Engineered 10-Pass `/upgrade` (`kit/cpu_upgrade.js`) + FFmpeg SIMD `--grade cinematic`**: static shadow baking, single-pass Fresnel water, baked vertex AO, vertex-shader particles, native C/SIMD bloom & grading | **10×–20× faster** on upgraded 3D scenes |
| GPU-first TTS / 2.5 GB CUDA PyTorch wheels | **CPU-first AI Audio Stack**: Qwen3-TTS (`Ryan` default narrator), Kokoro-82M ONNX, Kyutai Pocket TTS (`--quantize` int8 CPU cloning), Piper ONNX, SHA-256 per-line TTS cache, NumPy underscore/foley synths, and `--fast` mastering | **Zero GPU needed**; instant re-renders on script edits |

---

## Quick Start (Zero GPU Required)

### Prerequisites
- **Node.js** 18+ (`node`, `npm`)
- **Python** 3.9+ (`python3`)
- **FFmpeg** (`ffmpeg` and `ffprobe` on `PATH`)

### Install All 29 Skills

```bash
git clone https://github.com/esdiaz027-hash/video-studio.git
cd video-studio

# 1. Install all 29 skills into Antigravity (~/.gemini/skills) + shared rendering kit:
bash install.sh

# Or install for Claude Code (~/.claude/skills):
bash install.sh --target ~/.claude/skills

# 2. CPU-First Open-Source Voice & Audio AI setup profiles (no CUDA bloat!):
bash install.sh --voice      # Kokoro-82M ONNX + multi-threaded Parakeet alignment (~1 GB)
bash install.sh --voice-pro  # + CPU-only PyTorch + Kyutai Pocket TTS (CPU voice cloning) + Piper ONNX
```

> **Windows (PowerShell):** Run `powershell -ExecutionPolicy Bypass -File .\kit\setup.ps1 -VoicePro`, then link/copy `skills/*` alongside `kit/`.

---

## Parallel Render Pipeline (`render-pipeline/`)

Render any HTML/Canvas/PixiJS/HyperFrames composition locally or across a free 4-runner GitHub Actions CPU matrix (`.github/workflows/render-video.yml`):

```bash
cd render-pipeline
npm install
./render templates/hyperframes-starter/index.html --aspect 9:16 --fps 30 --out out.mp4
```

See [`render-pipeline/README.md`](render-pipeline/README.md) for full CLI options and GitHub Actions usage.

---

## Skill Catalog (29 Skills)

### Master Orchestrator (1 Skill)
| Skill | Description |
|---|---|
| [`video-studio`](skills/video-studio/SKILL.md) | Unified entry point combining the animation, upgrade, and open-source audio/voice AI skills with Qwen3-TTS `Ryan` default narration. |

### Free Open-Source Audio, Voice & Sound Design AI (5 Skills)
| Skill | Engines (License) | Description |
|---|---|---|
| [`voice-studio`](skills/voice-studio/SKILL.md) | **Qwen3-TTS (`Ryan` default)**, **Kokoro-82M ONNX**, **Kyutai Pocket TTS**, **Piper ONNX**, **VoxCPM2** | Multi-engine narration, CPU voice cloning, SHA-256 per-line disk cache, word alignment, SRT captions, and `lipsync.json` mouth curves. |
| [`dialogue-studio`](skills/dialogue-studio/SKILL.md) | **Dia2** / **Pocket TTS** / **Kokoro** / **Piper** / **Qwen3** | Multi-character conversations with stereo panning, overlap, turn timestamps, and per-character `lipsync_<speaker>.json`. |
| [`sfx-foley`](skills/sfx-foley/SKILL.md) | **Procedural Foley Synth** / **MMAudio** / **TangoFlux** | Instant 48 kHz stereo spot SFX cue sheets + optional frame-synced video-to-audio foley. |
| [`music-score`](skills/music-score/SKILL.md) | **Vectorized NumPy Underscore Composer** / **ACE-Step 1.5** | Style-matched 48 kHz stereo underscores + automatic `beats.json` beat-grid export. |
| [`audio-master`](skills/audio-master/SKILL.md) | **Multi-threaded FFmpeg EBU R128** + optional DeepFilterNet3 / Demucs | Voice polish/denoising, sidechain auto-ducking, `-14 LUFS` broadcast mastering, lip-sync & beat extraction, MP4 muxing, and `audio_qa.json`. |

### Visual Animation & 3D Upgrade Skills (17 Skills)
- **Story & Explainers:** [`cartoon-3d-short`](skills/cartoon-3d-short/SKILL.md), [`zach-d-films`](skills/zach-d-films/SKILL.md), [`stick-figure`](skills/stick-figure/SKILL.md), [`vox`](skills/vox/SKILL.md), [`kurzgesagt`](skills/kurzgesagt/SKILL.md), [`anthropic`](skills/anthropic/SKILL.md)
- **Data, Tech & Minimal Motion Graphics:** [`breakdown`](skills/breakdown/SKILL.md), [`map-route`](skills/map-route/SKILL.md), [`graph`](skills/graph/SKILL.md), [`dan-koe`](skills/dan-koe/SKILL.md), [`minimalistic-graphics`](skills/minimalistic-graphics/SKILL.md)
- **Retro & Game-World 3D:** [`minecraft`](skills/minecraft/SKILL.md), [`roblox`](skills/roblox/SKILL.md), [`low-poly`](skills/low-poly/SKILL.md), [`ps2`](skills/ps2/SKILL.md), [`sims`](skills/sims/SKILL.md)
- **Visual Upgrade Pipeline:** [`upgrade`](skills/upgrade/SKILL.md)

### Serialized Reel Campaigns & Short-Form Storytelling (6 Skills)
- [`last-town-reel`](skills/last-town-reel/SKILL.md) — 9:16 isometric survival-town builder reels with Three.js compounds, HUD pills, vote cards, and word-synced captions.
- [`survival-war-2d-stick`](skills/survival-war-2d-stick/SKILL.md) — 30-Day Survival War (YouTube vs Instagram vs TikTok) fluid 2D Canvas stick-figure campaign simulator.
- [`survival-war-3d-stick`](skills/survival-war-3d-stick/SKILL.md) — 30-Day Survival War Three Factions 3D Three.js stick-figure campaign simulator.
- [`survival-war-cartoon-3d`](skills/survival-war-cartoon-3d/SKILL.md) — 30-Day Survival War in the inked 2D-on-3D `cartoon-3d-short` visual style.
- [`modern-story-arc`](skills/modern-story-arc/SKILL.md) — Short-form social feed scripting framework (hooks, mini-peaks, re-hooking, retention).
- [`fried`](skills/fried/SKILL.md) — Viral second-person deadpan comedy story scripts (`@nicosfried` TikTok/Reels/Shorts style: outcome-first hooks, "fried logic" escalations, double-down/loop closers, and share-trigger captions).

---

## Verification

```bash
python3 tests/verify_all.py
```

Validates all **29 skills** end-to-end on CPU: YAML metadata, Python/JS/Bash syntax, live Playwright rendering of all 13 `build.py` skills, full 1080×1920 H.264 MP4 renders (`dan-koe`, `minecraft`), `stick-figure` & `zach-d-films` engines, and live audio synthesis + mastering + MP4 muxing.

---

## License

MIT — see [LICENSE](LICENSE).
