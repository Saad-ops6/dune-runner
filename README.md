# DUNE RUNNER — Red Sea Rescue Run

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/Saad-ops6/dune-runner/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/Saad-ops6/dune-runner/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

An original, single-file browser flight game. Golden hour over a desert coast:
thread **9 rings** along the shoreline, around the lighthouse and over the
ridge, then land northbound on the runway. The landing is graded (S/A/B/C).

## Play

Open `game/index.html` in a desktop browser (Chrome recommended). No network,
no assets, no build step — everything (WebGL world, HUD, synthesised engine
sound) is generated in code.

| Control | Action |
|---|---|
| Mouse | Steer (pitch & bank) |
| W / S or ↑ / ↓ | Pitch |
| A / D or ← / → | Bank |
| Shift / Ctrl, mouse wheel, Space | Throttle up / down / cut |
| C | Cockpit ⇄ chase camera |
| P | Pause |
| R | Restart |
| M | Sound on/off |

## Features

- Chase and cockpit cameras; lit instrument panel with live gauges
  (airspeed, altitude, heading, RPM, stall/gear/ring warning lights)
- HUD: compass tape, speed/altitude tapes, vertical speed, throttle,
  artificial horizon, circular minimap, target marker with distance
- Flight model with bank-to-turn, throttle/speed/pitch coupling and stalls
- Low-poly procedural world: dunes, eastern ridge, sea with sun glitter,
  coastal village, lighthouse, palms, boats, birds, clouds, airfield with
  runway markings, edge lights, PAPI, hangars and tower
- Ring course with scoring, timer, graded landing, crash outcomes,
  free-flight mode, best score saved locally
- Synthesised engine/wind audio (WebAudio, no audio files)

## Layout

- `game/index.html` — the whole game (static, offline)
- `screenshots/` — real screenshots from the game (first file is the cover)
- `main.ts` — copies `game/` and `screenshots/` to `/output` and writes
  `/output/dossier.json` (via `vendor/makefun-game.ts` when present)
- `vendor/` — make.fun kit file goes here (see `vendor/README.md`)
- `LICENSE` — MIT

Demo/screenshot scenes: append `?scene=chase|cockpit|ridge|landing`
(autopilot), or `?demo` for an autopilot flight.
