# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks and the SPINNING WINDMILL, jump the gun-car
burst, punch or stomp bandits, SWAT HAWKS out of the air, BOLT loose longhorns over the
side, STOMP the ironclads, THREAD the gap in a WALL OF FLAME, dodge logs rolling SIDEWAYS,
hunt the WANTED riders, DRAFT a boon at every stage break, spend ADRENALINE, hit the loot
quota, beat the three score gates, reach the green gate.
5 hearts on the opening runs (3 later), 3 stars, a rank letter, a time medal, a live PB,
best score in localStorage, 5 rider outfits, 26 runs + endless LONG HAUL, level select,
`#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr` / `#draft` / `#dump`,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `mills`, `air`, **`fires`**, an optional `slick`, `ground`,
`lip` (`groundAt(z,x)`) and `pal`. Pooled Points particles + rings, pooled bullets/bombs,
Web Audio sfx + wind bed + clacks + music, chase camera, composer, `PALS[]`.
World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player; shot.mjs `auto:<ms>,<lvl>,<every>`.
`shot.mjs` also takes `eval:<js>` and `jsfile:<file>` — use them to reach new content.
`rockTri(mat,tile,strata)` patches any MeshStandardMaterial with a world-space triplanar
noise + strata + distance-detail pass. Screen-left is +x, i.e. the SHADED wall.
**applyPal() OVERWRITES light colours/intensities every level load** — tuning a light's
constructor colour does nothing. Touch `applyPal` (or `TINT[]`).

## OLD ROUNDS (compressed)
- R1-R9: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, sharpshooter,
  endless LONG HAUL; hurdle/stack/vent, NEAR MISS + bullet-time; legibility, slide, WALLX 31,
  level select; TORN DECK, SWINGING WRECK, BULL, THROWER, WAVES, results crane; WARM-UP ZONE,
  four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, wall UV retile, cliff vertex colours; SHADOWS FIXED, plank
  deck, PMREM env, motes + light shafts, brass HUD.
- R13-R16: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, runs 17-19, medal scorecard; WANTED
  RIDERS, outfit unlocks, time medals, named combo tiers; gorge layer, `DBG.auto` bot, real
  fps counter; gamepad + touch input, run rail with stage ticks, single banner queue.
- R17-R21: ART/LIGHTING PASS; THE CATTLE CAR + THE IRONCLAD, runs 20-21; camera push-back,
  crimson cape, loot outline; run rail as brass instrumentation; K.O. payout bug, camera
  deck-centred, mercy zone, HUD chips cut to 8, pause/results scrims.
- R22-R24: world-space triplanar `rockTri`, palette re-order, THE DRAFT, THE CANYON HAWK,
  THE WINDMILL CAR; THE RIDER REBUILT FROM ZERO + difficulty curve rebuilt; draft clock, live PB.
- R25: LIGHTING + GRADE PASS (totals down ~35 %, no black MIX); rider's third value.
- R26: CAMERA REFRAME, lateral lock, DUST ECONOMY REBUILT, the DUST GAUGE, adrenaline throws
  the wall back 11 m, rock detail octaves at distance.
- R27: COMPLEMENTARY SPLIT (buttresses/spires/terraces branch on `lit`), the bounce light is
  actually cool (fixed in `applyPal`), the vanishing point got its value back, the HERO LIGHT,
  the dust gauge as an instrument, haze instead of light sabres, verdigris crates, near-black
  rim spires on the unsun side.

## ROUND 28 — NEW CONTENT: FIRE AND TIMBER

### The 10 worst problems (shot.mjs, 12 screens, harsh review)
1. **THE GAME HAD NO NEW IDEA IN FIVE ROUNDS.** Twenty-four runs, and R23 was the last new
   mechanic. Every screenshot of runs 20-24 was the same three shapes.
2. **THE GOLD DOME ON THE RIDER'S HAT** — on the list since R23. It was the hero light,
   not the loot halo: a warm 0xffeedd point light 2.5 m above his skull.
3. **THE LOOT BEACON'S FADE WAS MEASURED FROM THE LENS** (third round on the list).
4. **THE MENU SAID "24 RUNS" HARD-CODED** while the campaign had already grown.
5. **THE FIRE IDEA NEEDED A SHAPE, NOT A BOX.** Every obstacle is a solid; nothing asks the
   player to *find a hole*.
6. **EVERY OBSTACLE IS STATIC IN X** (or sweeps in a plane) — nothing crosses your lane.
7. **THE NEW RUNS WOULD HAVE LANDED ON THE EMBER-NIGHT PALETTE**, where an orange fire is
   invisible.
