# Kaiju! Toy City Rampage — marathon 21 (round 21)

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 19 levels, 3 skies,
civilians, war blimps, barrage zones, worms + the SUBTERRA TITAN boss, MUTATORS, 4 skins, 3 difficulties,
RANKS + endless medals, stars + best scores, `#all` unlocks everything, `#lv7` boots level 7,
`#endless` boots ENDLESS RAMPAGE.

## Rounds 1-20 (kept, summarised — read older entries in git history)
- **R1-R3** camera solver + camera-relative WASD, jump/slam, monster rig, trample/topple/rubble,
  HUD chips + minimap + threat arrows, pause; art direction; ATOMIC BREATH, ROAR, artillery silos,
  MECHA-GORILLA boss, night sky, persistent rubble, level select.
- **R4-R6** BONUS GOAL system, TRAMPLE RUSH dash, bloom, killable gunships, adaptive score, slow-mo,
  line-of-sight camera solver, local minimap, stars + end panels, objective arrows.
- **R7-R9** film grade, city BOWL, menu diorama, sphere-swept tail, HUNTER DRONES, levels 12-13,
  mech OVERDRIVE, facade variation, RAMPAGE meter + KAIJU FURY, three-wave army, difficulty, audio.
- **R10-R11** game feel: camera lead, `lensPart` (towers sink out of the way), neck + tail, breath
  rebuilt, FURY identity, RUSH wake, SLAM crater, RAMPAGE BEACON.
- **R12-R14** street-level chase framing, 170-citizen panic system, WAR BLIMP, barrage zones,
  cities 14-16, ENDLESS RAMPAGE + wave director, `DBG` hooks.
- **R15-R16** HUD slimming, 5-column level select, hint pill, fixed floating meshes, one spring arm.
- **R17** art direction: per-sky PALETTES, neutral glass ramp, rim/back light, scale-pattern hide,
  unlit clouds, instrument-frame minimap.
- **R18** SUBTERRA WORMS, the SUBTERRA TITAN, cities 17-19, paved spawn plaza, hazard barrage zones.
- **R19** MUTATORS, breath starts at 34%, HERO LIGHT, ROAR as a physical event, CRITICAL HEALTH.
- **R20** chase camera re-graded around the head, enforced flank bias, lead collapse, END POSES,
  per-sky hero light, floater de-noise, RANKS + MEDALS, readable skin cards, `#msg` plates.

## Round 21 (this round) — GAME FEEL: THE CITY STOPS EATING THE CAMERA
### The 10 worst problems I saw (measured, from shots + DBG probes)
1. **The camera craned into a bird's eye every time a tower blocked the flank.** A 40 s autopilot
   logged `camY 17.9 / 32.8 / 19.2 / 24.3` — a 15 m vertical bounce, second to second. The solver
   gave up after five dolly steps and reached for a 3-9 m crane, and the wall-hug repair then added
   another +20 m. On night level 7 the first four seconds of the level were a top-down view of the
   back of the skull.
2. **You never saw the monster's face while playing.** Measured `orb - P.yaw` = 113-238 deg at
   random: the bias (1.05 rad) was being eaten by the solver's +-0.42 angle nudges and the harmonic
   wobble, so the arm landed anywhere from dead-behind to broadside. Every run was the tail end of
   a green box.
3. **The forward LEAD threw the kaiju into the corner of the frame.** `5 + spd*0.5` = up to 18 m of
   lead on a 46 m arm — the monster sat in the bottom-left with 2/3 of the screen empty city.
4. **The ROAR was a text label.** All 60 dust particles spawned at the kaiju's own centre, i.e.
   *inside its torso*; the three shockwave rings are ADDITIVE and additive-on-a-bright-daytime-street
   is invisible. Verified in a shot 200 ms after the press: nothing but "ROAR!".
5. **The SLAM looked like dropping a box.** Same bug — grit spawned under the belly, rings additive.
   No screen feedback at all for the heaviest action in the game.
6. **The night cities grew a blown-out BEIGE slab.** The R20 hero light was 60 cd, decay 1.1,
   radius 115 m — it lit every tower within 40 m of the monster as hard as the monster. A building
   8 m from the lens filled a third of the frame with flat orange.
7. **You could die in five seconds with no warning.** Level 7, standing still, no input: 100 -> 0 hp
   in under 5 s. A shell + a missile + a gunship burst all landed on the same frame; there were no
   i-frames, no spawn grace and no indication of where the damage came from.
8. **The loss card framed the hero behind the panel.** At R=68 the collapsed heap sat under the
   card's right edge, head clipped, lit like midnight. You could not see what you had lost.
9. **The win card showed a flat standing pose** (R20's "victory roar" never resolved to a readable
   shape) and the whole card was too dark to read the monster at all.
10. **Pressing E at 20% rage did absolutely nothing** — no sound, no message, no reason.

