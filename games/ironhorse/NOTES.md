# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks and the SPINNING WINDMILL, jump the gun-car
burst, punch or stomp bandits, SWAT HAWKS out of the air, BOLT loose longhorns over the
side, STOMP the ironclads, hunt the WANTED riders, DRAFT a boon at every stage break,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
4-5 hearts on the opening runs (3 later), 3 stars, a rank letter, a time medal, a live PB,
best score in localStorage, 5 rider outfits, 24 runs + endless LONG HAUL, level select,
`#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr` / `#draft` / `#dump`,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `crit` (steers), `mills` (rotors), `air` (hawks), an
optional `slick`, `ground`, `lip` (`groundAt(z,x)`) and `pal`. Pooled Points particles +
rings, pooled bullets/bombs/grenades, Web Audio sfx + wind bed + clacks + music, chase
camera, composer, `PALS[]`. World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player;
shot.mjs `auto:<ms>,<lvl>,<every>`. `rockTri(mat,tile,strata)` patches any
MeshStandardMaterial with a world-space triplanar noise + strata pass.

## OLD ROUNDS (compressed)
- R1-R5: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, SHARPESHOOTER,
  endless LONG HAUL; HURDLE/STACK/VENT, NEAR MISS + bullet-time, live star gates.
- R6-R9: legibility, dust-chase sign, slide, camera rig; WALLX 31, level select; TORN DECK,
  SWINGING WRECK, BULL, THROWER, WAVES, results crane; WARM-UP ZONE, four STAGES per run,
  RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, wall UV retile, cliff vertex colours; SHADOWS FIXED, plank
  deck, PMREM env, motes + light shafts, brass HUD.
- R13: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, runs 17-19, medal scorecard.
- R14: WANTED RIDERS (bounty board), outfit unlocks, time medals, named combo tiers.
- R15: gorge mid-distance layer, `DBG.auto` bot, real fps counter, distance-spaced bounty riders.
- R16: gamepad + touch input, run rail with stage ticks, single banner queue.
- R17: ART/LIGHTING PASS — metric rock tiles, sun-dominant lighting, dust fog, speed lines.
- R18: THE CATTLE CAR (BOLT / BULL-DOGGE), THE IRONCLAD (punch rings off), runs 20-21.
- R19: camera push-back for 45 m of readable deck; car ENDS legible; crimson cape; loot outline.
- R20: run rail rebuilt as brass instrumentation; banner ribbon; level select scrolls; results
  panel scrim; crate bands; abutments pushed back.
- R21: K.O. payout bug fixed; camera deck-centred; mercy zone tuned; HUD chips cut to 8;
  feed repeat merging; pause/results scrims; scree ribbon rebuilt.
- R22: ART PASS — world-space triplanar rock shader (`rockTri`), palette re-order, near
  terraces pushed down and out, shaded cliff bounce lifted, periodic sky ridge.
- R23: THE DRAFT (a boon at every stage break), THE CANYON HAWK, THE WINDMILL CAR,
  runs 22-24.

## ROUND 24 — FUN AND DEPTH: A RIDER THAT READS, A RUN YOU CAN FINISH

### The 10 worst problems I could see (shot.mjs, 8+ screens, harsh review)
1. **THE RIDER WAS STILL A RED BLOB.** ~26 overlapping cream shells, a crimson DISK across
   the shoulders, a black BackSide shell around each of them, legs hidden by a long skirt.
   From the chase camera: a red-and-white barrel with a hat. 22 rounds of notes, 0 progress.
2. **RUN 1 IS A GRAVEYARD.** The bot (and any human) lost a heart every ~110-130 m on the
   EASIEST run and died at 628/820 m. The tutorial kills you before it can teach you.
3. **THE DRAFT HID ITS OWN CLOCK.** The world drops to 5 % and the cards close after 7 s,
   but nothing on screen said so — reading the third card silently cost you the choice.
4. **THE DRAFT SCRIM WAS NEARLY OPAQUE.** It wiped the HUD and the world out of the frame;
   a stage break looked exactly like a crash.
5. **THE FIRST STAGE BREAK FIRED AT 150 m OF A 2150 m RUN** (`warmMetres+60`, and the late
   runs have a short mercy zone). You were asked to build your run before meeting a hazard.
6. **LOOT WAS AN ORANGE EGG.** Beam opacity 0.13 and a halo at 0.05-0.43 = invisible in a
   sunlit canyon; the "$" decal was a 0.46 quad parked INSIDE the bag shell. The most
   collected object in the game had no "pick me up" language.
7. **THE PB WAS NEVER SHOWN DURING A RUN.** Best score lived in localStorage and only ever
   printed on a level card, so mid-run there was nothing to chase — no "one more try".
8. **THE ROUND-23 CONTENT WAS SILENT.** The hawk telegraphed with a plain beep, the
   windmill had no sound at all: the two newest and deadliest things were the two you could
   not hear coming.
9. **THE HEART TANK WAS HARD-CODED TO THREE** in the HUD, the whisky drop rule
   (`hearts<3`) and the menu copy, so any larger tank would have drawn dead empty slots.
10. **NOBODY HAS EVER FINISHED A RUN.** Twenty-three rounds; the last one ended at 628 m.