8. **AN EMISSIVE 1.8 COAL BAR CLIPPED THROUGH BLOOM** into a white slab across the deck.
9. **THE LOGS WERE DARK BROWN ON A DARK DECK** — invisible at 20 m.
10. **26 RUNS DID NOT FIT THE LEVEL SELECT** — RUN 26 sat half under the BACK button.

### What I added (the content)
1. **THE BURNING TANKER (`fire` car kind).** Two tanker halves torn off the wagon lean
   against the curbs OUTSIDE the running lanes, still burning, oil running down the planks —
   and across the deck is a **WALL OF FLAME with exactly ONE gap**: a water-soaked strip with
   cold blue mist, chalked chevrons and two iron posts. Three answers, all paid for:
   **THREAD** the gap (+260 x combo, a cyan burst, +0.16 adrenaline, hit-stop), **jump** it
   (apex 2.6 m over a 1.5 m wall), or **ADRENALINE** straight through it — DOUSED, steam
   cloud, +140. Tongues flicker on two sine phases, coals throw sparks and smoke every frame
   from the pooled systems. Late runs get TWO walls per wagon.
2. **THE TIMBER CAR (`timber` car kind).** A rack of 2-3 logs that breaks loose and rolls
   **SIDEWAYS**, bouncing off the curbs at 1.5-2.6 m/s, throwing grit. The first obstacle in
   the game that crosses your lane, so the verb is rhythm: wait for the far side, cross behind
   it. Jump it, dodge it, or **punch it and SPLIT it** (+180, pine chips, no barrel boom).
3. **RUN 25 · THE FIRE LINE** (2200 m, ASH-FALL palette so fire reads against grey) and
   **RUN 26 · TIMBER RUN** (2340 m, jade gorge). Both in the ENDLESS mix too, so the LONG
   HAUL inherits them.
4. **THE BOT LEARNS BOTH** (`autoPilot`): it reads the gap and runs into it, and it jumps or
   steps out of a log's sweep — so `#lvl25` / `#lvl26` are testable end to end.
5. `runCount` on the menu is now `RUNS`, not the literal 24.

### Fixes
- **THE HERO LIGHT IS A COOL BACK RIM** — 0xcfe4ff, 1.9 m to the shaded side, 2.3 m up,
  4.2 m behind, 0.6. The gold dome is gone and the rider finally has one cool note.
- **THE LOOT BEACON'S FAKE IS MEASURED FROM THE RIDER** (`(wz-P.z-1)/10`), so nothing within
  a metre of him glows at all. Four rounds late.
- The coal line is a flat unlit `M.coal` (0xd8480e) instead of an emissive standard material:
  it reads as fire without ever reaching the toner's ceiling.
- Level-select cards are 12 px shorter; all 26 runs + BONUS MODE fit at 720p.

### Verified with shot.mjs (zero console errors on every shot)
Menu; the level-select board (26 runs); 9 s and 26 s bot runs of RUN 1 and RUN 25; the fire
wall from 10/26/30/34 m; `DBG.mk('timber')`; `#win`; `#lose`; the results panel.

### Still weak — round 29 starts here (honest)
- **THE FLAME WALL STILL READS AS A PALE BAR, NOT FIRE.** The tongues are additive sprites at
  0.19 opacity and they survive bloom, but there is no silhouette, nolicker of colour from
  yellow at the base to red at the tip, and the GAP is not obvious from 40 m — the only
  thing that marks it is a small cyan mist quad. It needs a real flame shader or a canvas
  texture with a hard alpha edge, and the gap needs a floor decal that reads at speed.
- **THE TIMBER LOGS ARE STILL SMALL.** They read at 15 m, not at 40 m. They need to be fatter
  (r 0.6+) or paired with a rack that frames them.
- **NO NEW ENEMY.** Round 28 added obstacles only. The next obvious content is a foe — a
  coiled COPPERHEAD that strikes down the lane, or a caged puma that leaps — reusing the
  `crit` (critter) machinery rather than the bandit one.
- **THE CLIFFS ARE STILL CRUMPLED PAPER** (since R27): flat facets, no silhouette relief,
  no contact AO where the wall meets the deck. Geometry, not colour.
- **THE PICTURE IS STILL WARM-DOMINANT**; the deck (the largest surface) is still warm wood.
- **ADRENALINE STILL FILLS IN ~6 s** and the bot never spends it sensibly.
- **LEVEL LENGTHS ARE STILL NOT MONOTONIC** (run 19 is 2900 m, run 20 is 2100 m).
- **THE HAWK AND THE WINDMILL HAVE STILL NEVER BEEN SEEN ON CAMERA** in a real run.
- **THE HUD IS STILL EIGHT CHIPS IN TWO COLUMNS** with seven accent colours.
- **THE MENU BACKGROUND IS STILL MUDDIER THAN THE GAMEPLAY.**
