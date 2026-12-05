# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks and the SPINNING WINDMILL, jump the gun-car
burst, punch or stomp bandits, SWAT HAWKS out of the air, BOLT loose longhorns over the
side, STOMP the ironclads, hunt the WANTED riders, DRAFT a boon at every stage break,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
5 hearts on the opening runs (3 later), 3 stars, a rank letter, a time medal, a live PB,
best score in localStorage, 5 rider outfits, 24 runs + endless LONG HAUL, level select,
`#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr` / `#draft` / `#dump`,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot` (steers), `mills` (rotors), `air` (hawks), an optional
`slick`, `ground`, `lip` (`groundAt(z,x)`) and `pal`. Pooled Points particles + rings,
pooled bullets/bombs/grenades, Web Audio sfx + wind bed + clacks + music, chase camera,
composer, `PALS[]`. World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player; shot.mjs
`auto:<ms>,<lvl>,<every>`. `rockTri(mat,tile,strata)` patches any MeshStandardMaterial with
a world-space triplanar noise + strata pass. Screen-left is +x, i.e. the SHADED wall.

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
- R23: THE DRAFT (a boon at every stage break), THE CANYON HAWK, THE WINDMILL CAR, runs 22-24.
- R24: THE RIDER REBUILT FROM ZERO (three value bands, one outline, no shoulder disk);
  difficulty curve rebuilt (5/5/4/3 hearts, longer warm-ups) — the bot FINISHED RUN 1 for
  the first time; the DRAFT got an 8 s clock and a light scrim; stage schedule as a fraction
  of the run; loot beam/halo/"$" legible; live PB chip; sound for the hawk and the windmill.

## ROUND 25 — THE PICTURE, AND A RIDER YOU CAN ACTUALLY SEE

### The 10 worst problems (shot.mjs, 13 screens, harsh review)
1. **THE RIDER WAS STILL A WHITE BARREL.** RAW CANVAS coat 0xe8d6b2 clipped to 255 under a
   2.3 sun; from the chase camera he was a featureless white canister with a red diagonal
   stripe. No arms, no leg stride, no waist. Every gameplay screenshot for 25 rounds.
2. **THE PICTURE WAS BLOWN OUT.** Sun 2.3 + fill 0.62 + rim 1.0 + fill2 0.85 + hemi 0.65 +
   exposure 1.06 + bloom 0.42@0.92: ~70 % of the frame sat in the top 20 % of the range and
   canyon, wagons and rider were the same cream.
3. **THE SHADED WALL WAS A BLACK HOLE.** The grade's last line MIXED 10 % near-black into
   the frame; after the (c-0.5)*1.20 punch the +x cliff rendered RGB(30,22,30) — a flat void
   with hard polygon edges eating a third of the picture.
4. **THE DUST CHASE WAS DEAD AND ADRENALINE WAS MEANINGLESS.** `gap` pinned at its 48 m
   ceiling within 3 s of every run and never moved again; ADR hit 1.00 at 6 s and stayed
   there unused for 35 s. Two whole systems were decoration.
5. **THE STRATA WERE MOULD.** `rockTri(...,0.20,1.0)` on the buttresses painted camouflage
   blotches; the shaded wall read as wet mud.
6. **THE FEED AND THE HINT FOUGHT.** Hint centred at bottom 82 (starts x=192), feed grew
   right from x=20 at bottom 96 — every long tutorial line sat on a fading pill.
7. **THE BRIGHT GREEN "SAFE LANE" STRIPS.** Round 9 "fixed" the green by making it olive;
   three glowing green dashes still sat on a rust deck reading as a rendering bug.
8. **THE DUST PUFF WAS NEAR-WHITE.** C3 (0xfff3d0) in the landing/jump bursts put a white
   cloud over the rider on the pale palettes — he vanished into his own puff.
9. **THE OLD RIDER BODY IS STILL IN THE FILE** (119 dead lines, `if(1)return`).
10. **THE SCORE PANEL IS A BIG EMPTY BOX** and none of the run-critical danger (the dust
    gap) is in it; the end panel also shows "<1s RUN" for an instant run.

### What I changed
1. **LIGHTING + GRADE PASS.** Totals down ~35 % (sun 2.3->1.62, rim 1.0->0.55, fill2
   0.85->0.60, exposure 1.06->0.94, bloom 0.42@0.92 -> 0.26@1.00) and the SHADED wall
   lifted instead (hemi 0.65->0.78 with a warmer ground colour, cool fill 0.62->0.95). The
   grade's black MIX is now a scoped ADDITIVE cool lift on the bottom of the range. The
   frame has three values again; the sunlit face is still the sunlit face. Biggest single
   win of the round.
2. **THE RIDER GOT A THIRD VALUE AND AN INTERNAL STRUCTURE.** New `M.leather`/`M.leather2`;
   the duster is a dust-tan 0xc7ae82 (in range, not paper); the torso is NARROWER and TALLER
   (0.255/0.325 vs 0.29/0.37); a dark shoulder yoke, a dark spine strap, a chest rig and a
   collar cut the light cylinder into a torso; the ARMS are now DARK LEATHER sleeves on a
   bent elbow, set OUTBOARD (+-0.335) and BEHIND the shoulder line, so from the chase camera
   they are two dark bars flanking the light torso. Stride amplitude 0.85->1.15, arm pump
   0.8->1.05 around a -0.30 base. **He reads as a gunslinger from behind at 8 m and still as
   a silhouette at 40 m.**
3. **THE DUST CHASE IS A REAL CLOCK.** The wall has its own speed just under a cruise
   (`dustChase = L.speed*1.055 + li*0.10`), so CRUISE loses ground (~-0.8 m/s), SPRINT gains
   (~+2.7) and BRAKE is punished (~-5); ceiling 42 m, inside the 13 m danger threshold. The
   bot's gap now oscillates 34-42 instead of pinning at 48.
4. **THE STRATA DOWN, THE SHADED ROCK UP**: `grock` strata 1.0->0.55, buttress value floor
   0.66->0.80 and the shade discount 0.84->0.92.
5. **FEED LIFTED** to bottom 132 with a 340 px max width, clear of the hint row.
6. **THE SAFE-LANE MARKER IS CHALK**, not glow: 0xd6c49a, no emissive.
7. **OCHRE DUST**: new C10/C11 replace C3 in the jump, landing, slide and hit bursts; the
   puffs are smaller and lower so they no longer hide the rider.
8. **119 dead lines deleted** (`buildPlayerLegacy`).

### Verified with shot.mjs (zero console errors on every single shot)
Menu; RIDE; W/A/D/SHIFT/S/SPACE/F/E/C in action; the draft; `#win`; `#lose`; and a
**full bot run of RUN 1 to the gate**: 814/820 m, 1 heart left, 9/8 loot, 7 K.O.s,
24 130 points, **60 fps throughout**, gap live at 34-42.

