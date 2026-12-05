# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks, jump the gun-car burst, punch or stomp
bandits, **hunt the WANTED riders**, spend ADRENALINE, hit the loot quota, beat the three
score gates, reach the green gate. 3 hearts (+whisky), 3 stars, a rank letter, a time
medal, best score in localStorage, 5 rider outfits unlocked by stars, level select,
`#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr`, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, an optional `slick`, `ground` and `lip` (`groundAt(z,x)`).
Pooled Points particles + rings, pooled bullets/bombs/grenades, Web Audio sfx + wind bed +
wheel clacks + music bed, chase camera, composer, per-level `PALS[]`. World spans
Z0=-300..Z1=3050 and the **whole gorge is STATIC in world space** (walls + the new detail
meshes), so it costs nothing per frame. `DBG.auto(on,level)` is a real bot player.

## OLD ROUNDS (compressed)
- R1-R5: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, SHARPSHOOTER,
  6 runs, endless LONG HAUL; HURDLE/STACK/VENT, NEAR MISS + bullet-time, live star gates.
- R6-R9: legibility, dust-chase sign, slide, camera rig; art direction, WALLX 31, level
  select; TORN DECK, SWINGING WRECK, BULL, THROWER, endless WAVES, results crane;
  WARM-UP ZONE, four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, pop-up cap; wall UV retile, cliff vertex-colour fix;
  SHADOWS FIXED, plank deck, PMREM env, motes + light shafts, brass HUD.
- R13: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, 3 new runs (17-19), medal scorecard.
- R14: WANTED RIDERS (bounty board), outfit unlocks, time medals, pop-up fan-out,
  named combo tiers, bounty payout polish.

## ROUND 15 — FULL PLAYTHROUGH POLISH

### The 10 worst problems, as seen in the screenshots
1. **THE GORGE HAD NO MID-DISTANCE LAYER, THIRTEEN ROUNDS RUNNING.** Two smooth planes,
   one milky void. Nothing between the deck and the fog, and no silhouette against the sky.
2. **THE FIRST FIVE RUNS WERE 20-40 SECONDS LONG.** The bot finished run 1 in 21 s: four
   stages, two wanted riders and three score gates inside half a minute. Not a level.
3. **THE WANTED BOARD COULD NEVER BE CLEARED.** Bounty riders were placed by "every
   bNext-th bandit car" with bSpacing derived from bandit-car count, so on a short run the
   2nd and 3rd fell past the finish line. `bountyPlaced` never reached `bountyN`.
4. **THE RIDER WAS A WHITE BLOB.** Coat, sleeves and shoulders were all the same bone
   white, seen from behind for the entire game: one paper bag with a hat on.
5. **A BOUNTY YOU COULD NOT SEE.** Killing a wanted rider wrote "1/2" into a corner chip
   and that was the whole payout. No sack, no bottle, nothing to walk into.
6. **THE MENU PUT THE RIDER AND A BANDIT BEHIND RIDE / LEVELS AND THE OUTFIT SWATCHES.**
   The swatch chips were unreadable against the sunlit deck.
7. **PERF WAS NEVER ACTUALLY MEASURED.** `DBG.stats()` counted `renderer.render` calls, so
   it reported "fps 960" — six draws per frame. Nobody knew if the game held 60.
8. **NOBODY COULD PLAY A FULL RUN**, because there was no way to drive the rider: every
   claim in NOTES about pacing was unverified arithmetic.
9. **LOOT WAS DECORATIVE.** Run 1's quota was 5 and the bot collected 15 — the scorecard
   printed "LOOT 15/5", which reads as a bug.
10. **THE CRASH/SCRAPE AND HURT FEEDBACK AT THE DECK EDGE WAS INVISIBLE** — the rider was
    pinned against the curb losing score with no tell.

### What changed
- **THE GORGE GOT THREE MISSING LAYERS, all static InstancedMeshes** (`buildGorgeDetail`):
  overlapping buttress masses bedded into both cliff faces, rim spires + near buttes
  standing above the cliff line and hazed, and a **natural rock bridge** spanning the gorge
  every ~330 m with abutments so it reads as anchored. Two failed passes are documented in
  the code: a lone slab on a 40 m cliff is a cardboard box whatever colour you give it —
  they only read as terrain once they OVERLAP into a continuous terrace, and once the
  stretched rock tile was dropped in favour of flat shading + per-instance value AND hue.
- **THE OPENING FIVE RUNS ARE 45-80 s** (520/700/900/1000/1120 m -> 820/1000/1250/1450/
  1600 m) with loot quotas raised to match, and the warm-up zone scaled with them.
- **WANTED RIDERS ARE PLACED BY FRACTION OF DISTANCE** (0.26 / 0.51 / 0.76 of the run),
  stamped onto whichever wagon is there. Every run now pays its full board — verified by
  the bot on runs 1 and 10.
- **THE RIDER WAS REBUILT FOR VALUE SEPARATION**, not new geometry: dark leather vest and
  spine seam over the back, dark cuffs + bare forearms + gloves, a shadow disc under the
  hat brim, and two coat tails that trail and flap with speed and air.
- **A BOUNTY YOU CAN WALK INTO**: the wanted rider drops his loot sack, a whisky and three
  gold bars exactly where he falls; the HUD chip flashes for 2 s on a payout and glows +
  pulses whenever a WANTED rider is within 45 m.
- **`window.DBG.auto(on,level)` + `DBG.st()`** — a bot that reads hazards, gaps, bandits,
  wanted riders, items and the adrenaline meter and actually plays. `auto:<ms>,<lvl>,<every>`
  in shot.mjs walks a whole consist and shoots along the way. This is how every claim above
  was checked.
- **REAL FPS** (rAF counter, not render calls): the game holds **60 fps** on run 10 with the
  new geometry.
- **MENU REFRAMED**: the lens is higher and the rider now stands clear in the lower third
  below the buttons, and the scrim darkens everything below the fold so the swatch row and
  the campaign line are readable on any palette.

### Verified with shot.mjs (30+ screenshots, zero console errors everywhere)
Menu, level select, pause, run 1 played by the bot to a LOSS and to a WIN, run 10 (night,
sharpshooters) played by the bot, `DBG.wanted()` + payout drops, HUD chip flash, menu /
lose / win / restart / back-to-menu flow.

### Still weak (round 16 starts here)
- **THE BOT DIES ON RUN 1 AT ~630 m.** It is a dumb bot, but it is also the only evidence
  about difficulty: 500 m of non-warm-up deck at 18.5 m/s may still be too much for a
  first-timer. Nobody has tuned the early curve against a competent player.
- **THE NEAR WALL IS STILL THE BIGGEST THING IN FRAME.** The bridge/buttes/buttress work
  fixed the far third; the 25 m wall on the right is still a large smooth plane. It needs
  near-field relief (or the walls need to open up) — this is the remaining art problem.
- **THE DECK STILL READS AS A BOARDWALK**, not a freight train: no wheels, bogies or
  coupling visible between cars from the play camera.
- **NO TOUCH OR GAMEPAD INPUT** (still true since round 1).
- **MEDALS ARE STILL ONLY SHOWN, NEVER SPENT.** Outfits are the only sink.
- **THE SCORECARD STILL PRINTS "LOOT 16/8"** — the quota is a floor, not a target, and the
  row reads as a bug. Either cap the display or make the quota the real goal.
- **THE RESULTS CRANE FRAMES EMPTY CANYON** — the new bridge helps, but the panel backdrop
  is often two blank walls.
