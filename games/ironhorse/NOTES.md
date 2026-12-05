# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks and the SPINNING WINDMILL, jump the gun-car
burst, punch or stomp bandits, SWAT HAWKS out of the air, BOLT loose longhorns over the
side, STOMP the ironclads, THREAD the gap in a WALL OF FLAME, dodge logs rolling SIDEWAYS,
DODGE a COPPERHEAD that strikes down the lane, hunt the WANTED riders, DRAFT a boon at every
stage break, spend ADRENALINE, hit the loot quota, beat the three score gates, reach the
green gate. 5 hearts on the opening runs (3 later), 3 stars, a rank letter, a time medal,
a live PB, best score in localStorage, 5 rider outfits, 26 runs + endless LONG HAUL,
level select, `#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr` / `#draft` / `#dump`,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `mills`, `air`, `fires`, **`snk`**, an optional `slick`,
`ground`, `lip` (`groundAt(z,x)`) and `pal`. Pooled Points particles + rings, pooled
bullets/bombs, Web Audio sfx + wind bed + clacks + music, chase camera, composer, `PALS[]`.
World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player; shot.mjs `auto:<ms>,<lvl>,<every>`.
`shot.mjs` also takes `eval:<js>` — use it to teleport the rider to content the streamer has
not reached yet (this is how every new thing got looked at this round).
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
  actually cool, the vanishing point got its value back, the HERO LIGHT, haze not sabres.
- R28: THE BURNING TANKER (a flame wall with ONE gap), THE TIMBER CAR (logs roll sideways),
  runs 25-26, the hero light made cool, the loot beacon fade measured from the rider.

## ROUND 29 — A FOE THAT ATTACKS, AND A METER THAT IS SPENT

### The 10 problems (shot.mjs, 20+ screens, harsh review)
1. **THE FLAME WALL WAS STILL A PALE BAR.** Additive soft sprites at 0.19 opacity = a glow
   with no shape, and additive over a bright sky is white. Four rounds on the list.
2. **THE GAP IN THE WALL WAS INVISIBLE AT SPEED.** One small cyan mist quad marked it.
3. **ADRENALINE WAS A TROPHY, NOT A RESOURCE.** It hit 1.00 in ~6 s and then sat there for
   the rest of the run; the bot never spent it, so no screenshot ever showed the effect.
4. **THE LATE RUNS HAD NO RUNNING ROOM.** The bot played runs 24/25 to 300 m and died in 10 s:
   a 90 m warm-up on a 2600 m run at 27 m/s is three seconds of grace.
5. **FIVE ROUNDS WITH NO NEW FOE.** R28 added obstacles; an obstacle is a thing you route
   around, a foe decides to attack you.
6. **PAL 11 (EMBER NIGHT) WAS AN ALL-RED SOUP** — three runs use it, and every screenshot of
   them was one hue from sky to deck with the rider a dark blob.
7. **THE GOLD DOME ON THE RIDER'S HAT** — fifth round on the list, still blamed on the light.
8. **THE DRAFT CARDS CLIPPED THEIR OWN TEXT** ("burns 2x longer." cut off by the card edge).
9. **THE HUD SAID "[C] READY" AT 50 % AND "[C]" WITH NO NUMBER**, so the meter had no unit.
10. **THE MENU NEVER MENTIONED FIRE, TIMBER OR ANY FOE FROM R23 ONWARD.**

### What I changed
1. **THE COPPERHEAD (new foe, `snk` on every wagon).** Coiled on one side of the deck from
   run 14 onward and in the LONG HAUL mix, so no new level card was needed. Three states on
   its own clock: COILED (sway, waiting), REARED (0.42 s telegraph - neck up, brand glow
   flare, a hiss) and STRIKE (the head snaps 2.5 m down the lane). Answers: jump the strike,
   be in the other half of the deck, or **punch it and take it off the train** (+240 x combo,
   it flips over the curb). King-copperhead scale (1.75x) with a black outline shell on the
   head, dark olive with near-black bands, gold eyes and a red tongue so it reads at 40 m.
   The bot learns it (steps out of its half, jumps a reared strike).