### What changed
- **CAMERA SOLVER: height is expensive, distance is cheap.** Eight dolly steps down to 0.44 of the
  ideal arm before the solver is allowed to lift at all; the lift ladder is now [2.5, 5] instead of
  [3, 6, 9]; the score weights went `d*400 - lift*80` -> `d*520 - lift*260`. The wall-hug repair
  loop is capped at +9 m (was +20) and only fires when the lens is genuinely INSIDE a block.
  Result: the 40 s autopilot now logs `camY 16.2 / 16.9 / 18.0 / 22.5` — the arm stays on the street.
- **The three-quarter is 85 deg and it sticks.** `SIDE 1.05 -> 1.48`, harmonics halved, and the
  solver's angle nudges cut from +-0.42 to +-0.32 so they can no longer cancel the bias.
- **`CAMD 46 -> 38`, `lead 5+0.5v -> 2.5+0.24v`, look point 15.6 -> 14.6.** The monster is ~35%
  larger in frame, the tail end is out of the middle, and the street still runs past the lens.
- **NEW SCREEN SHOCK (`#shock`).** A CSS ring that blows out from the centre of the screen on
  ROAR / SLAM / FURY. Additive 3-D rings vanish in daylight; this reads on every sky at every angle.
- **NEW `groundRing()`** — dust thrown outwards on a CIRCLE at radius r0, i.e. OUTSIDE the body.
  ROAR now throws two rings (54 + 36 particles), SLAM two (50 + 26), FURY one, all in dark warm
  grey so they read against a bright street instead of as white bubbles.
- **Impact numbers up**: ROAR shake 1.5 -> 1.9, hit-stop 0.16 -> 0.20, flash 0.34; SLAM shake
  1.05 -> 1.5, hit-stop 0.075 -> 0.11, a third ring and a "SLAM!" popup; FURY shake 1.6 + shock.
- **HERO LIGHT is now a monster light, not a floodlight**: `[16,30,52] cd, distance 44-52, decay 1.9,
  11 m out`. The beige slab is gone — the night towers are dark again and the windows read.
- **Kaiju self-glow** (`kaijuGlow()`), tinted with the HIDE colour at 0/0.05/0.13 for
  sunny/dusk/night, so the monster never becomes a cut-out without blasting the city. Replaces the
  duplicated emissive code in startFury/endFury (both now call the one function).
- **FAIRNESS**: 0.75 s of invulnerability after every hit, a 4 s spawn shield, and `#dmgDir` — a red
  conic arc on the screen edge pointing at whatever shot you, so you know which way to run.
- **END CAMERAS**: win R 58 -> 54, loss R 68 -> 48 and H 11 -> 9, lateral offset -24 / -21, fov 46,
  plus a modest card key light. The victory roar and the folded collapse are now both fully clear
  of the panel and readable (verified on both cards).
- **E with an empty meter** now says `RAMPAGE nn% — KEEP SMASHING` with a beep.
- Verified with shot.mjs: start screen, level select, level 1 walking / RUSH / ROAR (with the screen
  shock and dust rings) / SLAM / breath, a full autopilot win of level 1 (3 stars, 60 fps), the win
  card with the roar pose, night level 7 on autopilot (camY 16-22, 60 fps, no beige slab), the loss
  card. **Zero console errors.**

## Still weak (round 22 starts here)
- **The kaiju is still a stack of rounded boxes.** The framing is much better now, which makes this
  the MOST visible remaining gap: the torso is a box with humps, the arms are green sausages with no
  hands, the tail is a ribbed worm, there is no neck curve and no inverted-hull outline.
- **The camera still lands rear-three-quarter about half the time.** `orb - P.yaw` swings between
  ~113 and ~238 deg depending on which flank the solver picks; a hard rule ("always the monster's
  LEFT flank, flip only on a >100 deg turn") would fix it. R21 reduced the variance, it did not
  remove it.
- **Dust particles read as pale bubbles at close range.** The dark warm grey helped, but the point
  shader's `(1-d^2)^2` falloff with a 240/z size makes near dust big and soft. Needs a harder edge
  and a size clamp.
- **End mode can still start with the lens inside a block** if you die mid-fight in a tight street
  (`menuCity` sinker needs a frame or two to clear it). Snap the end camera out on entry.
- **Civilians are capsules, cars are boxes** (R13 carry-over) — the last prototype-looking things at
  street level.
- **Worms have no ground hole** and **no counter-play telegraph** on the slam (R18).
- **Mutators are fair, not fun** — none of them hands you a toy.
- **The sunny city is still low-contrast beige** in the middle distance.
- **Level 1 is short**: the autopilot flattens the 22 target in ~18 s. Target or trample rate wants
  a tuning pass so a level is 60-120 s.
- **No touch/gamepad support.**
- **Sound is sparse on success** — a chain of 10 collapses still plays the same two-note blip.
