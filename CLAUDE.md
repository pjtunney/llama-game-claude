# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Llama Run is a single-file side-scrolling endless runner browser game. The entire game lives in `index.html` (~1800 lines) with no build tools, dependencies, or external assets.

## Running

Open `index.html` directly in a browser. No server, build step, or install required.

## Architecture

Everything is in one `<script>` block organized into numbered sections:

1. **Constants & Config** (line ~27) — Canvas dimensions (480x270), physics values, balance numbers
2. **Utilities** (line ~50) — rnd, lerp, clamp, AABB collision, color interpolation
3. **Pixel Art Data** (line ~60) — Sprite frames defined as arrays of `[x, y, w, h, color]` rectangles
4. **Bitmap Font** (line ~180) — 5x7 pixel character definitions, `drawText`/`drawTextCentered` helpers
5. **Audio System** (line ~280) — Procedural Web Audio API sound effects (no audio files)
6. **Particle System** (line ~380) — Pre-allocated pool of 200 particles, recycled to avoid GC
7. **Background Renderer** (line ~450) — 3-layer parallax, sky gradients, day/night cycle (5 palettes cycling every 700 pts)
8. **Sprite Renderer** (line ~530) — `drawSprite()` with flipX support for mirroring
9. **Game State** (line ~540) — State machine (title/playing/gameover), llama object, entity arrays
10. **Entity Factories** (line ~600) — Spawn functions for each enemy type, projectiles, power-ups
11. **Game Logic** (line ~660) — `updateGame()`, physics, collision detection, combo system, spawn scheduling
12. **Rendering** (line ~880) — Main `render()`, HUD drawing
13. **Screen Renderers** (line ~990) — Title and game over screens
14. **Input Handler** (line ~1030) — Keyboard + touch + mouse abstraction
15. **Main Game Loop** (line ~1100) — requestAnimationFrame with delta time
16. **Initialization** (line ~1120) — Entry point

## Key Design Decisions

- **Canvas resolution**: 480x270 internal, CSS-scaled with `image-rendering: pixelated` for crisp pixel art
- **Sprite format**: Rectangles, not pixel arrays — each sprite is `[[x,y,w,h,colorKey], ...]` where colorKey maps to `COLORS` object
- **Object pooling**: Particles use a fixed-size pool; enemies/projectiles use splice-based arrays
- **Collision**: AABB with 80% hitbox shrink on the llama for forgiving gameplay
- **Colors**: Centralized in `COLORS` object, referenced by string key in sprite data

## Controls

- **Jump**: Space / Up / W (variable height, double jump)
- **Spit**: X / J (projectile, 5 ammo with regen)
- **Touch**: Left half = jump, Right half = spit
- **Restart**: Space during game over (queued for instant restart)

## Tuning

All balance values are constants at the top of the script: gravity, jump velocities, speed ramp, ammo counts, combo timing, spawn intervals. Enemy unlock is time/score-gated in `spawnEnemies()`.
