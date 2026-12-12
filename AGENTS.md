# AGENTS.md

Single-file HTML5 canvas Asteroids clone. No dependencies, no bundler, no build step, no tests, no CI.

## Run

- Open `index.html` directly in a browser (double click), or serve locally:
  ```bash
  npx serve .
  ```
  Then open the URL the server prints (README says http://localhost:3000, but the actual port depends on the server).

## Entrypoint / structure

- `index.html` — loads `<script src="game.js">` onto `<canvas id="canvas">` (800×600)
- `game.js` — all game logic (~420 lines), ES6 classes: `Bullet`, `Asteroid`, `Ship`, `Particle`; game loop drives `update(dt)` / `draw()` via `requestAnimationFrame`
- `favicon.svg` — page icon

Nothing else to wire. Editing `game.js` is sufficient; refresh the page to see changes (no hot reload, no build).

## Gameplay facts (from code)

- Toroidal wrap: everything wraps around screen edges (`W=800`, `H=600`)
- Controls: `←`/`→` rotate, `↑` thrust, `Espacio` shoot (0.2s cooldown)
- Asteroids split into two smaller ones when shot; small ones don't split
- Ship: 3 lives, 3s invincibility blink on respawn, drag applied each frame
- Score: Grande 20 / Mediano 50 / Pequeño 100 (README table)
- `dt` is clamped to `0.05` s in the loop to avoid spiral-of-death on tab switch

## Conventions

- Spanish comments and UI strings in code/README
- `const`/`let`, classes, no modules — keep new code in the same single-file style unless adding files is justified
