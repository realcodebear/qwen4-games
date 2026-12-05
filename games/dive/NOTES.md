# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (BULLSEYE = dead centre = 3x, PERFECT = 2x, 5 perfect in a row = free OVERDRIVE),
BURN the jet pack for 2x points, ride AIR DASH pads, grab coins, dodge crows / storms / whirlwinds /
drones / lasers / SLAM GATES, pop the chute, stick the bullseye on the beacon pad.
16 drops + SKY RUN + CHAIN. 6 BIOMES. Every drop also carries 2-3 live BONUS OBJECTIVES.
1-3 stars + S/A/B/C rank + GOLD/SILVER/BRONZE medal, 4 suits, endless top-3 leaderboard,
`#all` unlocks all (`#slam` also forces shutter gates).

## Round 15 — focus was FULL PLAYTHROUGH POLISH. Two real bugs, the finale rig, and the reward math.

### The 10 worst things I could see this round (11 screenshots, menu -> drop 1 -> landing -> card)
1. **THE OVERDRIVE TIMER NEVER TICKED.** `updHUD` cached the combo chip on the PIP string, and the
   pips are empty while an OVERDRIVE / AIR DASH is running — so the chip was painted once at
   `6.0s` and then frozen. Every single review frame of the whole 52-second run read
   "OVERDRIVE ×2 6.0s". The AIR DASH timer had the identical bug.
2. **"BULLSEYE! +6,000 ×8" WAS HALF-INVISIBLE.** There were two `.float` rules in the CSS; the
   second (later, winning) one threw away the round-10 dark plate and left bare `#e0a300` text over
   a bright sky and `#ffd166` over sunlit grass. Unreadable in 4 of 11 frames.
3. **THE FINALE FRAMING WAS A ROLLERCOASTER.** `aimY = py*(1-lowK*.66)` sank the look point by a
   FRACTION OF THE ALTITUDE: at 150 m that is 50 m under the hero (him jammed against the top HUD
   chips), at 10 m it is 3 m (him at the bottom edge). The last ten seconds of every drop had no
   stable subject.
4. **THE TOUCHDOWN READOUT SAT ON THE LANDING PAD.** `#landChip` was bottom-centre — exactly where
   the pad, the reticle and the bullseye are for the last eight seconds. It hid the target.
5. **"LANDED!" AND ITS SUBTITLE COLLIDED.** `#banner small` was `inline-block` on the same line as
   a 56 px headline: the landing frame read "LANDED!+600 landing · +691 time bonus" as one smear.
6. **THE RANK IGNORED EVERYTHING BUT THE STAR COUNT.** Stars only count gates, and `grade()` was a
   pure function of stars — so a run scoring 156,941 against a 74,800 gold, GOLD medal, 4/4
   bullseyes, both objectives and no damage graded **"B"**. The card said GOLD, the rank said B.
7. **TWO CONTRADICTORY GATE COUNTERS ON SCREEN.** "GATES THREADED 4/34" (top-left chip) and
   "GATES 4/22" (objective pill) — same word, same moment, different denominators.
8. **THE MENU KEY ART WAS A 120 px STRIPE.** The first thing a player sees was a thin band of
   scribbles at the top of a 600 px card; the kid in it was 20 px tall.
9. **THE CLOSE GROUND IS STILL ROUND-12 WEAK.** Conifers are single cones, barns are red specks,
   and the field texture shows fine diagonal moire once you are under 150 m.
10. **THE SKY HAS A GREY LENS-SHAPED SMEAR** (visible at 392 m over Summer Vale) — a hazard cloud
   billboard reading as a rendering artefact rather than a cloud.

### What I changed
- **OVERDRIVE / AIR DASH TIMER FIXED.** The chip cache key now carries the number that is actually
  on the screen (`'o'+over.toFixed(1)` / `'d'+dash.toFixed(1)`), so the countdown ticks and the
  chip repaints when it changes state.