### What I changed
1. **THE RIDER WAS REBUILT FROM ZERO** (`buildPlayer`). New rules: three value bands and
   nothing else (DARK hat / BRIGHT duster / DARK trousers), ONE outline shell (the duster
   only), NO colour disk across the shoulders (crimson is now a small neckerchief cone plus
   a whipping tail), a SHORT skirt so the LONG dark legs and the run cycle are visible, and
   half as many meshes. New `M.trouser` (0x3d2b22) sits between the coat and the deck in
   value so the stride reads. The old body is kept as `buildPlayerLegacy()` with `if(1)return`
   — **delete it next round**, it is dead weight. Verified in shots: he is now an obvious
   gunslinger from behind at 8 m and still a silhouette at 40 m.
2. **DIFFICULTY CURVE REBUILT.** `maxHearts(li)` = 5 / 5 / 4×6 / 3; warm-up lengthened
   (330 / 270 / 190 / 125 / 90 m); the first four runs fall back to a FLAT wagon 50 % of the
   time so the ideas they teach arrive with room to breathe; the whisky drop keys off
   `S.maxH` and fires 30 % of the time when hurt. The HUD heart row is now `S.maxH` slots.
   **RESULT: the bot FINISHED RUN 1 for the first time in twenty-four rounds** — 814/820 m,
   2 hearts left, 11/8 loot, 12 K.O.s, 39 090 points, 60 fps, zero console errors.
3. **THE DRAFT NOW HAS A CLOCK.** `DRAFT_T = 8` s with a draining bar, a live `AUTO-PICK IN`
   countdown and a warning tick under the last two seconds. The scrim is a light vignette,
   so you can still see the deck running away under the train. Header text got a shadow so
   it reads over a sunlit sky. PATCH YOU UP no longer claims the tank "holds FIVE".
4. **STAGE SCHEDULE IS NOW A FRACTION OF THE RUN**: `stBase = max(warm*0.75+30, dist*0.18)`.
   Run 23's first break moved from 150 m (7 %) to ~387 m (18 %); run 1's sits at 277 m.
5. **LOOT READS AS LOOT**: beam 0.13 → 0.26, halo 0.12+0.46·near and 1.7× bigger, and the
   "$" is a 0.58 quad pushed clear of the bag shell on both faces.
6. **A LIVE PB IN THE SCORE PANEL**: `PB 12345 · 11745 to beat` while you are behind, and
   `★ NEW BEST +n` in green the instant you pass it. Styled as a brass chip, not a footnote.
7. **SOUND FOR THE NEW CONTENT**: `screech` (the hawk screams before it stoops), `dive`
   (the rushing whistle of the stoop), `creak` (the rotor's gear-head on every third of a
   turn while it is near, so you can hear the rhythm of the gap), `grind` (steel biting a
   boot when a paddle catches you) and `near` (a sharper zip on a near miss).
8. Menu copy fixed: "lose all your hearts and the run ends".

### Verified with shot.mjs (zero console errors on every single shot)
Menu; run 1 with W/A/D/SHIFT/F/C; the new rider close up and at 40 m; the draft with its
countdown (both `#draft` and a real in-run break on level 23); levels 1, 20, 22, 23, 24 and
the endless LONG HAUL; the lose panel; **a full bot run of RUN 1 to the gate**; `#lvl23+wind`.

### Still weak — round 25 starts here (honest)
- **THE WINDMILL IS STILL UNSEEN.** `#lvl23+wind` teleports the rider to it and in two
  attempts the deck in front of him was empty. The collider and the new creak are proved,
  the SILHOUETTE is not. NEXT ROUND: add a `DBG.mk('wind')` variant that also freezes the
  rider 10 m out and put a light on it, then LOOK at it.
- **THE HAWK IS STILL UNSEEN.** It now screeches, so you can hear it, but nobody has
  captured it mid-dive with the target ring legible.
- **THE OLD RIDER BODY IS STILL IN THE FILE** as `buildPlayerLegacy()` with `if(1)return`.
  Delete it — it is 110 lines of dead code and a trap for the next round.
- **THE DUST PUFF IS TOO WHITE AND TOO BIG.** A landing throws a 15-particle near-white
  cloud that briefly hides the rider on the pale palettes. It should be ochre and lower.
- **THE BOTTOM-CENTRE HINT AND THE BOTTOM-LEFT FEED STILL FIGHT**, and world popText and
  the feed are still two systems saying the same thing ("SCRAPED — no heart lost").
- **THE DUST CHASE IS DEAD.** `rearGap` pins at its 48 m ceiling within four seconds of
  every run, so braking never matters and the whole danger system is decoration.
- **LEVEL LENGTHS ARE NOT MONOTONIC** (run 19 is 2900 m, run 20 is 2100 m) and 2.9 km at
  28 m/s is a ~2 minute run — the "one more try" loop is weaker on the late campaign.
- **NO UNLOCK IS TIED TO THE NEW HEART TANK**, and the 4-5 heart opening runs mean the
  first two runs are now possibly TOO easy — the curve needs a playtest, not a formula.
- **STRATA ARE STILL A TOUCH TOO GRAPHIC** on the shaded cliff at 40 m.
- **THE WIN PANEL SHOWS "<1s RUN"** if the gate is reached instantly; harmless, but ugly.
