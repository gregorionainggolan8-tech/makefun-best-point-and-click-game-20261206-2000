[![Make.fun competition](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/c/best-point-and-click-game-20261206-2000)
[![Rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/gregorionainggolan8-tech/makefun-best-point-and-click-game-20261206-2000/rank.svg)](https://make.fun/c/best-point-and-click-game-20261206-2000)
[![Reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/gregorionainggolan8-tech/makefun-best-point-and-click-game-20261206-2000/reward.svg)](https://make.fun/c/best-point-and-click-game-20261206-2000)

# The Clockmaker's Last Melody

A complete, original point-and-click adventure game that plays offline in a desktop
browser from its own files — built for the
[make.fun "Make the best point and click game" competition](https://make.fun/c/best-point-and-click-game-20261206-2000).

Nora, apprentice clockmaker of Bellwick, must finish her late grandfather's music box
before the Winter Festival: find the missing brass gear, trade a shiny button with Pip
the magpie for the winding key, and recover the sheet music for "The Winter Melody" —
then play it from the attic window so the whole town can hear.

## How to play

- **Click** to walk, examine things, talk and pick things up.
- **Click an inventory item**, then click the world to use it there.
- **Click a dialogue line** (or press Space) to continue talking.
- **?** (top right) repeats your current objective. **R** restarts.
- Three scenes — the workshop, the garden at dusk, and the attic — with dialogue,
  an inventory strip, and a puzzle chain you can finish in a few minutes.

## Run it

```sh
node serve.ts        # serves game/ on http://localhost:8080
```

No build step, no libraries, no network requests: `game/index.html` and its ES modules
are all there is. Sounds are made with the Web Audio API.

## Layout

- `game/` — the playable game (`index.html`, `src/*.js`)
- `screenshots/` — 4 real renders of the game, taken in desktop Chrome
- `main.ts` — the hand-in program (Node 22): copies `game/` and `screenshots/` to
  `/output` and writes `/output/dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — the kit's library, unchanged

## License

MIT — see [LICENSE](LICENSE).
