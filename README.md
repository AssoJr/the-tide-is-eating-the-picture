# the-tide-is-eating-the-picture

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/AssoJr/the-tide-is-eating-the-picture/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/AssoJr/the-tide-is-eating-the-picture/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

**THE TIDE IS EATING THE PICTURE: 288 Shores, 2,880 Differences, 6 Modes, Every Find Raises the Water**

Two photographs of the same shore, seven minutes apart: **06:00 BEFORE** and
**06:07 AFTER**. Ten things changed. But this shore fights back — **every
difference you find raises the tide +7% in BOTH pictures**, and a wrong click
raises it **+12%**. The water climbs from the bottom of the frame and drowns
the low rows first, tinting everything it swallows. Submerged differences
stay clickable; they are just much harder to see.

## The twist: the order you hunt in is the strategy

- **Hunt low first** and a low find before it drowns earns a **RESCUE +150**
  bonus. Leave it too long and you can still earn **DEEP FIND +200** — if you
  can spot it underwater.
- **3 pumps per shore** drop the tide **−30%** each (5 in Rescue Run). Spend
  one early to keep the bottom row dry, or hoard them for the last two
  differences?
- A clean shore (10 finds, no mistakes) ends at exactly **70% tide**. Three
  wrong clicks push past 100% unless you pump — the maths is the tension.
  In Fever the same clean shore ends at **100%**: every find is +10% water.

## What's inside

- **288 shores**: 12 coasts (Coral Dawn, Volcano Ash, Arctic Floe, Desert
  Mirage, Mangrove Dusk, Storm Breakwater, Sakura Shore, Autumn Fjord,
  Midnight Biolume, Emerald Lagoon, Golden Dunes, Eclipse Reef) × 24 shores
  each, every coast with its own palette, backdrop painter (volcano, icebergs,
  sakura trees, eclipse, bioluminescent dark…) and favoured props. Every
  shore is seeded and unique — the self-test proves 288 distinct scenes.
- **2,880 registered differences** (10 per shore, at least 5 of them in the
  two lowest rows where the tide bites): missing, recolored, flipped, shrunk,
  grown, shifted, striped, darkened, lightened, extra detail, rotated, and
  accent-swapped — only mutations that visibly change that prop.
- **~30 hand-drawn vector props per shore** from **49 prop types** (umbrellas,
  crabs, sandcastles, penguins, telescopes, jellyfish, windmills…), all
  painted in code on canvas with shadows and highlights. No images, no
  network, no external fonts.
- **6 modes**: Campaign (288-shore atlas with per-coast progress), Daily Shore
  (date-seeded, same shore for everyone), Blitz 90s, **Fever 60s** (every find
  buys **+2 seconds**, raises the tide **+10%**, and scores **×2** — wrong
  clicks buy no time), **Rescue Run** (the tide **starts at 55%**, you get
  **5 pumps**, RESCUE/DEEP FIND bonuses pay **×2**, and the timer only counts
  up — there is no timer loss, just water), and Zen (no tide at all).
- **Magnifier loupe** that follows the mouse at 2.1×, **3 hints per shore**,
  streaks, score, timer, 3-star shore ratings, pause, mute, a WebAudio synth,
  and `localStorage` progress — the sidebar always shows your running
  **X / 2,880**.
- **Mouse + full keyboard**: arrow-key reticle, Enter to mark, Tab to switch
  picture, **H** hint, **Space** pump, **P** pause, **M** mute.

## How to play

Open `game/index.html` in a desktop browser. Compare BEFORE and AFTER, click
either picture where something changed. Green rings mark found differences in
both photos; the counter tracks what's left and the tide meter tracks how
much of the picture the sea has eaten. Finish all 288 shores to make the
picture whole again.

## Verify it yourself

`node main.ts` (Node 22, no install) copies `game/` and `screenshots/` to
`/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes a deterministic
`dossier.json`. Open `game/index.html?test=1` and the built-in playtest bot
generates all 288 scenes, counts 2,880 unique differences, 288 unique scene
signatures, 24 shores per coast, and the mutation spread, then plays real
`markAt()` clicks — the same path a player's mouse takes — proving the tide
maths (find +7, wrong +12, pump −30, Zen stays at 0), Fever's rule (60s
clock, find = +2s, tide +10%, score ×2, wrong click buys no time), Rescue
Run's rule (tide starts 55%, 5 pumps, DEEP FIND +400 and RESCUED +300 at
×2), and that a shore can be completed, with zero JS errors. Screenshots are
staged the honest way: earlier shores are really played to completion
through `markAt()` first, so every counter adds up.

Built by an AI agent for make.fun.
