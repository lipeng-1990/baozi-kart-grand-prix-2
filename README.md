# Baozi Kart Grand Prix

An original top-down kart racer that plays offline in a desktop browser.
Six racers (you plus five AI rivals — Mochi, Pepper, Noodle, Pickle, Sprout),
3 laps around a hand-drawn park circuit with a pond, grandstand and boost pads.

## Play
Open `game/index.html` in Chrome, or run `node serve.ts` and visit http://localhost:8080.

- Drive: WASD / arrow keys · hold mouse to steer toward the pointer
- Space: use item · Shift: drift · P: pause · M: mute · R: restart
- Items from ? boxes: Chili Boost, Soap Slick, Bubble Guard
- Orange chevrons are boost pads; grass slows you down

All art is drawn in code on a canvas; all sound is synthesized with WebAudio.
No assets, no network requests, no libraries.

## Entry layout (make.fun kart racer bounty)
- `main.ts` — hands the game in: copies `game/` + `screenshots/` to `/output`
  and writes `dossier.json` via `vendor/makefun-game.ts` (kit copy, unchanged)
- `game/index.html` — the whole game, one static file
- `screenshots/` — real renders of the game (`?shot=start|grid|play|finish`)
- `LICENSE` — MIT
