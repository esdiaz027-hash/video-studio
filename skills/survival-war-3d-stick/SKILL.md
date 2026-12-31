---
name: survival-war-3d-stick
description: Complete 30-Day Survival War Three Factions 3D stick-figure animation and persistent campaign simulation skill. Tracks Instagram, TikTok, and YouTube engagement separately with deterministic conversion rates, animates every weapon, armor, resource, structure, and ability unlock visibly on Three.js 3D stick-figure characters, runs 4 weekly mini-bosses (Days 7, 14, 21, 28) with carryover rewards and punishments, resolves Day 30 Final Faction War to one winner, narrates with Qwen3-TTS Ryan (Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice), and enforces strict model-tier delegation.
---
# /survival-war-3d-stick — 30-Day Survival War: Three Factions

Persistent 30-day multi-platform survival competition rendered in a consistent **pure 3D stick-figure** animation style (Crimson Vanguard, Cobalt Sentinels, Emerald Nomads) using Three.js, **Qwen3-TTS `Ryan`** voiceover (`Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice`, speaker `Ryan`, English), `music-score`, `sfx-foley`, and `audio-master`.

## Model-Tier Delegation (Always Follow)
- **Main / Best Model**: Simulation mechanics, 3D stick-figure/boss/world design (`web/engine/*.js`, `web/index.html`), episode narrative choreography, and visual keyframe QA (`preview_sheet.png`).
- **Flash Subagents**: CLI execution, Qwen3-TTS `Ryan` narration + music + SFX generation (`build_episode_audio.py`), Playwright headless Chrome turbo rendering (`render.py`), and `-14 LUFS` FFmpeg/audio mastering (`audio-master/master.py`).

## Project Layout (`/home/antigravity/survival-war/`)
- `sim/rules.py` — 3 Factions, 3 Platforms (`instagram`, `tiktok`, `youtube`), deterministic `CONVERSION_RATES`, Weapon/Armor/Structure/Ability progression tiers, and 4 Weekly Mini-Bosses (Days 7, 14, 21, 28).
- `sim/engine.py` — Stateful progression engine (`state/campaign_state.json`, never resets between days), boss defeat rewards & permanent Day 30 failure punishments, Day 30 Final Faction War resolver, and episode manifest exporter.
- `sim/cli.py` — Commands: `init`, `advance --input daily.json`, `status`, `export-manifest --day N --out episodes/day_NN/manifest.json`, `run-demo-campaign`.
- `sim/test_campaign.py` — 7-test automated verification suite.
- `web/engine/stick3d.js`, `weapons.js`, `world.js`, `bosses.js`, `web/index.html` — Unified pure 3D stick-figure renderer supporting `progression`, `boss_fight`, and `final_war` modes from any day's `manifest.json`.
- **Voiceover (`Qwen3-TTS Ryan`)** — Synthesize episode narration via `voice-studio/generate.py --engine qwen3 --mode custom --voice Ryan --language English` (`Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice` on CPU with CPU PyTorch + `dtype=torch.float32`, `torch.set_num_threads(4)`, or `1.7B-CustomVoice` on GPU). Trim leading/trailing silence (and any rare opening breath artifact) and RMS-normalize lines to `-16 dBFS` before `-14 LUFS` mastering.
- `build_episode_audio.py` & `render.py` — End-to-end Qwen3-TTS Ryan audio synthesis, 6-keyframe contact sheet QA, and 15→30 fps CPU turbo 1080×1920 H.264 render.

## Running the Next Real Day
1. Save real daily engagement per faction across `instagram`, `tiktok`, and `youtube` into `daily_day_XX.json`.
2. Advance state without resetting:
   `python3 sim/cli.py advance --input daily_day_XX.json`
   `python3 sim/cli.py export-manifest --day <N> --out episodes/day_<NN>/manifest.json`
3. Delegate to a **Flash** subagent:
   - `python3 build_episode_audio.py episodes/day_<NN>` (using Qwen3-TTS `Ryan`)
   - `python3 render.py --episode day_<NN> --snaps-pct 0.08,0.38,0.58,0.70,0.82,0.94 --sheet episodes/day_<NN>/preview_sheet.png`
4. Visually QA `preview_sheet.png` on the main model, then have the **Flash** subagent render and master the final `-14 LUFS` MP4.