# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks, jump the gun-car burst, punch or stomp
bandits, BOLT loose longhorns over the side, STOMP the ironclads, hunt the WANTED riders,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
3 hearts, 3 stars, a rank letter, a time medal, best score in localStorage, 5 rider
outfits, 21 runs + endless LONG HAUL, level select, `#all` / `#lvlN` / `#win` / `#lose` /
`#lvlN+kind` / `#adr`, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `crit` (steers), an optional `slick`, `ground`, `lip`
(`groundAt(z,x)`) and `pal` (a run may name its own palette). Pooled Points particles +
rings, pooled bullets/bombs/grenades, Web Audio sfx + wind bed + wheel clacks + music bed,
chase camera, composer, per-level `PALS[]`. World spans Z0=-300..Z1=3050. `DBG.auto(on,
level)` is a real bot player; `auto:<ms>,<lvl>,<every>` in shot.mjs walks a consist.
`DBG.mk(kind)` builds one wagon of any kind right in front of the lens (test aid).

## OLD ROUNDS (compressed)
- R1-R5: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, SHARPSHOOTER,
  6 runs, endless LONG HAUL; HURDLE/STACK/VENT, NEAR MISS + bullet-time, live star gates.
- R6-R9: legibility, dust-chase sign, slide, camera rig; art direction, WALLX 31, level
  select; TORN DECK, SWINGING WRECK, BULL, THROWER, endless WAVES, results crane;
  WARM-UP ZONE, four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, pop-up cap; wall UV retile, cliff vertex-colour fix;
  SHADOWS FIXED, plank deck, PMREM env, motes + light shafts, brass HUD.
- R13: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, 3 new runs (17-19), medal scorecard.
- R14: WANTED RIDERS (bounty board), outfit unlocks, time medals, named combo tiers.
- R15: gorge mid-distance layer, opening runs lengthened, distance-spaced bounty riders,
  `DBG.auto` bot, real fps counter, menu reframed.
- R16: gamepad + touch input, wider run rail with stage ticks, single banner queue.
- R17: ART/LIGHTING PASS — metric rock tiles, fbm grain, sun-dominant lighting, dust fog,
  the rider's back restored, speed lines below the lens, two-instrument HUD, real screens.
- R18: THE CATTLE CAR (steers that paw then CHARGE; BOLT / BULL-DOGGE), THE IRONCLAD
  (a punch rings off; stomp or dynamite only), runs 20-21, `pal:` override, bandit value
  separation, banner ribbon.

## ROUND 19 — THE TRAIN, THE RIDER AND THE TONE

### The 10 problems I saw, and what I did about each
1. **THE CAMERA HID THE OBSTACLES.** At 5.45 m back / 3.12 m high / aim 18 m ahead the
   rider covered the entire lane in front of him; the first obstacle was invisible behind
   his own coat until it was ~8 m away. The lens is now 6.75 m back, 3.58 m high, aimed
   23 m down the deck. 45 m of deck is readable and the rider is a silhouette in the lower
   third instead of a wall in the middle. This is the single best change of the round.
2. **THE TRAIN STILL READ AS ONE BOARDWALK (round 12 complaint, never actually fixed).**
   There have always been 2.6 m gaps between wagons, but from this camera a dark plank 0.3 m
   under a sunlit deck is invisible. Every wagon now has a BLACK VOID in the gap, heavy iron
   end sills standing proud at both ends, a lit trim edge on each sill, a hazard chevron pair
   in the corners, a pale painted END MARKING band, and a narrower gangway that drops below
   the sills. The consist now has a visible rhythm — you can count the cars.
3. **THE RIDER WAS A WHITE CROSS.** R17's "thin dark accents" left a dark YOKE across the
   shoulders and a dark SPINE SEAM down the back; from the chase camera they lined up into a
   black cross painted on a paper bag. Both are gone. He now wears a CRIMSON SHOULDER CAPE
   with a dark hem and a knot — one big colour block that reads as a person at 40 m on any
   palette — plus thin piping instead of solid bars. The first draft of the cape swallowed
   his whole armature; the arm pivots moved out to +/-0.44 and down to 1.34.
