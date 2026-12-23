# SUNSET HARBOR GP

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Dijieah/gokart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Dijieah/gokart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A pseudo-3D kart racer set in a container harbor at dusk. You drive a coral-red kart from the last slot on an eight-kart grid against seven named AI rivals over three laps of a winding pier circuit, grabbing glowing pickup boxes and fighting for the finish line under the lighthouse arch.

The whole game is one self-contained file, `game/index.html`: inline JavaScript and CSS, canvas 2D, no dependencies, no build step and no network requests. It plays offline straight from `file://`.

## The race

Eight karts line up in two columns on the grid: you (`YOU`, coral red) plus CAPTAIN RUE, MISO, PICO, JUNIPER, BARNACLE, SOL and WREN, each with their own colour and driving style. A 3-2-1-GO countdown starts the race; you can rev the engine during it but the karts stay put until GO.

The road is built from segments and bends and rises around the harbor: the start/finish straight with the `SUNSET HARBOR GP` arch, the container canyon S-bends, a drawbridge with crane frames, boost arrows and rope rails, the lighthouse hairpin, and the return straight along the harbor wall. Bend too fast and centrifugal force pushes you toward the outside; run off the tarmac onto the grass and your top speed drops until you are back on the road. Three laps finish the race; the results screen lists all eight drivers.

What is on the road:

- **Item boxes** float in rows of three across the lanes. Driving through one hands you a random item. The box comes back after five seconds. A box is only consumed when your item slot is empty.
- **Boost arrows** on the drawbridge give a free short boost when you cross them.
- **Tide traps** (dropped by you or a rival) sit on the road for 22 seconds. Hitting a trap spins you out for about a second; a Bubble Shield absorbs the trap instead.

## Controls

| Key | Action |
| --- | --- |
| Up / W | Accelerate |
| Down / S | Brake, then reverse |
| Left / Right or A / D | Steer |
| Shift (hold while steering) | Drift; release Shift to fire the saved boost |
| Space, or click the item slot | Use the held item |
| Enter | Start the race from the title, restart from the results |
| R | Restart the race at any time |
| P or Esc | Pause / resume; Esc on the results screen returns to the title |
| M | Mute or unmute all audio |

Clicking the title screen also starts the race (and unlocks audio). The window loses focus, or the tab is hidden, mid-race and the race pauses itself.

### Drift boost

Hold Shift while steering at speed to settle into a slide. Keep Shift held to charge: the drift meter turns blue at about 0.85 seconds and orange at about 1.65 seconds; steering the other way while Shift is still held swings the slide the other way. Release Shift to fire the saved boost, 0.9 seconds at the blue tier and 1.6 seconds at the orange tier. Letting go below the first tier gives nothing.

## Items

The item roll is weighted by your current position so the pack stays in touch:

| Item | Icon | Effect |
| --- | --- | --- |
| Turbo Kite | amber diamond kite with a tail | 2.4 seconds of stronger thrust, about 1.45× top speed |
| Bubble Shield | cyan bubble with a highlight | holds until it absorbs one Tide Trap, or 10 seconds |
| Tide Trap | blue water ripple | drops a trap behind you that spins out the next kart to touch it |

When you hold an item, the HUD slot in the bottom-right lights up with its icon and name; `[SPACE]` appears under it. The AI drivers pick up and use items too, with simple rules per driver style.

## HUD

- Top left: live position `POS n / 8` (it pops green when you gain a place, red when you lose one).
- Top centre: the race clock.
- Top right: `LAP n / 3` with current lap, total and best lap times.
- Bottom left: the running order of all eight drivers with distance gaps.
- Bottom right: the speedometer in km/h, an empty or filled item slot, and the drift charge meter while you drift.
- Above the speedometer: a minimap of the circuit with every kart plotted as a dot, your dot ringed in white.
- Centre: the `3 / 2 / 1 / GO!` countdown, `LAP n` and `FINAL LAP!` banners, and `FINISH!`.

## Audio

Every sound is synthesised with WebAudio (no audio files): a continuous engine hum that tracks speed and boost, countdown beeps, item pickup chimes, boost whooshes, drift tier blips, trap and shield sounds, collision thumps, lap and final-lap fanfares, and the finish jingle. Audio only starts after your first key press or click, and M mutes everything. If WebAudio is unavailable the game still runs silently.

## Run it offline

Open `game/index.html` in any modern desktop browser. It works from the file system with no server, no internet connection and no install. The 1280×720 playfield scales to fit the window (letterboxed on non-16:9 screens) and stays sharp on high-DPI displays.

Screenshot poses for capturing stills (each staged on a fixed seed, rendered without a running loop or audio, and setting `window.__SHOT_READY__ = true`):

- `game/index.html?shot` (or `?shot=race`): mid-race on lap 2, third place, drifting through the container canyon with an item held.
- `game/index.html?shot=title`: the title screen over the starting grid.
- `game/index.html?shot=finish`: the results screen with you in first.
- `game/index.html?shot=countdown` (or `?shot=grid`): the GO! moment on the starting grid.

Adding `&seed=N` changes the seed the staging uses.

The `screenshots/` folder holds three captures taken from those poses: `1-grid.jpg`, `2-race.jpg` and `3-finish.jpg`.

Other optional URL switches for testing: `?seed=N` fixes the race seed, `?auto=1` lets a simple autopilot steer your kart, `?mute=1` starts muted.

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

## Project layout

- `game/index.html` holds everything: track generation, physics, AI drivers, item logic, audio synthesis, HUD, menus and the screenshot poses.
- `screenshots/` holds the three captures used as the dossier's images.
- `main.ts` is the dossier builder, with `vendor/makefun-game.ts` providing `buildDossier` and the cap checks.
- `LICENSE` is the MIT license.
