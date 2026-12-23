# SUNSET HARBOR GP

An original pseudo-3D kart racer set in a container harbor at sunset, built for the
make.fun bounty "Make the best kart racer game"
(https://make.fun/bounty/best-kart-racer-game-20261222-1600).

Race 7 AI rivals over 3 laps: drift through harbor bends to charge a boost, grab
glowing item boxes for boost / shield / slip traps, and cross the finish first.

## Play

Open `game/index.html` in a desktop browser. It is one self-contained file,
plays offline, and makes no network requests.

## Controls

- W / Up: accelerate · S / Down: brake · A,D / Left,Right: steer
- Shift: drift (release for boost) · Space: use item
- Enter: start / race again · R: restart · M: mute

## Entry program

`node main.ts` copies `game/` and `screenshots/` to `/output` (or
`$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored make.fun
library in `vendor/makefun-game.ts`.

License: MIT (see LICENSE).
