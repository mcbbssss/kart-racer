# Banana Cup Kart Racer

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/mcbbssss/kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/mcbbssss/kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A complete kart racing game in a single HTML file. No build step, no network,
no external assets: open `game/index.html` in a desktop browser and race.

## The race

- 8 racers (you start 6th), 3 laps on a hand-built spline circuit
- Drift through corners and release for a boost; grass slows you down
- Item boxes grant mushrooms (boost), bananas (slip hazard), homing
  missiles, and shields. Trailing racers draw stronger items.
- AI drivers follow racing lines, brake for corners, dodge bananas,
  drift, and use items with human-ish timing
- Live rank, lap counter, race timer, best lap, speedometer, minimap,
  countdown, results board, synthesized sound effects

## Controls

- Drive: Arrow keys or WASD
- Drift: hold Shift while steering, release for boost
- Use item: Space
- Pause: P, mute: M
- Touch buttons appear on mobile

## Layout

- `game/index.html` - the whole game
- `main.ts` - copies `game/` and `screenshots/` to the output directory
  and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` - official kit library, unchanged
- `screenshots/` - real renders of the game

Run the entry point with Node 22.18+:

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

MIT licensed. Built for the make.fun contest "Make the best kart racer game".
