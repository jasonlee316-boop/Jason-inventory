---
name: space-shooter-game
description: Build or customize a small original arcade space shooter (fixed shooter with enemy formations and dives) as a single HTML5 canvas file that runs in any browser, on PC and mobile.
---

# Space shooter game (single HTML file)

Use this skill when the user asks for a simple arcade-style space shooting game, or wants to change the one in `assets/space-shooter.html`.

## What the template does
- One self-contained HTML file: canvas, inline CSS and JavaScript, no libraries.
- Player ship at the bottom; waves of winged enemies fly into formation, sway, dive and shoot.
- Score (50 per enemy, 150 for a diving one), 3 lives with short invulnerability after a hit, waves get harder.
- Controls: arrow keys + space on PC; drag left/right with auto-fire on touch screens; click or Enter to start.

## How to customize
1. Copy `assets/space-shooter.html`.
2. Change the constants at the top of the script (commented in Korean):
   - `PLAYER_SPEED`, `BULLET_SPEED`, `FIRE_DELAY` (ms)
   - `ENEMY_ROWS`, `ENEMY_COLS`
   - `DIVE_CHANCE`, `ENEMY_FIRE` (per-frame probabilities)
3. Colors and sprite shapes are in `drawPlayer()` and `drawEnemy()`.
4. Scoring and collision logic are in `update()`.

## Rules
- Keep it an original game: do not copy the name, art, sounds or levels of an existing commercial game.
- Keep everything in one file so it can be opened by double-click or published as a web page.
- After editing, check the script parses (e.g. `node -e "new Function(src)"`) before handing it over.