### Still weak — round 26 starts here (honest)
- **THE SHADED (+x) WALL IS STILL THE DARIEST THING IN FRAME.** It is no longer a black
  hole, but it is a big flat dark mass on the left third. Next round: bake a per-instance
  rim/AO term into `rockTri`, or move the sun further across the gorge so neither wall is
  in deep shade.
- **THE RIGHT-HAND CLIFF IS SMOOTH AT 20-60 m.** Large flat gradient areas with no rock
  detail — the triplanar tile is too coarse for that distance band. Needs a second, higher
  frequency layer that fades in with distance, or real geometry relief.
- **THE SCORE PANEL IS STILL A BIG EMPTY BOX.** Round 25 fixed the collision and the dust
  dynamics but did NOT redesign the panel or put the dust gap in it. `#dustbar` and
  `#dustChip` exist and now fire, but nobody sees them coming.
- **ADRENALINE IS STILL UNUSED BY EVERYBODY.** It fills to 1.00 in six seconds and stays
  there; nothing prompts you to spend it and the bot never does. Give it a cost, a
  requirement (e.g. only spendable above a combo), or make it auto-trigger on a near miss.
- **THE HAWK AND THE WINDMILL HAVE STILL NEVER BEEN SEEN ON CAMERA.** `#lvl23+wind` keeps
  landing on an empty deck. Add a `DBG.mk('wind')` that also freezes the rider 10 m out and
  lights the car, and the same for `hawk`, then LOOK.
- **LEVEL LENGTHS ARE STILL NOT MONOTONIC** (run 19 is 2900 m, run 20 is 2100 m) and 2.9 km
  is a ~2 minute run — the "one more try" loop is weaker on the late campaign.
- **NO UNLOCK IS TIED TO THE HEART TANK**, and the 5-heart opening runs may still be too
  easy now that the lighting shows you the deck better.
- **THE END PANEL SHOWS "<1s RUN"** for an instant run, and "REACHED THE GATE" is listed as
  an objective row on a LOSS.
- **BANDITS CARRY A WHITE BOX ON THEIR BACK** that reads as a bug at 15-30 m.
