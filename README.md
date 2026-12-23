# SUNSET HARBOR GP

A pseudo-3D kart racer set in a container harbor at sunset. You drive one kart against seven AI rivals over three laps of a winding street circuit, grabbing pickup boxes and fighting for the finish line.

The whole game is one self-contained file, `game/index.html`: plain canvas 2D and JavaScript, no dependencies, no build step and no network requests.

## The race

Eight karts line up on the grid: you, plus MAKO, SAFFRON, VIOLET, COBALT, LIME, CORAL and PEARL. A three-second countdown starts the race. The road bends left and right, and centrifugal force pushes you toward the outside of each turn, so lift off or steer into the bend to hold your line. A lap counts when you cross the start line; three laps finish the race. The results screen shows every driver's total time and best lap.

Things that slow you down:

- Running wide off the road drops your top speed to a third until you are back on the tarmac.
- Rear-ending a rival costs you speed and gives them a small nudge.
- Driving through a slip trap sends you slipping for a moment and halves your pace.

The HUD keeps your lap, position, race time, best lap, a progress bar with every kart on it, your speed and a drift charge meter on screen.

## Controls

| Key | Action |
| --- | --- |
| WASD or arrow keys | Throttle, brake and steer |
| Shift (hold while steering) | Drift, then release to fire a drift boost |
| Space | Use the held item, or start the race from the title and results screens |
| Enter | Start or restart the race |
| R | Restart the race |
| M | Mute or unmute audio |

Clicking or tapping the screen also starts the race and wakes up browser audio. Driving needs a keyboard; there are no on-screen touch controls. The title screen shows a one-line key summary above the full controls card.

### Drift boost

Hold Shift while steering at speed to start a drift. The drift gauge fills in about a second if you keep holding it. Let go of Shift and the charge becomes a short speed boost: about half a second at the minimum charge, up to one and a half seconds at full. Letting go below 30 percent charge gives nothing.

## Items

Glowing `?` boxes sit on the road in groups of three across the lanes. Driving through one hands you a random item, and the box comes back after seven seconds. You can hold only one item at a time, and a new box waits while your hands are full.

| Item | Chance | What it does |
| --- | --- | --- |
| Boost | 40% | Two seconds of extra thrust with a higher top speed |
| Shield | 35% | Seven seconds of protection; it absorbs one rear-end hit and slows the rival you hit |
| Slip Trap | 25% | Drops a trap just behind your kart that stays live for 18 seconds; any rival who touches it loses 40% of their speed for about 1.7 seconds |

Traps only catch rivals, so you can drive through your own handiwork safely.

## Run it offline

Open `game/index.html` in any modern desktop browser. It works straight from the file system with no server, no internet connection and no install. The canvas scales to fit the window at 16:9.

If you prefer a local address, for example to try it from another device on your network, serve the `game/` folder with any static file server, such as `python3 -m http.server`.

Screenshot poses for capturing stills:

- `game/index.html?shot=grid` shows the starting grid under the countdown.
- `game/index.html?shot=race` shows mid-race action with an item in hand.
- `game/index.html?shot=finish` shows the results screen.

The `screenshots/` folder holds three matching captures: `1-grid.jpg`, `2-race.jpg` and `3-finish.jpg`.

## Write the dossier

`node main.ts` packages the project for review. It needs Node 22.18 or newer (tested on 24.22.1) so TypeScript runs without a separate compiler, and there is nothing to install.

What it does:

1. Copies `game/` and `screenshots/` into the output directory, `/output` by default.
2. Builds `dossier.json` there with the vendored library `vendor/makefun-game.ts` (`buildDossier`). The file follows the `makefun/dossier/v1` schema and carries the screenshots as embedded images (the first by name is the cover) plus the `## Game` text block with the game's source inlined.

Run it outside the grading container by pointing `MAKEFUN_OUTPUT_DIR` somewhere writable:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Before writing the dossier, the script checks the caps the scorer applies: at most 4 screenshots at 256 KiB each, at most 993 entries and 48 MiB under `game/`, `game/index.html` at most 1 MiB, and text within 160 KiB. If any cap is broken it prints every refusal it found with the measured value, exits with code 1, and writes no `dossier.json`.

The exit code is 0 on success. `SUNSET HARBOR GP` is printed to stderr as a progress line.

## Project layout

- `game/index.html` holds everything: track generation, physics, AI drivers, item logic, audio synthesis, HUD and menus.
- `screenshots/` holds the three captures used as the dossier's images.
- `main.ts` is the dossier builder, with `vendor/makefun-game.ts` providing `buildDossier` and the cap checks.
- `LICENSE` is the MIT license.
