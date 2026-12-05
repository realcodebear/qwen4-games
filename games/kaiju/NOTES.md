# Kaiju! Toy City Rampage — marathon 24 (round 24)

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 22 levels, 3 skies,
civilians, war blimps, barrage zones, worms + the SUBTERRA TITAN, MUTATORS, WAR HAULERS (with a hunt
beacon + armour bar), 4 skins, 3 difficulties, RANKS + endless medals, stars + best scores,
`#all` unlocks everything, `#lv7` boots level 7, `#endless` boots ENDLESS RAMPAGE.

## Rounds 1-23 (kept, summarised — read older entries in git history)
- **R1-R3** camera solver + camera-relative WASD, jump/slam, monster rig, trample/topple/rubble,
  HUD chips + minimap + threat arrows, pause; ATOMIC BREATH, ROAR, artillery silos, MECHA-GORILLA
  boss, night sky, persistent rubble, level select.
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
  per-sky hero light, RANKS + MEDALS, readable skin cards, `#msg` plates.
- **R21** camera solver re-weighted, 85 deg flank bias, screen shock, ground dust rings, monster
  hero light, fairness (i-frames + damage arcs), end cameras.
- **R22** ART DIRECTION: toy palette per sky + exposure/grade cut, inverted-hull OUTLINE on the
  whole kaiju, coral crest blades, belly scutes, dust shader rewritten, contact shadow.
- **R23** camera anchored to `bodyYaw` at a fixed 2.02 rad (the face is finally in frame), the WAR
  HAULER land dreadnought (road-grid AI, 3-missile salvo, drone bay), the `carrier` objective,
  cities 20-22, hauler as a camera obstacle.

## Round 24 (this round) — PACE, FINDABILITY and JUICE
### The 10 worst things I saw in the shots
1. **The whole campaign was over in twenty seconds.** Autopilot on level 1 flattened 23 of 22
   buildings in 22 s, the card came up with 75 of 95 s left and **three stars**. Every level was a
   twenty-second errand with a decorative clock. This was by far the worst problem in the game.
2. **Three stars was automatic.** Win + goals + a quarter of the clock = perfect. No ceiling.
3. **The ATOMIC BREATH — the signature move — was never on screen.** The camera swung only 0.78 of
   the way round the flank, so the lens sat dead behind the skull and the beam, which leaves the
   mouth pointing AWAY from the lens, was hidden by the monster's own back.
4. **The WAR HAULER was still invisible.** NOTES said it last round; it was still just a dark blob
   half-hidden behind a facade at 55 m with an arrow doing all the work.
5. **The hauler had no health bar** — an eight-breath, multi-minute target with zero progress read.
6. **FURY had no call to action.** RAGE sat at 100% filling a 9 px bar in the corner; the autopilot
   never once pressed E, and neither would a new player.
7. **Collapsing a tower was not an event.** The block shrank, a small dust puff and the building
   was gone. No column of dust, no avalanche, nothing you feel from three blocks away.
8. The hauler's new beacon (this round) had `depthTest` on, so it was occluded by the very
   buildings it existed to be seen over — invisible for the first two test shots.
9. The RAMPAGE-full banner and the objective chips overlapped on the dusk cities.
10. The hauler hull at 0.62 scale was small enough to disappear between two towers.

### What changed
- **PACE PASS (the big one).** `LEVELS.forEach` now multiplies every flatten target by
  `clamp(2.05 + i*0.020, 2.05, 2.50)` (capped at 0.62) and stretches every clock by up to 1.24x
  (capped at 170 s). Level 1 went 22 buildings / 95 s -> **45 buildings / 118 s**; level 5 is 77 /
  125 s. Autopilot now finishes level 1 in ~42 s with 80 s left; a human has a real clock to beat.
- **STAR RULE rewritten.** 1 for winning, 2 for the bonus goals (or a clean fast run), 3 only for
  **frac>0.30 AND chain>=18 AND hp>60**. The campaign now has a ceiling to chase.
- **THE HAULER BEACON.** Twin exhaust stacks, a raised rotating command cupola with a mast and an
  amber blinker, and a 78 m additive **light column with a pulsing halo head**, `depthTest:false`
  so it draws over every rooftop. Hull scaled 0.62 -> 0.72 and the emissive lifted so it reads in
  shadow. The column fades with distance so it guides instead of glare.
- **WAR HAULER ARMOUR BAR** (`#haulWrap`) — name + live distance, top centre, glows when you are
  within 52 m. Driven by `haulBar()` at the end of `updateCarriers`; the beacon dies with the hull.
- **BREATH IS NOW A CINEMATIC BEAT.** The chase arm swings a full `BREATH.side` broadside instead
  of 0.78 of it, the look point is driven 15 m out along the beam axis and the arm lengthens
  56 -> 64 m, so the muzzle, the beam and the impact all cross the frame.
- **FURY CALL TO ACTION.** A persistent pulsing `PRESS E — UNLEASH KAIJU FURY` pill above the
  control bar, gated on `rage>=100 && furyT<=0`, with a sting, shake and a ground dust ring the
  first time it lights. The overlapping transient banner was removed.
- **COLLAPSE JUICE.** Every tower death now throws a full-height dust COLUMN up the shaft it used
  to occupy (9 stacked bursts scaled to the tower height), a ring of thrown slabs along the street
  and a wide `groundRing` — on top of the existing debris, shockwave, scorch and fire.
- Verified with shot.mjs on levels 1, 4, 5, 20, the level select, the hauler fight and a full
  level-1 clear: **zero console errors, 60 fps.**

## Still weak (round 25 starts here)
- **The breath camera change is verified only indirectly** — I never caught a frame with the beam
  actually in shot. NEXT ROUND: add a `DBG.breathNow()` that forces a breath at a warping target
  and prove the beam frames. If it still hides, the fallback is a dedicated beam-cam that orbits
  90 deg to the beam side and pulls back to 80 m.
- **Difficulty is now untested against a human.** The targets roughly doubled on my reading of a
  bot's trample rate. If level 5+ turns out unwinnable on KAIJU difficulty, dial the multiplier
  back toward 1.8 or raise `L.time`, and add a per-level PAR display so the player can see the pace.
- **FURY is still never used by the autopilot**, so its balance and its VFX are unverified.
- **The kaiju is still a stack of rounded boxes.** Bigger head, a neck curve and real legs are the
  obvious next model pass; the outline hides a lot but the money shot is still lumpy.
- **The hauler beacon is a light column, not a silhouette.** From some angles it reads as haze.
  A dark smoke plume off the stacks, or a rotating red hazard strobe on the cupola, would sell it.
- **Facades are one repeated tile**; no roof furniture read from the street, no signage.
- **The city edge is empty** — flat green plane and giant cones.
- **Civilians are capsules, cars are boxes.**
- **Worms have no ground hole and no slam telegraph.**
- **Sound is still sparse on success**; no music sting on a 3-star clear, no crowd roar.
