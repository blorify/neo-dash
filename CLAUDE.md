# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

NeoDash is a single-file, zero-dependency browser game in [index.html](index.html). It's a Geometry Dash-style auto-runner with two game modes: a **cube** section (jump over obstacles) and a **ship** section (fly through a tunnel). No build step, no package manager — open the file directly in a browser or via the preview serve.

## Running

```bash
open index.html        # macOS — open directly
# or use the preview server (already configured in .claude/launch.json):
# python3 -m http.server 3456  →  http://localhost:3456/index.html
```

## Architecture

Everything lives in one IIFE inside `<script>`. Key sections in order:

- **World constants** — `G_UNIT`, `GROUND_H`, `CUBE`, `SPEED`, `GRAVITY`, `JUMP_V` drive cube physics and layout.
- **Ship mode constants** — `SHIP_START`, `SHIP_END`, `TUNNEL_TOP`, `SHIP_GRAV`, `SHIP_THRUST`, `SHIP_MAX_VY` control the ship section.
- **Level data** — `spikes[]`, `blocks[]`, `ceilSpikes[]` arrays populated by builder helpers. `END_X` marks the finish line. `pits[]` exists but is unused (pits were replaced with obstacles).
- **Player state** — a single `player` object (`x`, `y`, `vy`, `onGround`, `rot`, `alive`) reset by `reset()` each attempt. Top-level `mode` variable (`'cube'` | `'ship'`) switches automatically based on player position.
- **Audio** — Web Audio API synth only (no audio files). `blip()` creates one-shot oscillator nodes; `startMusic()` drives a looping bassline via `setInterval`.
- **Input** — Space / mousedown / touchstart all call `doJumpPress()`; `inputHeld` enables auto-jump on landing (cube) or continuous thrust (ship).
- **Collision** — AABB via `aabb()`. Landing surface computed each frame by scanning `blocks[]`. In ship mode: ceiling/floor boundary kills, plus `ceilSpikes[]` and floor `spikes[]` within the ship zone.
- **Update loop** — `update()` branches on `mode`: cube physics (gravity, landing, spike/block death) vs. ship physics (thrust, `SHIP_GRAV`, tunnel boundary death). Mode switches automatically when `player.x` enters/exits `[SHIP_START, SHIP_END)`.
- **Render loop** — `draw()` renders background, parallax grid, ground, obstacles, tunnel ceiling (in ship zone), end portal, and the player — `drawCube()` or `drawShip()` depending on `mode`. Camera is `cameraX = player.x - 140`.
- **Game states** — `state` is `'start'` | `'playing'` | `'win'`. Overlays shown/hidden via CSS class `hidden`.

## Adding obstacles

```js
spike(x)                  // floor spike (cube & ship sections)
spikeRun(x, n, gap)       // n floor spikes, default gap 40px
block(x, rows)            // platform rows grid-units tall (cube only)
ceilSpike(x)              // ceiling spike in ship tunnel (apex points down)
ceilSpikeRun(x, n, gap)   // n ceiling spikes, default gap 40px
```

The ship section runs from `SHIP_START` (5800) to `SHIP_END` (7600). `END_X` is currently 7600. Floor spikes inside `[SHIP_START, SHIP_END)` are treated as ship hazards; spikes outside that range are cube hazards.

## Physics tuning

- **Cube**: `SPEED`, `GRAVITY`, `JUMP_V`. Forgiveness hitbox inset 4px on each side (hardcoded in `update()`).
- **Ship**: `SHIP_GRAV` (fall rate), `SHIP_THRUST` (upward acceleration per frame while held), `SHIP_MAX_VY` (speed cap). Tunnel bounds: `TUNNEL_TOP` (ceiling y) to `GROUND_Y` (floor y).
