# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

NeoDash is a single-file, zero-dependency browser game in [index.html](index.html). It's a Geometry Dash-style auto-runner: a cube scrolls right at fixed speed, the player jumps over spikes, blocks, and pits. No build step, no package manager, no server — open the file directly in a browser.

## Running

```bash
open index.html        # macOS
# or just double-click the file in Finder
```

## Architecture

Everything lives in one IIFE inside `<script>`. Key sections in order:

- **World constants** — `G_UNIT`, `GROUND_H`, `CUBE`, `SPEED`, `GRAVITY`, `JUMP_V` drive all physics and layout.
- **Level data** — `spikes[]`, `blocks[]`, `pits[]` arrays populated by the builder helpers (`spike()`, `block()`, `pit()`). `END_X` marks the finish line. The beat-map section lists all obstacle placements in world-X coordinates.
- **Player state** — a single `player` object (`x`, `y`, `vy`, `onGround`, `rot`, `alive`) reset by `reset()` each attempt.
- **Audio** — Web Audio API synth only (no audio files). `blip()` creates one-shot oscillator nodes; `startMusic()` drives a looping bassline via `setInterval`.
- **Input** — Space / mousedown / touchstart all call `doJumpPress()`; `inputHeld` enables auto-jump on landing.
- **Collision** — AABB via `aabb()`. Pit detection via `overPit()`. Landing surface is computed each frame by scanning `blocks[]` and checking whether the player is over a pit (no floor).
- **Update loop** — `update()` runs physics, collision, death/win checks, progress bar update.
- **Render loop** — `draw()` renders background, parallax grid, ground (with pit gaps), obstacles, end portal, player cube, particles. Camera is `cameraX = player.x - 140`.
- **Game states** — `state` is `'start'` | `'playing'` | `'win'`. Overlays (`startScreen`, `winScreen`) are shown/hidden via CSS class `hidden`.

## Adding obstacles

Add calls in the beat-map section (world-X coordinates):

```js
spike(x)              // single spike on ground
spikeRun(x, n, gap)  // n spikes spaced `gap` px apart (default 40)
block(x, rows)        // platform `rows` grid-units tall sitting on ground
pit(start, end)       // gap in the floor between these X coords
```

Adjust `END_X` if you extend the level past the current 5700px.

## Physics tuning

All physics constants are at the top of the IIFE: `SPEED`, `GRAVITY`, `JUMP_V`. The forgiveness hitbox (player collision is inset by 4px on each side) is hardcoded in `update()`.