2. **THE FLAME WALL IS DRAWN FIRE.** New `flameTex()`: a hard teardrop alpha with the colour
   ramp baked in (white-yellow roots, orange body, deep red tip), NORMAL blending, so the
   wall has a silhouette; a small additive core inside each tongue for bloom, and drawn
   SMOKE plumes above (new `smokeTex()`) that drift slowly so the wall silhouettes the sky.
   Tongues are 2x denser and 2.3 m tall - it now reads as a wall, not a smear.
3. **THE GAP IS A GATE.** A 6 m chalked arrow runway leads into it, two iron posts carry a
   crossbar OVER the opening with a cold blue lantern on it, and every additive on the strip
   was cut to a third so it stops clipping to a white slab.
4. **ADRENALINE IS AN ECONOMY.** Gains x0.58 (a full bar is ~11 s of clean riding), the burst
   can be spent from 40 % and lasts 1.3-3.4 s scaled by charge, the gauge pulses and reads
   "[C] SPEND IT" / "[C] 62 %", and the bot burns it on danger, on a full bar and after 4 s
   of sitting on it. Telemetry after: the meter cycles instead of parking at 1.00.
5. **THE CURVE SOFTENED AT THE BACK.** Late warm-ups grow back (140/160/190 m instead of a
   flat 90) and a heart lost buys 2.9 s of mercy instead of 2.4. The bot now reaches 420-500 m
   on runs 25/26 where it used to die at 300 m.
6. **PAL 11 RE-BALANCED TO A COOL CHORD.** Warmth stays in the sun and horizon; sky, fog,
   bounce and rim went indigo/violet, the rock went mauve. The ember runs are no longer
   monochrome and the flame finally has something to burn against.
7. **THE GOLD DOME IS THE ITEM HALO, NOT THE LIGHT.** A bag the rider is about to collect
   projects exactly onto his hat; the halo is now fully off inside 7 m. Five rounds late.
8. Draft cards have a min-height and centred flex - no clipped text.
9. Menu lines added: the copperhead, the flame wall's gap and the sideways logs.

### Verified with shot.mjs (zero console errors on every shot)
Menu; 26 s bot runs of RUN 1 and RUN 26 (adrenaline cycling, 60 fps, no errors); the flame
wall from 13/26/48 m; `#lvl16` snake teleports COILED and REARED; `#draft`; `#win`; `#lose`;
the results panel; `#lvl25` and `#lvl26` end to end.

### Still weak - round 30 starts here (honest)
- **THE SNAKE IS UNTESTED IN A REAL FULL RUN.** Verified by teleport and two bot runs, never
  end to end; its damage box (|dx|<1.05) and reach (2.5 m) are guesswork and may be unfair on
  a narrow deck. It also needs a tell you can see from 40 m - the coil is small on a busy deck.
- **THE FLAME GAP STILL BLOOMS.** Lantern + mist + chevrons stack; better, not solved. The gap
  wants a *dark* lane with cyan edges, not a bright one.
- **A PIPE FILLS THE BOTTOM OF THE FRAME WHEN YOU PASS UNDER IT.** The camera is 6-9 m behind
  the rider, so anything just cleared occludes a third of the screen. Fade anything within
  ~4 m of the LENS.
- **THE CLIFFS ARE STILL CRUMPLED PAPER** (since R27): flat facets, no contact AO. Geometry.
- **LEVEL LENGTHS ARE STILL NOT MONOTONIC** and no run is shorter than 1900 m.
- **THE HUD IS STILL EIGHT CHIPS IN TWO COLUMNS** with seven accent colours.
- **THE MENU BACKGROUND IS STILL MUDDIER THAN THE GAMEPLAY.**
- **NO NEW LEVEL.** The snake was folded into existing runs on purpose; run 27 wants to exist.
- **THE BOT STILL NEVER USES DYNAMITE**, so that verb is unverified in an automated run.
