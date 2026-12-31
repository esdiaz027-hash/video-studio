---
name: voice-studio
description: 'Free, open-source multi-engine AI voiceover, voice design, and zero-shot voice cloning skill. Default saved narrator voice: Alibaba Qwen3-TTS Ryan (Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice, speaker Ryan, English; CPU & GPU ready). Also supports Pocket TTS, VoxCPM2, Piper, and Kokoro-82M. Outputs script-timed WAVs, word timestamps, SRT captions, and frame-accurate lip-sync curves for any animation skill. Use when the user runs /voice-studio or asks for AI voiceover, narration, voice cloning, custom character voices, or better free open-source TTS.'
---
# /voice-studio — Open-Source AI Voiceover, Voice Design & Cloning

Generates studio-grade voiceovers locally using **100% free, commercially permissive (Apache-2.0 / MIT) open-source TTS models**—no ElevenLabs or paid API keys required.

Produces drop-in audio assets compatible with every animation skill in this repo (`stick-figure`, `zach-d-films`, `cartoon-3d-short`, `last-town-reel`, `survival-war-3d-stick`, `vox`, `kurzgesagt`, `anthropic`, and all 13 `build.py` skills):
- `audio/vo.wav` — silence-trimmed, beat-paced, loudness-normalized voiceover track
- `audio/line_XX.wav` & `audio/lines.json` — per-sentence stems and exact timestamps
- `audio/vo.words.json` & `audio/vo.srt` — word-level timings and subtitles (via `kit/words.py` Parakeet or `faster-whisper`)
- `audio/lipsync.json` — frame-accurate mouth-open curve (`0.0..1.0` at 30/60 fps) for `zach-d-films` (`setMouth`), `cartoon-3d-short`, `stick-figure`, `roblox`, and `sims`

---

## User's Saved Default Narrator Voice: Qwen3-TTS `Ryan`

Unless the user explicitly requests a different speaker or engine, **always use Alibaba Qwen3-TTS `Ryan`** for video narration:
- **Engine / Model:** `Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice` on CPU (or `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice` when a GPU is available)
- **Speaker / Language:** `speaker="Ryan"`, `language="English"`
- **CLI invocation:**
  ```bash
  "$PY" skills/voice-studio/generate.py script.json --engine qwen3 --mode custom --voice Ryan --language English --out audio/vo.wav
  ```
- **CPU Setup (fast, avoids 3 GB CUDA download):**
  ```bash
  pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
  pip install -U qwen-tts soundfile
  ```
- **CPU Runtime & Quality Best Practices:**
  - Set `OMP_NUM_THREADS=4`, `MKL_NUM_THREADS=4`, `torch.set_num_threads(4)`, `device_map="cpu"`, and `dtype=torch.float32` (~5× real-time on 4 vCPUs, ~3–4 min for a 45 s Short; SHA-256 per-line cache in `audio/.tts_cache/` skips unchanged lines on edits).
  - Trim leading/trailing silence on each generated line and check for/trim any rare opening breath/sigh artifact before the first spoken word.
  - RMS-normalize each line to `-16 dBFS` (peak-capped at `0.92`) so loudness is uniform across lines before `-14 LUFS` broadcast mastering in `audio-master`.

---

## Choosing an Open-Source Engine

