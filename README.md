# Twin Lakes — Spot the Difference

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Visitor-Danzel/twin-lakes-spot-difference/rank.svg)
![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Visitor-Danzel/twin-lakes-spot-difference/reward.svg)

Entry for the [make.fun bounty “Make the best spot the difference game”](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400).

A complete, original spot-the-difference game in **one static file**
(`game/index.html`, ~33 KB). Open it in any desktop browser — it runs fully
offline: no network requests, no external assets, no build step.

Two almost-identical lakeside scenes sit side by side. Click a spot on
**either** picture where they differ:

- Found differences get a **gold ring with a ✓ badge on both pictures**.
- The **Remaining** counter always shows how many are left, with a progress bar.
- Wrong clicks show a red ✕, shake the picture, and cost 25 points + 5 seconds.
- **Hint** (3 per level) pulses a ring around a remaining difference and names it.
- Finishing a level shows a win card: confetti, 1–3 stars, time, score, accuracy.

## Levels

| Level | Scene | Differences |
|-------|-------|-------------|
| 1 · Day | sunny morning | 5 |
| 2 · Sunset | orange dusk | 8 |
| 3 · Night | moonlit, stars, lit window | 12 |

The 12 possible differences: the sun's face, a cloud's extra puff, a missing
bird, kite colour + tail bows, cabin roof colour, a cat in the window, the
door wreath, chimney smoke (puffs vs rings), apple-tree fruit, sailboat stripe
+ flag, flower-patch colours, and the fence cat.

## Controls

- **Mouse / touch:** click either picture.
- **Keyboard:** click a picture to focus it, move the crosshair with arrow keys
  or `W A S D` (Shift = fine), guess with `Enter`/`Space`, hint `H`, restart `R`.
- **Sound:** WebAudio-synthesized (no audio files), toggleable.

## How it works

The scene is drawn twice from a single SVG builder function. Picture B flips a
set of "difference switches", so the two pictures are identical except for the
intended differences. All artwork is original vector shapes generated in code.

## Entry layout

```
main.ts                  hands the entry in (Node 22, standard library only)
vendor/makefun-game.ts   make.fun kit library, unchanged
game/index.html          the whole game
screenshots/             4 screenshots (first by name is the cover)
LICENSE                  MIT
```

Run the entry program locally:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

It copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.