- **EVERY FLOAT IS AN INSTRUMENT PLATE AGAIN.** White type on a smoked navy plate with the accent
  colour on the 2 px rim (the accent used to be the type colour). `floatText` also measures the
  string and clamps by half the plate width, so a long float can no longer hang off the edge.
- **FINALE RIG: the sink is now `clamp(py*.45, 0, 36)`** — a capped fraction of the altitude. It
  still pulls the pad up into the bottom of the shot (that was the round-12 fix and it is kept)
  but it can no longer scale with altitude without limit, so the hero holds a steady place in
  frame from 200 m to the grass. The pad lean went .78 -> .72.
- **THE TOUCHDOWN CHIP MOVED** to bottom-left, stacked above the combo chip, out of the landing
  reticle's way. It now reads "5.1s · 41 m / OFF THE PAD · SHIFT FLARES · WIND → 1.0" in a clear
  corner while the pad and the bullseye are unobstructed.
- **THE BANNER SUBTITLE IS A BLOCK** on its own centred line under the headline.
- **THE RANK READS THE WHOLE RUN.** `grade(stars,pct,hearts,score,par,objDone,objN)` scores
  stars (x2) + gate % + score-against-gold + no-damage + objectives landed; S >= 10, A >= 7.5,
  B >= 4.5. The same run that graded B now grades A, and a 3-star gold run still grades S.
- **THE GATE OBJECTIVE IS LABELED "GOAL"** so "GOAL 4/22" no longer fights "GATES THREADED 4/34".
- **THE MENU KEY ART IS 640x168** with a border and the drawing scaled into the old 560x120 space,
  so it reads as a picture of the game instead of a banner.

### Still weak (start the next round here)
- **THE FINALE IS STILL A COMPROMISE, NOT A FIX.** At 50 m altitude with the pad 40 m away the two
  cannot both sit comfortably in a 49-degree lens: aiming at the pad throws the hero off the top,
  framing the hero puts the pad 60 px under the bottom edge. Round 15 chose "hero steady, pad
  marked by the cyan chevron". A real fix is a scripted finale camera (orbit as you cross 120 m)
  or making the chute descent start higher / slower so the pad is in shot for longer.
- **THE MENU BACKDROP IS DUSK, THE GAME IS DAY.** The low orbit behind the card looks like night;
  nothing ties the card to the world you are about to fall through.
- **THE GREY SKY SMEAR (problem 10) IS UNFIXED** — I ran out of time identifying the mesh.
- **THE CLOSE GROUND PROPS ARE UNTOUCHED** (problem 9): conifers, barns, moire.
- **THE FAIL SIDE IS STILL BARELY TESTED.** Every verification run this round WON drop 1. The miss
  budget, CRASHED, CHAIN BROKEN and MISSED THE PAD panels have not been seen in two rounds.
- **CHAIN AND SKY RUN HAVE NEVER BEEN SEEN END TO END** with the new rank / float / chip code.
- **OBJECTIVE THRESHOLDS ARE STILL GUESSES** (formulas, never measured).
- **NO AUDIO VERIFICATION AT ALL** (15 rounds; headless Chrome cannot hear it).
- **NO TOUCH TESTING**, no narrow-viewport pass.
- **THE FORMATION NAME IS STILL NEVER SHOWN**, so an unexpected CLUSTER can read as unfair.
- **THE LEVEL CARDS MOVED DOWN** when the menu art grew; nothing is broken, but any test that
  clicks hard-coded level-card coordinates needs `#lvcards .lv` nth-child instead.

Old rounds, still true: `shock()` is camera-facing and must NOT be used for anything on the ground
(use `dustRing`); the menu backdrop is a low orbit looking up the column; the OFF-LINE warning must
stay driven by the aim point and must not fire before the 1.6 s grace; bloom is wired up but
deliberately OFF (white smear); keep `window.__dbg()` (the follow bot needs `nscr`, `pad`, `chute`,
`ended`); there are two `.float` CSS rules and the SECOND one wins — edit that one.
