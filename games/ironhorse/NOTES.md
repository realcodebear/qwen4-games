# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge
crates, steam vents and rolling drums, time the swinging wrecks, jump the gun-car burst,
keep moving over the rotten deck, punch or stomp bandits, **hunt the WANTED riders**,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
3 hearts (+whisky), 3 stars, a rank letter, a **time medal**, best score in localStorage,
**5 rider outfits unlocked by stars**, level select, `#all` / `#lvlN` / `#win` / `#lose` /
`#lvlN+kind` / `#lvlN+kindoffNN` / `#adr`, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, an optional `slick`, `ground` (trestle) and `lip` (torn
deck, x-aware — `groundAt(z,x)`). Pooled Points particles + rings, pooled bullets / bombs /
grenades, Web Audio sfx + wind bed + wheel clacks + a music bed, chase camera, composer.
Per-level `PALS[]` re-tints everything. `pickFoe(L)` reads a level's cumulative `foes`.
World spans Z0=-300..Z1=3050. Debug: `DBG.wanted(off)` jumps to the next wanted rider,
`DBG.kw()` kills it.

## OLD ROUNDS (compressed)
- R1 camera re-centred; NaN vx; rearGap; curb; underframes; speed streaks; telegraph; pause;
  jump buffer, coyote, squash/stretch.
- R2 art pass: canyon ribbon, river, sky dome, palettes, 2048 shadows, bloom+grade, rebuilt
  characters, plank/rock/wall textures.
- R3 content: coal/oil/drum/box/trestle cars, SHARPSHOOTER, whiskey+dyno, 6 runs, endless
  LONG HAUL, 5 palettes, level-select tips.
- R4 HURDLE/STACK/STEAM VENT, NEAR MISS + AIR risk engine with bullet-time, live star gates,
  FLAWLESS +2500, clack + boot audio, dithered grade.
- R5 legibility: wall tint, halo pull-back, hazard density, pop-up anchors, clack-sequenced
  music, star curve, menu framing.
- R6 dust-chase sign fixed, slide rebuilt, camera rig rewritten, jump juice, oil slick
  rework, scripted opening cars, HUD star pips + goal bar.
- R7 art direction: WALLX 64 -> 31, cap-rock terraces, sandstone texture, split-tone grade,
  rim flicker, level select.
- R8 content: THE TORN DECK, THE SWINGING WRECK, THE BULL, THE THROWER, endless WAVES,
  camera crane over tall props, results crane.
- R9 WARM-UP ZONE, FOUR STAGES per run, RANK + scorecard, combo milestones, poles as masts,
  `recoverFall()`, rider banks/lags, danger thump audio.
- R10 wall UV retiled, gorge relit, scorecard count-up, start screen rebuilt, menu camera,
  level select fits 720p.
- R11 fog, vertical rock staining, camera pulled back, dust rooster tail at the start,
  pop-up cap, ladder fixed.
- R12 SHADOWS FIXED (`sc.updateProjectionMatrix()`), plank deck texture + grime, palette
  separation, PMREM env for metals, cliff rewrite, dust motes + light shafts, brass HUD.
- R13 ADRENALINE (meter, +34 % pace, double score, smash through hazards), THE GUN CAR
  (spin-up telegraph + burst), THE ROTTEN DECK (slabs shiver then drop), 3 new runs
  (17-19), cliff vertex-colour fix, medal-card scorecard, warm-up on every run, camera
  crane over tall props, loot bag rebuilt as a lathed sack.

## ROUND 14 — DEPTH: THE BOUNTY BOARD, MEDALS, OUTFITS

### The 10 worst problems, as seen in the screenshots
1. **THE HERO'S DUSTER WAS A BUG.** `M` declared `coat` and `skin` TWICE; the later pair
   (`0x2a2028`, near-black) silently won. For thirteen rounds the "bone-white duster that
   pops off the rust deck" rendered as a black jacket over a cream skirt — the rider read
   as a barrel in a petticoat in every single screenshot.
2. **NOTHING TO CHASE.** 19 runs, one verb set, and bandits were road-blocking scenery you
   punched by accident. Nothing in the game ever asked you to *want* a fight.
3. **NO REWARD STRUCTURE BEYOND A STAR.** Finishing banked a star and a number. No time,
   no medal, no unlock, nothing to beat on the next attempt — no "one more try".
4. **POP-UPS PILED UP THE MIDDLE OF THE SCREEN.** "PRESS C — BLUR / ADRENALINE READY /
   WARM-UP / SCRAPE! +40" stacked in one column over the deck, and the wave banner landed
   in the same band.
5. **THE COMBO WAS A NUMBER.** "COMBO x1 (2)" — no name, no colour, no sense of arrival.
6. **THE WANTED/BOUNTY IDEA HAD NO TELEGRAPH AT ALL** (first pass): the poster was 40 px at
   30 m and nothing marked him down the deck.
