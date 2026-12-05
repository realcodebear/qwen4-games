# Kaiju! Toy City Rampage — marathon 25 (round 25)

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 22 levels, 3 skies,
civilians, war blimps, barrage zones, worms + the SUBTERRA TITAN, MUTATORS, WAR HAULERS, 4 skins,
3 difficulties, RANKS + endless medals, stars + best scores, `#all` unlocks everything, `#lv7` boots
level 7, `#endless` boots ENDLESS RAMPAGE.

## Rounds 1-24 (kept, summarised — read older entries in git history)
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
- **R23** camera anchored to `bodyYaw` at a fixed 2.02 rad, the WAR HAULER land dreadnought,
  the `carrier` objective, cities 20-22, hauler as a camera obstacle.
- **R24** PACE PASS (targets ~doubled, clocks stretched), star ceiling, hauler beacon + armour bar,
  breath broadside camera, FURY call-to-action pill, collapse dust columns.

## Round 25 (this round) — PLAYTHROUGH POLISH
### The 10 worst things I saw in the shots (14 screenshots: menu, walk, rush, leap, slam,
### breath x3, roar, night, fury x3, win panel, lose panel, a full autopilot clear)
1. **TWO CLICKS TO PLAY.** START RAMPAGE opened the 23-tile level-select grid and stopped there.
   A new player had to read every tile and find the yellow button before playing one second.
   The start screen even said "START RAMPAGE" while doing the least starting thing possible.
2. **THE ATOMIC BREATH WAS A STICKER, NOT A BEAM.** Three flat-shaded open cylinders of constant
   radius drew as one hard-edged blue RECTANGLE laid across the sky, with square ends, no falloff
   and no taper. It looked like a rendering glitch, and it was still the signature move.
3. **The muzzle flash was a big white DISC over the kaiju's face** and the impact was a pale
   lens-flare blob — the two ends of the beam both read as artifacts.
4. **The beam reached 130 m**, i.e. from one end of the map to the other, so it had no weight:
   nothing in the frame stopped it.
5. **FURY TURNED THE KAIJU INTO A BEIGE MANNEQUIN.** 0.55 orange emissive + a 55 cd lamp inside
   the chest + a 0.34 orange bubble. Red emissive added to a green hide is YELLOW: the skin, the
   face and the eyes all vanished for the 11 s the power-up was up (identical on day and night).
6. **The start button never said what it started** — no city name, no "continue" hint, and the
   rank/star meta line was the only progress read before you pressed it.
7. **A 3-star clear sounded exactly like a 1-star clear** — one four-note arpeggio for the whole
   campaign, no crowd, no fanfare.
8. The win/lose card covers the left 60% of the frame and the end pose can be cropped by the
   right edge (seen in three separate wins).
9. Kill floaters still collide with each other and with the level chips ("SLAM!" stacked on
   "SCATTERED" over a tower in one shot).
10. The kaiju is still a stack of rounded boxes — the money shot on the result card is lumpy.

### What changed
- **ONE CLICK TO PLAY.** `playBtn` now boots the next uncleared city immediately and is labelled
  `▶ RAMPAGE CITY n / <NAME>` (kept in sync by `updatePlayBtn()` from `updateStartMeta`). The grid
  moved to its own grey `LEVELS` button; `ENDLESS` shortened to fit the row. Level select is still
  reachable from the start screen, from the pause menu and from the result card.
- **THE BEAM IS VOLUMETRIC NOW** (the big one). New `beamMat()` ShaderMaterial: a tapered tube
  (radius 0.40 at the mouth to 1.0 at the tip) whose alpha follows `pow(|dot(N,V)|, p)`, so the
  silhouette melts away and the middle is dense; a travelling double-frequency pulse runs down its
  length; three layers (blue sheath / hot white core / deep blue halo) at additive blend with the
  depth buffer still ON so towers occlude it. Length 130 -> 96 m with a 6.5 m drop, so the jet now
  lands INSIDE a block instead of striping the sky. Muzzle ring 1.9r -> 1.15r at 0.34 alpha and the
  impact flare 2.6r -> 1.7r at 0.8 alpha: both are accents now, not white holes in the frame.
- **FURY KEEPS ITS SKIN.** Body emissive is 0 (in `startFury` AND in `kaijuGlow`), the aura is a
  0.17 deep-red ember shell, the chest lamp is 26 cd at ankle height so it lights the ground ring
  instead of the monster, and the burn is carried by 3.6-intensity crest/claw spines. FURY finally
  looks like the green kaiju standing in a fire.
- **CLEAR FANFARE.** `sfx.win(st)` takes the star count: 1 star keeps the old arpeggio, 2 adds a
  rising triad plus 1.5 s of crowd noise, 3 adds a five-note fanfare over 2.2 s of roar.
- Verified with shot.mjs: menu, one-click drop-in, walk, breath (x2 frames), fury, a full autopilot
  clear of city 1 (45/45 in 46 s, 3 stars) and the result card — **zero console errors, 60 fps**
  throughout, `DBG.st()` reporting fps 60 and ~90 draws.

## Still weak (round 26 starts here)
- **The beam is better but not finished.** It is a straight tapered tube: no wobble along its
  length, no heat shimmer, no dust kicked up where it crosses a street, and the vertical aim used
  by the heli/blimp/drone hit tests is still the old 3.2 m drop while the beam now drops 6.5 m.
  NEXT ROUND: bend the tube (a sine offset in the vertex shader), match the hit-test drop, and add
  a scorch/steam trail along the ground under it.
- **FURY is now correct but WEAK.** With the body glow gone the only cues are the ground ring and
  the spines. It needs a real identity: an ember trail behind every step, screen-edge heat vignette,
  and the buildings it kills bursting into flame instead of dust.
- **The result card hides the hero.** It is a left-anchored 480 px slab and the end pose is often
  cropped at the right edge. The end camera should frame the kaiju in the RIGHT third and the card
  should shrink or slide.
- **Floater popups still collide** with each other and with the goal chips.
- **The kaiju is still a stack of rounded boxes.** Bigger head, a curved neck and real legs are the
  obvious next model pass; the outline hides a lot but the result-card shot is still lumpy.
- **Difficulty is still untested against a human.** The R24 multipliers were tuned on a bot; the
  bot clears city 1 with 76 s left, which suggests a human has room, but levels 5+ are unverified.
  A per-level PAR display would let the player see the pace.
- **The hauler beacon is a light column, not a silhouette**; it reads as haze from some angles.
- **Facades are one repeated tile**, no roof furniture or signage read from the street.
- **The city edge is empty** — flat green plane and giant cones. Civilians are capsules, cars are boxes.
- **Worms have no ground hole and no slam telegraph.**
