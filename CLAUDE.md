# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of self-contained browser games served via MAMP (local Apache). No build system, package manager, or external dependencies. Each game is a single HTML file with all HTML, CSS, and JavaScript inline.

**Files:**
- `tictactoe.html` — Tic Tac Toe with AI (minimax) and 2-player modes
- `shooter.html` — Top-down wave-based arena shooter

**Served at:** `http://localhost/vison-project/<file>.html` (MAMP must be running)
**Or open directly:** `open /Applications/MAMP/htdocs/vison-project/<file>.html`

## Color Palette (shared across all games)

```
#1a1a2e  background / floor
#16213e  panels
#0f3460  highlights / borders / hover
#e94560  player, health, accents (red)
#a8dadc  score / wave text (teal)
#ecf0f1  white text
```

New games should use this palette for visual consistency.

## Architecture

### tictactoe.html
- **State**: `board[]`, `current`, `scores`, `mode` (`'ai'`/`'2p'`), `difficulty` (`'easy'`/`'hard'`)
- **AI**: Easy = random empty cell; Hard = minimax via `bestMove()` / `minimax()`
- **Win detection**: `checkWin(b)` against 8 lines in `WINS`
- **UI**: Direct DOM manipulation, no framework

### shooter.html
- **Rendering**: HTML5 Canvas 800×600, all sprites drawn with `fillRect`/`arc` — no image files
- **State machine**: `STATE.current` cycles `'MENU' → 'PLAYING' → 'GAME_OVER' → 'MENU'`
- **Game loop**: `requestAnimationFrame` → `update()` → `render()` (dispatches by state)
- **Entities**: `player` (object), `enemies[]`, `bullets[]`, `particles[]` — mark `.dead = true` in loops, filter after
- **Wave scaling**: `getWaveConfig(wave)` returns enemy count, speeds, health, spawn interval — all increase per wave
- **Input**: `keys{}` map (keydown/keyup), `mouse.x/y` via `getBoundingClientRect()`, `mouse.clicked` consumed at end of each update tick
- **Pixel size constant**: `PS = 4` — all sprite drawing uses multiples of `PS` for the pixel-art look

## Development

No compilation. Edit the HTML file and reload the browser.

To run via MAMP: start MAMP, then visit `http://localhost/vison-project/<file>.html`.
To run without MAMP: `open /Applications/MAMP/htdocs/vison-project/<file>.html`

## Git Workflow

After completing any meaningful unit of work (new feature, bug fix, new file), commit and push immediately so progress is never lost.

```bash
git add <specific files>
git commit -m "short, descriptive message"
git push
```

Commit messages should describe what changed and why in plain English (e.g. `add wave-clear banner to shooter`, `fix diagonal movement normalization`). Stage specific files — avoid `git add .` to prevent accidentally committing unrelated files.

## Conventions

- One game = one `.html` file; keep all CSS and JS inline
- Canvas games use `requestAnimationFrame` with a global `frameCount` counter
- `shadowBlur` must be reset to `0` immediately after any glow effect
- Array mutation pattern: set `.dead = true` inside loops, then `array = array.filter(x => !x.dead)` after