7. **THE BOUNTY BANNER WAS EATEN BY THE ADRENALINE BANNER** — the payout wrote its banner
   and then `adrAdd()` immediately overwrote it with "ADRENALINE READY".
8. **THE SCORECARD NEVER MENTIONED THE NEW GOAL**, and the results screen gave no idea what
   to do differently next run.
9. **THE LEVEL CARDS GREW A WRAPPED EXTRA LINE** when the wanted count was added to the
   star line — the grid overflowed and pushed BACK off the 720p screen.
10. **THE MENU NEVER TAUGHT THE NEW MECHANIC** — the "HOW A RUN GOES" list was 13 rounds
    out of date and said nothing about bounty, medals or outfits.

### What changed
- **WANTED RIDERS (the round's mechanic).** Every run hides 2-3 marked outlaws, spaced
  through the consist. He wears a drawn WANTED poster, a gold hat band, gold shoulder
  plates, a breathing gold halo and a faint gold shaft, charges 30 % faster than his
  friends, and pays **1500 x combo + a third of your adrenaline**. Clearing the board pays
  +2500 and a banner. HUD chip, scorecard row, level-card count, menu line and the
  "what to do next run" strip all track it. This is the first thing in the game that makes
  you steer *toward* danger on purpose.
- **THE MATERIAL BUG IS FIXED** and the rider is a cream duster again.
- **RIDER OUTFITS (unlockables).** Five coats (RAW CANVAS / MIDNIGHT / BLOOD SILK / SILVER
  SAGE / GOLD RAIL) unlock at 0 / 9 / 21 / 36 / 54 campaign stars, are picked from a
  swatch row on the menu, recolor coat, hat and sash live, and are saved.
- **TIME MEDALS.** Every run has a par time from its own length and pace; finishing pays
  GOLD / SILVER / BRONZE, keeps a best time per run, shows "NEW BEST", and prints the medal
  on the level card next to the best score.
- **POP-UPS FAN OUT.** A fixed 3-slot arc (left / centre-high / right) under a reserved
  banner band, so three pills and the banner can never share pixels.
- **NAMED COMBO TIERS** — SWELL / HARD RIDING / IRON NERVE / LEGEND, each with its own
  colour, shown from x2 up.
- **POLISH ON THE PAYOUT**: hit-stop 0.13 s + bullet-time on a wanted kill, gold shower,
  double ring, gold flash, and the adrenaline top-up is applied *before* the banner so the
  bounty is the thing left on screen.
- **DEBUG.** `DBG.wanted(off)`, `DBG.kw()`.

### Verified with shot.mjs
Zero console errors on: the menu (new skin row), `#all` level select (wanted counts, medal
line, BACK back on screen), run 1 played (sprint/strafe/jump/punch), `DBG.wanted` +
`DBG.kw` (poster at 30 m, payout, banner, chip 1/2), `#win` (GOLD TIME + NEW BEST),
`#lose` (WANTED objective row + "hunt the 3 WANTED riders left"), `#lvl19` played into a
loss. 22 screenshots read.

### Still weak (round 15 starts here)
- **NOBODY HAS PLAYED A FULL RUN.** The bounty spacing is arithmetic, not tuned: on run 1
  the first wanted lands on the 3rd bandit car and the second may never appear before the
  gate on a short run. Check `S.bountyPlaced` vs `S.bountyN` at the finish line.
- **THE WANTED RIDER DOES NOT PAY VISIBLY ENOUGH.** No coins fly, no loot bag drops, and a
  player who does not read the chip may never notice the chip at all. He should drop a bag
  and a whisky, and the HUD chip should flash when one is within 40 m.
- **THE FAR THIRD OF THE FRAME IS STILL A WHITE HAZE.** Thirteen rounds of "the vanishing
  point is empty" — no mid-distance layer between the train and the fog. This is the
  biggest remaining art problem and it has never actually been attacked.
- **THE CLIFFS STILL READ AS BRUSHED VENEER.** R13 and R14 both looked at the wrong layer;
  the near wall is a flat, smooth, vertically-streaked plane 25 m from the lens.
- **THE RIDER IS STILL A BLOB FROM BEHIND.** The duster bug is fixed but the hat brim hides
  the head, there is no coat-tail motion, and the run cycle is stiff.
- **NO TOUCH OR GAMEPAD INPUT.**
- **PERF STILL UNMEASURED** after the shadow map, env map, motes, shafts, gun cars, rot
  decks and now sprite tags/beams per wanted rider. Call `DBG.stats()`.
- **MEDALS ARE ONLY SHOWN, NEVER SPENT.** Nothing to buy with them; outfits are the only
  sink and they are all cosmetic.
