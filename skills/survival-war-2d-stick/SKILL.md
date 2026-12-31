---
name: survival-war-2d-stick
description: Complete 30-Day Survival War (YouTube vs Instagram vs TikTok) fluid 2D stick-figure animation and persistent campaign simulation skill. Uses crisp 1080x1920 Canvas2D Dojo-Duel / Alan-Becker style stick-figure animation (2-bone IK limbs, motion afterimages, flowing capes, weapon slash arcs, procedural lightning, anime speedlines, forge pillars, explosions, illustrated 2D bases and weekly bosses), studio NumPy hybrid action score + layered Hollywood SFX (audio_pro.py), default Ryan voice (en_US-ryan-high), persistent 30-day state, and strict model-tier delegation.
---
# /survival-war-2d-stick — 30-Day Survival War (2D Stick-Figure Edition)

Persistent 30-day multi-platform survival competition (**YouTube Red**, **Instagram Magenta**, **TikTok Cyan**) rendered in a sharp, fluid **2D stick-figure** animation style with high-impact 2D VFX and studio hybrid action audio.

## Model-Tier Delegation (Always Follow to Minimize Usage)
- **Main / Best Model**: Simulation mechanics, 2D stick-figure/VFX/world design (`web/engine2d/*.js`, `web/index.html`), episode narrative choreography, and visual keyframe QA (`preview_sheet.png`).
- **Flash Subagents (`flash` / `flash_lite`)**: All mechanical execution — CLI state updates (`sim/cli.py`), Ryan TTS + music + SFX generation (`build_episode_audio.py`, `audio_pro.py`), keyframe sheet capture and 4-worker video rendering (`render.py`), and `-14 LUFS` FFmpeg/audio mastering (`audio-master/master.py`).

## Project Layout (`/home/antigravity/survival-war/`)
- `sim/rules.py`, `sim/engine.py`, `sim/cli.py`, `sim/test_campaign.py` — Persistent 30-day campaign engine (`state/live_campaign_state.json`), separate `youtube`/`instagram`/`tiktok` tracking, explicit conversion rates, live weapon/armor/structure/ability unlocks, 4 weekly mini-bosses (Days 7/14/21/28) with carryover rewards & failure punishments, and Day 30 Final War resolution.
- `web/engine2d/stick2d.js` — Fluid 2D stick-figure rig with articulated 2-bone limbs, motion afterimage trails, flowing capes, expressive glowing eyes, 6 illustrated weapons + crescent slash arcs, and 5 visible armor tiers.
- `web/engine2d/vfx2d.js` — Anime speedlines, slash arcs, jagged procedural lightning, shockwave rings, forge light pillars, layered explosions, ground cracks, and energy bolts.
- `web/engine2d/world2d.js` — Parallax twilight war-basin backdrop, 5-tier upgradeable illustrated team fortresses, resource drops, and 4 illustrated 2D mini-bosses.
- `web/index.html` — Unified 1080×1920 Canvas2D renderer supporting `launch`, `progression`, `boss_fight`, and `final_war` episodes.
- `audio_pro.py` — Studio NumPy hybrid trailer/action score (128 BPM A minor sidechained bass/drums/arps/pads) + layered Hollywood SFX (cinematic booms, stereo whooshes, metallic blade shings, anvil forge power-ups, seismic boss slams, tactile UI drops).
- `build_episode_audio.py` & `render.py` — Default local Ryan TTS (`models/en_US-ryan-high.onnx`) + 4-worker 2D render & `-14 LUFS` broadcast master (`audio-master/master.py`).

## Producing the Next Episode (Day 2..30)
1. Save real daily engagement across `youtube`, `instagram`, and `tiktok` into `daily_day_XX.json`.
2. Delegate to a **Flash** subagent to advance persistent state (never resets), build audio, and capture the QA sheet:
   - `python3 sim/cli.py advance --state state/live_campaign_state.json --input daily_day_XX.json`
   - `python3 sim/cli.py export-manifest --state state/live_campaign_state.json --day <N> --out episodes/day_<NN>/manifest.json`
   - `python3 build_episode_audio.py episodes/day_<NN>`
   - `python3 audio_pro.py episodes/day_<NN>`
   - `python3 render.py --episode day_<NN> --snaps-pct 0.08,0.38,0.58,0.70,0.82,0.94 --sheet episodes/day_<NN>/preview_sheet.png`
3. Visually QA `preview_sheet.png` on the **main model** (only edit `web/engine2d/*.js` or `web/index.html` if fixes are needed).
4. Delegate final render and mastering to the **Flash** subagent:
   - `python3 render.py --episode day_<NN> --width 720 --height 1280 --render-fps 15 --out-fps 30 --workers 4 --grade cinematic`
   - `audio-master/master.py mix --lufs -14 --music-db -10 --sfx-db -5`