| Engine | Model & Upstream | License | Hardware | Languages | Key Superpower |
|---|---|---|---|---|---|
| **`qwen3`** *(Saved Default)* | [Alibaba Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) (`0.6B` CPU / `1.7B` GPU) | **Apache-2.0** | CPU (`0.6B`, ~5× RT) or GPU (`1.7B`, real-time) | 10 (en, zh, ja, ko, de, fr, ru, pt, es, it) | **Default narrator (`Ryan`)**, plus `Aiden`, Voice Design (`1.7B-VoiceDesign`), emotion `--instruct`, & 3 s cloning |
| **`pocket`** | [Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts) (100M / 18M / 7M) | MIT / CC-BY-4.0 | **CPU-only** (~6× real-time) | 7 (en, fr, de, es, it, pt, nl) | Fast CPU fallback & instant WAV voice cloning |
| **`voxcpm`** | [OpenBMB VoxCPM2](https://github.com/OpenBMB/VoxCPM) (2B) | **Apache-2.0** | GPU (≥8 GB VRAM) | **30 languages** | Tokenizer-free diffusion-AR, native **48 kHz** output, Voice Design & Controllable Cloning |
| **`kokoro`** | [Kokoro-82M ONNX](https://github.com/thewh1teagle/kokoro-onnx) (82M) | **Apache-2.0** | **CPU-only** (~10× real-time) | en (+ multi-lang) | Lightweight fast-draft fallback (~300 MB), supports **voice blending** (`af_heart:0.6+am_michael:0.4`) |

### Decision Rule
1. **Default for all videos (CPU or GPU)** → `--engine qwen3 --mode custom --voice Ryan --language English` (uses `0.6B-CustomVoice` on CPU, `1.7B-CustomVoice` on GPU).
2. **Want to invent a custom narrator/character voice from a text prompt** → `--engine qwen3 --mode design --instruct "Warm energetic science documentary narrator, crisp American English"`.
3. **Need an ultra-fast temporary draft on CPU before final Ryan render** → `--engine pocket` or `--engine kokoro`.
4. **Have a GPU and want 48 kHz studio fidelity or 30 languages** → `--engine voxcpm`.

---

## One-Time Setup

```bash
SKILL_DIR="<base directory of this skill>"
KIT=$(python3 -c 'import os,sys;print(os.path.realpath(os.path.join(sys.argv[1],"..","..","kit")))' "$SKILL_DIR")
PY="$KIT/.venv/bin/python"

# Option A (Default): Qwen3-TTS (Apache-2.0 — Ryan narrator, CPU-safe PyTorch install)
"$KIT/.venv/bin/pip" install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
"$KIT/.venv/bin/pip" install -U qwen-tts soundfile

# Option B: Fast CPU alignment + fallback voices (Kokoro + Parakeet word alignment)
bash "$KIT/setup.sh" --voice

# Option C: Add Pocket TTS (CPU voice cloning, MIT) to an existing venv
"$KIT/.venv/bin/pip" install pocket-tts scipy

# Option D: Add VoxCPM2 (Apache-2.0 48kHz 30-language Voice Design + Clone, GPU ≥8GB)
"$KIT/.venv/bin/pip" install -U voxcpm soundfile
```

Check what is currently installed on this machine:
```bash
python3 "$SKILL_DIR/generate.py" --doctor
```

---

## Script Input Formats

`generate.py` accepts `--text "..."`, a plain `.txt` file (one line per sentence), or a `script.json` file in either format:

**1. Simple sentence list** (100% compatible with `stick-figure` and `zach-d-films`):
```json
[
  "Could ancient Roman armor actually stop a modern bullet?",
  "Most people assume solid steel plate would bounce it right off.",
  "But physics has a nasty surprise."
]
```

**2. Rich cue objects** (per-line emotion/direction, speaker override, and custom beat pauses):
```json
[
  {
    "text": "Could ancient Roman armor actually stop a modern bullet?",
    "instruct": "Curious, punchy YouTube Shorts hook, brisk pace",
    "pause": 0.28
  },
  {
    "text": "Most people assume solid steel plate would bounce it right off.",
    "instruct": "Conversational, matter-of-fact narrator"
  },
  {
    "text": "But physics has a nasty surprise.",
    "instruct": "Drop pitch slightly, dramatic suspenseful reveal",
    "pause": 0.35
  }
]
```

---

## CLI Usage

```bash
# 1. Inspect available engines & check installation
python3 skills/voice-studio/generate.py --list-engines
python3 skills/voice-studio/generate.py --doctor

# 2. Default Narrator: Qwen3-TTS Ryan (0.6B on CPU, 1.7B on GPU)
"$PY" skills/voice-studio/generate.py script.json --engine qwen3 --mode custom \
  --voice Ryan --language English --out audio/vo.wav

# 3. Qwen3-TTS Expressive CustomVoice (with style instruction on 1.7B)
"$PY" skills/voice-studio/generate.py script.json --engine qwen3 --mode custom \
  --voice Ryan --language English --instruct "Excited, fast-paced storytelling" --out audio/vo.wav

# 4. Qwen3-TTS Voice Design (invent any voice from natural language)
"$PY" skills/voice-studio/generate.py script.json --engine qwen3 --mode design \
  --instruct "Energetic young science explainer narrator, clear diction, slight smile" \
  --consistent --out audio/vo.wav

# 5. Qwen3-TTS 3-Second Voice Clone
"$PY" skills/voice-studio/generate.py script.json --engine qwen3 --mode clone \
  --ref-audio narrator_ref.wav --ref-text "Exact transcript of the reference clip." \
  --out audio/vo.wav

# 6. Pocket TTS (CPU fallback, built-in voice or WAV clone)
"$PY" skills/voice-studio/generate.py script.json --engine pocket --voice marius --out audio/vo.wav
"$PY" skills/voice-studio/generate.py script.json --engine pocket --ref-audio my_voice.wav --out audio/vo.wav

# 7. Kokoro-82M CPU with Voice Blending (fast draft fallback)
"$PY" skills/voice-studio/generate.py script.json --engine kokoro \
  --voice "am_michael:0.65+af_heart:0.35" --speed 1.10 --out audio/vo.wav

# 8. Add word timestamps, SRT subtitles, and 30fps lip-sync mouth curve
"$PY" skills/voice-studio/generate.py script.json --engine qwen3 --mode custom \
  --voice Ryan --language English --align --srt --lipsync --fps 30 --out audio/vo.wav
```

---

## Integration with Animation Skills

- **`last-town-reel` & `survival-war-3d-stick`**: Generate episode voiceover with Qwen3-TTS `Ryan` (`--engine qwen3 --mode custom --voice Ryan --language English`), normalize to `-16 dBFS`, align words, and master to `-14 LUFS`.
- **`stick-figure`**: Pass `qwen3` (default `Ryan`) to `make.sh`:
  ```bash
  bash skills/stick-figure/engine/make.sh ./my-reel qwen3
  ```
- **`zach-d-films` / `zach-3d-films`**: Run `generate.py script.json --engine qwen3 --mode custom --voice Ryan --language English --align --lipsync --out audio/vo.wav`, then run `python3 captions.py audio/vo.words.json` to paste `CAPTIONS` & `DURATION` into `src/shots.js`. Drive `human.setMouth(...)` from `audio/lipsync.json`!
- **`cartoon-3d-short`**: Generate `voice.wav` at 48 kHz (`--engine qwen3 --mode custom --voice Ryan --language English`), align with `--align`, and pass straight into `templates/audio/mix.py`.
- **All 13 `build.py` skills (`vox`, `kurzgesagt`, `anthropic`, `graph`, `breakdown`, etc.)**: Generate `audio/vo.wav` with Qwen3-TTS `Ryan`, then combine with `sfx-foley`, `music-score`, and `audio-master` to mux mastered audio onto the rendered `.mp4`.

---

## Ethical Voice Cloning Rules

Only clone voices you recorded yourself, voices with explicit written permission, or openly licensed public-domain / CC-licensed voice samples (such as `kyutai/tts-voices`). Never impersonate real individuals without consent.