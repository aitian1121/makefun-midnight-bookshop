# The Midnight Bookshop — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/aitian1121/makefun-midnight-bookshop/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/aitian1121/makefun-midnight-bookshop/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

Entered in [Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400) on make.fun.

A complete, original spot-the-difference game that plays offline in a desktop
browser from its own static files. No network requests, no external assets:
every scene is drawn with Canvas 2D vector shapes and every sound is
synthesized with WebAudio.

## Play

Open `game/index.html` in Chrome (or any desktop browser). Two near-identical
illustrations sit side by side — click either picture where they differ.
Found differences get a gold ring on both sides, and the header always shows
how many remain.

- **3 chapters**: The Midnight Bookshop, Greenhouse Café, Harbor at Dusk
- **8 differences per chapter**: missing objects, colour changes, moved props
- **Scoring** by speed, with time penalties for wrong clicks
- **Hints** (H, 3 per chapter), **Pause** (P), **Restart** (R), **Sound** (M)
- Star rating and chapter-complete summary at the end of each chapter

## Layout

- `game/index.html` — the whole game (HTML + CSS + JS, self-contained)
- `main.ts` — Node 22 entry point: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `screenshots/` — real renders of the game
- `transcripts/` — the AI coding-agent session records that built it

## Run the entry point

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
