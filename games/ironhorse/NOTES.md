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
(`groundAt(z,x)`) and `pal`. Pooled Points particles + rings, pooled bullets/bombs/
grenades, Web Audio sfx + wind bed + clacks + music, chase camera, composer, `PALS[]`.
World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player; shot.mjs `auto:<ms>,<lvl>,<every>`.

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
- R20: run rail rebuilt as brass instrumentation with true stage flags; banner ribbon; level
  select scrolls; results panel scrim; menu next-run hook; crate bands; abutments pushed back.

## ROUND 21 — BUGS, CONTROLS, CAMERA, FEEL

### The 10 problems I saw, and what I did about each
1. **A K.O. PAID NOTHING — THE CORE VERB WAS BROKEN.** `takedown()` computed the payout
   (`200/480/620 × combo`) and then threw it away: only `popText('BONK! +200')` ran. The
   screen literally said +200 while the score chip stayed at 0 for twenty rounds. Now every
   takedown (bandit, bull, ironclad plate, wanted) pays through `addScore`, so adrenaline
   doubling applies too. Shot-provable: score 0 → 380 after one punch.
2. **EVERY STEP THREW THE GORGE PAST THE FRAME.** The lens tracked the rider 94 % laterally
   and aimed 97 % with him, so at x = -2 the near cliff ate 40 % of the picture and the deck
   shrank to the right edge. The rider only ever moves inside a 4.7 m lane: the camera now
   keeps the DECK centred (0.45 follow, 0.62 aim, with real lag) and the rider swims inside
   the frame. Strafe now reads as weight instead of a sliding puzzle camera.
3. **THE FIRST 15 SECONDS WERE A FREE PASS.** Run 1 opened with 300 m of scrape zone. The
   mercy zone is 215 m (~10 s) on run 1 and shrinks faster everywhere else; loot is already
   on cars 1-3 and a bandit steps out of car 3, so there is something to grab and something
   to punch in the first three seconds.
4. **THE HUD WAS ELEVEN CHIPS AND HALF OF THEM SAID NOTHING.** "K.O. 0" sat in the corner
   for a minute; FLAWLESS was an eighth chip far from the +2500 it promises. K.O. now
   appears only after the first K.O., FLAWLESS moved onto the score console, WARM-UP is
   "SAFE 293 m" (what it actually means). Row A = hearts / loot / (K.O.) / (bounty),
   row B = ADR / (DYNO) / (SAFE).
5. **THE FEED PRINTED THE SAME PILL FOUR TIMES.** An adrenaline burst stacked "SMASH +140"
   three deep in the corner. Repeats of the newest line now merge into "x3" and the feed is
   capped at three live lines.
6. **BEING HIT IN THE MERCY ZONE PAID YOU +40 AND SHOUTED "SCRAPE!"** A penalty that handed
   out points, spammed every 1.1 s. It now costs the combo and says
   "SCRAPED — no heart lost (warm-up)" once every 2.2 s.
7. **THE PAUSE SCREEN WAS GOLD TYPE ON A CREAM SKY.** No plate at all. It carries a scrim,
   a brass button card and an "ESC / P RESUME · R RESTART" line now; the results panel got
   the same key hint.
8. **THE RESULT PANEL ERASED THE WORLD.** Its scrim was heavy enough that the canyon you had
   just ridden off disappeared behind black. Roughly halved.
9. **THE NEAR WALLS WERE FLAT MASSES AND THE NEAR SCREE WAS A SMOOTH PAINTED RAMP.** The
   scree ribbon ran `u = t*50` over 3350 m — one 20 m tile smeared across 67 m — and was a
   single quad per slice, so its silhouette was a straight line. It is now a 3-step broken
   ribbon at a ~13 m tile with per-slice jitter and terrace lips, and there is a new
   instanced layer of 340 angular rubble terraces at x = 10-18 m around DECK height (the
   first attempt was placed at `FLOOR`, i.e. 35 m under the lens, and invisible — noted for
   the next round: everything near-wall has to be placed against y = 0, not the canyon
   floor). One extra draw call; 58-60 fps held.
10. **THE OIL SLICK READ AS A CYAN PUDDLE — A RENDERING BUG.** `oilsheen` was metalness 0.9
    / roughness 0.06 with no environment, so it mirrored the sky. It is a dull wet film now.

### Verified with shot.mjs (zero console errors on every shot)
Menu, first 10 s of play with W/A/D/SPACE, a punch (score now moves), adrenaline burst,
wanted rider, a 45 s bot run of run 1 (dies at 535/820 m, 58-60 fps, 16 050 points — the
K.O. fix alone is worth ~8 000), the pause screen and the lose panel.

### Still weak (round 22 starts here)
- **THE RIDER IS STILL GETTING SHUNTED INTO SOMETHING EVERY 40 M IN THE OPENING.** Every
  play-through shot showed a warm-up scrape by 45 m even when he was dead centre with nothing
  in the lane. Something is calling `hurt()` that should not — a gust, a curb test or a
  car-end. Find the caller and fix the cause; the throttle in R21 only hides the spam.
- **THE BOT STILL DOES NOT FINISH RUN 1** (535/820 m). Nobody has watched a full run either.
  The ironclad and cattle car are still unplayed by a real player. This is the biggest hole.
- **STILL NO NEW VERB.** No mid-run decision beyond "dodge left or right". A boon draft at
  each STAGE break (+1 heart / double dyn / x2 loot value / faster adrenaline) is still the
  obvious missing system, and medals are still only shown, never spent.
- **THE CLIFF TEXTURE STILL READS AS WOOD IN THE LAST 20 M.** The near-right cliff face is a
  dark brown streaky mass that looks like timber boarding, not sandstone. The terraces help
  but the WALLTEX vertical columns are still the wrong read at close range.
- **PROPS PASS WITHIN A METRE OF THE LENS.** A crate at the deck edge can fill the bottom-
  right corner at the moment you jump it; the crane-over-tall-scenery pass does not cover
  near-edge props.
- **A BRIGHT BLOOMED BLOB ON THE DECK** (gold bar + halo + beam) still blows out to a pale
  rectangle at 15-25 m and pulls the eye off the hazards.
- **THE FEED AND THE WORLD POP-UPS ARE STILL TWO SYSTEMS** saying the same thing, and the
  "GO!" banner still lands over the sunlit vanishing point.
- **THE MID-DISTANCE STILL HAZES OUT** on the amber palettes (pal 3 / pal 9) — unchecked.
