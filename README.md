# game-claude

A collection of self-contained browser games built with vanilla HTML, CSS, and JavaScript.

## Games

### Tic Tac Toe (`tictactoe.html`)
- Play against an AI or a second player
- Two difficulty modes: Easy (random moves) and Hard (minimax algorithm)

### Arena Shooter (`shooter.html`)
- Top-down wave-based shooter on an HTML5 Canvas
- Pixel-art style graphics, no image files
- Enemies scale in speed, health, and count each wave

## Running Locally

**With MAMP:**
1. Start MAMP
2. Visit `http://localhost/games/<file>.html`

**Without MAMP:**
```bash
open /Applications/MAMP/htdocs/games/tictactoe.html
open /Applications/MAMP/htdocs/games/shooter.html
```

## Tech

- No build system, no dependencies, no frameworks
- Each game is a single `.html` file with all HTML, CSS, and JS inline
- Canvas rendering via `requestAnimationFrame`
