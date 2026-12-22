# Baozi Kart Grand Prix

An original top-down HTML5 kart racer in a single file (`game/index.html`):
Canvas 2D rendering and WebAudio-synthesized sound, zero assets, zero network
requests, zero third-party libraries.

You race as **Baozi** against five AI rivals — Mochi, Pepper, Noodle, Pickle
and Sprout — over 3 laps of a park circuit with red-and-white kerbs, a pond,
trees, orange boost pads and a chequered finish line you can cross first.

## How to play

Open `game/index.html` in a desktop browser, or run `node serve.ts` and visit
http://localhost:8080.

- **WASD / arrow keys** — drive
- **Hold mouse** — steer toward the pointer
- **Space** — use item
- **Shift** — drift (sharper steering)
- **R** — restart, **M** — mute

Drive through the floating **?** boxes to pick up an item:

- 🌶 **Chili Boost** — a burst of speed with flames
- 🧼 **Soap Slick** — drops a slippery patch that spins rivals out
- 🫧 **Bubble Guard** — a shield that absorbs one slick

The HUD shows lap counter, position, race time, current item, speed,
standings and a minimap. Title screen → starting-grid countdown lights →
race → results screen with finishing times.

## Layout

- `game/index.html` — the whole game
- `main.ts` — Node entry that copies `game/` + `screenshots/` to the output
  directory and writes `dossier.json` (make.fun kit flow)
- `vendor/makefun-game.ts` — make.fun kit file, copied unchanged
- `screenshots/` — real renders of the game (title, grid, race, finish)
- `shots.json` — screenshot staging queries (`?shot=start|grid|play|finish`)
- `serve.ts` — tiny static server for local play

## License

MIT — see `LICENSE`.

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/lipeng-1990/baozi-kart-grand-prix-2/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/lipeng-1990/baozi-kart-grand-prix-2/reward.svg)

Entry for [Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600) on make.fun.
