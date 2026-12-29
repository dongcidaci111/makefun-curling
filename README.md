# Button & Broom — a curling duel

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/dongcidaci111/makefun-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/dongcidaci111/makefun-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete top-down curling game in one self-contained HTML file: you (crimson)
against the house rival (gold), eight stones a side per end, hammer, hog-line
rule, guards, draws, takeouts and sweeping that leaves a polished brush trail
on the pebble ice. Entry for the make.fun bounty "Make the best curling game".

## Play it

Open `game/index.html` in a desktop browser — no build step, no network.

- Mouse aims, hold to charge the weight, release to throw
- Q / E choose the turn (curl); hold the mouse or S to sweep a sliding stone
- Arrows + Space play it all from the keyboard; M mutes the synthesised sound
- Pick 4, 6 or 8 ends and the rival's strength (Club night / League / Bonspiel)

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` into `out/` and writes `out/dossier.json`
with the vendored make.fun game library.

## How it works

Physics runs in metres on a real-proportioned sheet: ice friction, a turn that
bites harder as the stone slows, equal-mass elastic collisions, stones removed
past the back line or over a sideline, and a thrown stone that never crosses
the hog line is hogged. Sweeping cuts friction and straightens the curl. The
rival reads the house each delivery and picks a draw, guard or takeout, thrown
with human error scaled by difficulty. The camera follows the stone, the strip
at the bottom maps the whole sheet, and the HUD always shows the end, the
hammer, the score and who is counting.
