# Night Market Stall: Find 12 Differences — 6 stalls, 12 differences each, 3 hints, 2-minute clock

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/SeemVakFir/night-market-stall-find-12/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/SeemVakFir/night-market-stall-find-12/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

A spot-the-difference game for the [make.fun "Make the best spot the difference game" bounty](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400). It runs in a desktop browser from static files, with no network request.

## The stall at 6 PM vs 9 PM

One Indonesian night-market stall, drawn twice with big, uncluttered shapes: five hero jars on a shelf, a watermelon crate, oranges, bananas, one price tag, the vendor, and his cat under a striped awning, a full moon and a paper lantern. Between 6 PM and 9 PM, 12 things changed. Find them all before the clock runs out.

- **6 stalls** (Fruit & Candy, Grill Smoke, Toy Corner, Drink Stand, Lantern Lane, Grand Finale) in one shared stall frame — same indigo night, cream-striped awning, wooden counter and hero layout at every counter, with each stall's own accent colour, sign, jar palette, jar glyph and vendor outfit — and 12 differences drawn from an 18-difference pool: a crescent moon, a swapped stall number, a recolored jar, a white cat, a missing watermelon slice, fewer bananas, a price tag that jumped from 10K to 25K…
- **Click either picture** — found differences get one clean green ring and check on both panels; the HUD counter shows how many remain.
- **Streaks and score**: consecutive finds pay more; wrong clicks cost 5 seconds and break the streak.
- **3 hints** per stall (H key or button) ring one hiding difference; **R** restarts the stall.
- **Level select** — six named stall buttons under the panels (or keys **1–6**) jump straight to any stall; the HUD shows the stall name, how many differences are **left**, found count, **streak**, score, clock and a progress bar. 72 shifts in all: recoloured, removed, swapped, reshaped or renumbered.
- **2-minute clock** per stall, time bonus for finishing early.

## Controls

- **Mouse click** on either panel — claim a difference
- **H** — hint, **R** — restart stall, **1–6** — jump to a stall

## What is in this repo

- `game/` — the playable game: one self-contained `index.html`, all art drawn in code on canvas, no external files, no network.
- `screenshots/` — 3 screenshots (1280×960) of the game running in desktop Chrome (`?shot=1` stages the scene deterministically): stall 1 in the shared frame, with 4/12 differences found and marked on both panels, plus two more stalls.
- `main.ts` — the hand-in program: copies `game/` plus `screenshots/` into `/output` and writes `dossier.json` through the vendored make.fun library.
- `vendor/makefun-game.ts` — library from the kit, kept exactly as handed out.

## Licence

Released under MIT; the full text sits in `LICENSE`.
