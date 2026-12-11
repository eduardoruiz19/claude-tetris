# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

No build step or dependencies. Open directly in a browser:

```bash
start index.html          # Windows
python3 -m http.server 8000  # local server (then open http://localhost:8000)
```

## Architecture

Three files, no framework:

- **`index.html`** — DOM structure: `<canvas id="board">` (300×600px) for the game, `<canvas id="next-canvas">` (120×120px) for the preview, a sidebar panel with score/lines/level, and a single overlay div reused for both PAUSE and GAME OVER states.
- **`style.css`** — Dark retro theme using flexbox. The `.wrapper` stacks the title and `.game-container` vertically; the `.game-container` places the board canvas next to the `.panel` sidebar.
- **`game.js`** — All game logic (~300 lines, no classes). Key concepts:

### Board model
`board` is a `ROWS×COLS` (20×10) matrix where `0` = empty and `1–7` = piece color index. Pieces are defined as square matrices of the same color indices in `PIECES[]`.

### Game loop
`requestAnimationFrame`-based. `loop(ts)` accumulates elapsed time in `dropAccum`; when it exceeds `dropInterval` the active piece drops one row or locks. Speed: `max(100, 1000 − (level−1) × 90)` ms per row.

### Piece lifecycle
`spawn()` → moves `next` into `current`, generates new `next` → if collision on spawn, calls `endGame()`. `lockPiece()` = `merge()` + `clearLines()` + `spawn()`.

### Collision & rotation
`collide(shape, ox, oy)` checks bounds and board overlap. `tryRotate()` applies `rotateCW()` then tries horizontal kicks `[0, −1, 1, −2, 2]` before discarding.

### Scoring
Classic table `[0, 100, 300, 500, 800]` × level for line clears. Soft drop: +1 per row. Hard drop: +2 per row fallen.

## Key constants to tune

| Constant | File | Effect |
|---|---|---|
| `COLS`, `ROWS`, `BLOCK` | `game.js` | Board dimensions — also update canvas `width`/`height` in `index.html` |
| `COLORS[]` | `game.js` | Per-piece color palette (index 1–7) |
| `LINE_SCORES` | `game.js` | Points awarded for 1–4 line clears |
