---
name: survival-war-cartoon-3d
description: '30-Day Survival War (YouTube vs Instagram vs TikTok) in the cartoon-3d-short visual style: flat 2D hand-drawn white bean-head stick-legged cartoon soldiers with black ink outlines, helmets, beards, and colored coats marching down a bright sunlit painted 3D dirt highway with tank treads, blue sky, puffy white clouds, green grass/wildflowers, golden wheat, telephone poles, inked 3D tanks with hatch commanders, rising forts, weekly inked 3D mini-bosses, sleek top VS pill bar, lowercase outlined Poppins captions, default Ryan voice (en_US-ryan-high), studio action score + SFX, and strict model-tier delegation.'
---
# /survival-war-cartoon-3d — 30-Day Survival War (2D Cartoon Characters in Painted 3D World)

Persistent 30-day multi-platform survival competition (**YouTube Red**, **Instagram Magenta**, **TikTok Cyan**) matching the `cartoon-3d-short` aesthetic: flat 2D hand-drawn white bean-head stick-legged characters standing as sunlit billboard cards inside a bright painted 3D countryside highway world with inked 3D tanks, forts, and weekly mini-bosses.

## Model-Tier Delegation (Always Follow to Minimize Usage)
- **Main / Best Model**: Simulation mechanics, cartoon character/world/boss design (`web/cartoon3d/*.js`, `web/index.html`), episode narrative choreography, and visual keyframe QA (`preview_sheet.png`).
- **Flash Subagents (`flash` / `flash_lite`)**: All mechanical execution — CLI state updates (`sim/cli.py`), Ryan TTS + music + SFX generation (`build_episode_audio.py`, `audio_pro.py`), keyframe sheet capture and video rendering (`render.py`), and `-14 LUFS` FFmpeg/audio mastering (`audio-master/master.py`).

## Project Layout (`/home/antigravity/survival-war/`)
- `sim/rules.py`, `sim/engine.py`, `sim/cli.py`, `sim/test_campaign.py` — Persistent 30-day state (`state/live_campaign_state.json`), separate `youtube`/`instagram`/`tiktok` tracking, deterministic conversion rates, weapon/armor/structure/ability unlocks, 4 weekly mini-bosses (Days 7, 14, 21, 28) with carryover rewards & failure punishments, and Day 30 Final War resolution.
- `web/cartoon3d/chars.js` — Flat 2D hand-drawn bean-head cartoon character card bank (4 walk frames × 4 variants per team, starter & armored/weapon-upgraded cards, plus tank-hatch commander busts).
- `web/cartoon3d/world.js` — Bright daylight blue sky dome + puffy white clouds, tank-tread dirt road, green meadow with wildflowers, golden wheat field, marching telephone poles & power lines, inked 3D tanks, waving team flags, rising roadside forts, and the inked 3D Iron Juggernaut.
- `web/index.html` — Unified 1080×1920 9:16 renderer with sleek top VS pill bar, compact conversion-rates card, compact mini-boss HP bar, smooth gliding highway cameras, and lowercase bold outlined `PoppinsBold` captions.
- `audio_pro.py` & `build_episode_audio.py` — Default local Ryan voice (`models/en_US-ryan-high.onnx`) + studio 128 BPM hybrid action score & layered Hollywood SFX, mastered to `-14 LUFS` via `audio-master/master.py`.

## Advancing to Day 2..30
1. Save real daily YouTube, Instagram, and TikTok engagement counts to `daily_day_XX.json`.
2. Delegate to a **Flash** subagent to advance persistent state (never resets), build audio, and capture the QA sheet:
   - `python3 sim/cli.py advance --state state/live_campaign_state.json --input daily_day_XX.json`
   - `python3 sim/cli.py export-manifest --state state/live_campaign_state.json --day <N> --out episodes/day_<NN>/manifest.json`
   - `python3 build_episode_audio.py episodes/day_<NN>`
   - `python3 audio_pro.py episodes/day_<NN>`
   - `python3 render.py --episode day_<NN> --snaps-pct 0.04,0.36,0.52,0.60,0.70,0.90 --sheet episodes/day_<NN>/preview_sheet.png`
3. Visually QA `preview_sheet.png` on the **main model** (only edit `web/cartoon3d/*.js` or `web/index.html` if fixes are needed).
4. Delegate final render and `-14 LUFS` mastering (`audio-master/master.py`) to the **Flash** subagent.