4. **THE WHOLE PICTURE WAS ONE CREAM COLOUR.** Nineteen rounds of sandstone grading put every
   wall, every wagon and the rider inside the same 20 % of the tonal range. The grade now has
   a highlight SHOULDER that rolls the top off instead of clipping to white, contrast 1.20,
   and a lifted-black floor. The canyon has dark walls and lit faces again and the frame
   reads in three values at any distance. Verified on run 1 AND run 17.
5. **THE LOOT SACK WAS A PALE BALLOON** (R13 and R18 complaints). 0xd9b070 canvas blew out to
   featureless cream at 30 m. It is now dark burlap 0x8f6531 with a hard BackSide outline
   shell and a gold "$" stencilled on both faces the camera sees.
6. **THE NEW CONTENT WAS SILENT** (R18 carry-over). Added `low` (a distorted steer bellow),
   `paw`, `bolt`, `clang` (four inharmonic partials + metallic transient), `plate`. Wired:
   paw on the telegraph, low on the charge and on BOLTED, clang when a fist rings off an
   IRONCLAD, plate on PLATE DOWN.
7. **A COMBO CHIMED THE SAME TWO NOTES SIXTY TIMES A RUN.** Loot now uses `lootC`, pitched
   by the current combo, so a hot streak audibly climbs.
8. **THE DIFFICULTY CURVE ONLY EXISTED BETWEEN LEVELS, NEVER INSIDE ONE.** Every run was the
   same density from metre 1 to the gate, so the last 500 m felt like the first. Open wagons
   now scale their hazard count on a curve driven by progress THROUGH the run (`prog`),
   capped at 3, so the deck genuinely tightens as the gate comes into view.
9. **THE ARMS AND THE HAT FIGHTED THE CAPE.** Fixed by the cape radii (0.33 -> 0.47, height
   0.28) and the arm repositioning above; the brim and both arms are clear.
10. **NOTHING WAS VERIFIED ON A LATE RUN.** Re-shot run 1 with the bot end to end (60 fps,
    zero console errors), run 17 with `#all`, and the menu and the results panel.

### Verified with shot.mjs (12 screenshots this round, zero console errors everywhere)
Framing before/after, the car-end rhythm at 150 m, the rider up close, run 1 played by the
bot past 500 m at 60 fps, run 17 in the new grade, the menu, the results panel.

### Still weak (round 20 starts here)
- **NO NEW VERB IN TWO ROUNDS.** R19 was a legibility/feel round. The game still has no
  mid-run DECISION beyond "dodge left or right" — no risk/reward choice, no build, no
  reason to prefer one line down the deck to another. A boon draft at each STAGE break
  (+1 heart / double dyn / x2 loot value / faster adrenaline) is the obvious next system.
- **MEDALS ARE STILL ONLY SHOWN, NEVER SPENT.** Outfits are the only star sink.
- **NO REPLAY HOOK AT ALL.** Best score is stored but nothing in the run acknowledges it.
  A ghost lane from your best run, or a "BEAT YOUR BEST" line at the start, would give the
  21 runs a reason to be played twice.
- **THE NEAR-LEFT WALL IS STILL A SMOOTH MASS** and the rock bridge is still a flat slab.
  The new grade helps them but they are unchanged geometry.
- **THE STEERS ARE STILL SMALL IN FRAME** at 50 m. The charge now has a bellow, which is
  half the fix; the silhouette still needs work.
- **THE BOT DIES AROUND 500 m ON RUN 1** (crates and pipes). The difficulty curve has now
  been tuned against the bot twice and it still cannot finish a short run — the mid-run
  ramp I added this round makes that harder still, and nobody has checked it by hand.
- **THE IRONCLAD AND THE CATTLE CAR ARE STILL UNPLAYED BY A HUMAN.** Both now have sound
  and neither has been through a full run under a real player.
- **THE MID-DISTANCE STILL HAZES OUT** on the amber palettes (pal 3 / pal 9). Unchecked
  this round — the grade change may have made it worse on those two.
