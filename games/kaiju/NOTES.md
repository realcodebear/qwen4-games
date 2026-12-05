# Kaiju! Toy City Rampage — marathon 23 (round 23)

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 22 levels, 3 skies,
civilians, war blimps, barrage zones, worms + the SUBTERRA TITAN, MUTATORS, the R23 WAR HAULER,
4 skins, 3 difficulties, RANKS + endless medals, stars + best scores, `#all` unlocks everything,
`#lv7` boots level 7, `#endless` boots ENDLESS RAMPAGE.

## Rounds 1-22 (kept, summarised — read older entries in git history)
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
- **R21** camera solver re-weighted (height expensive), 85 deg flank bias, screen shock, ground dust
  rings outside the body, monster hero light, fairness (i-frames + damage arcs), end cameras.
- **R22** ART DIRECTION pass: toy palette per sky + exposure/grade cut, inverted-hull OUTLINE on the
  whole kaiju, coral crest blades, belly scutes, FURY as a rim not a repaint, dust shader rewritten
  (puffs not bubbles), normal-blended shock rings, contact shadow under the feet, arm 38 -> 45 m.

## Round 23 (this round) — NEW CONTENT: THE WAR HAULER, and the camera finally shows the face
### The 10 worst things I saw in the shots
1. **We never once saw the monster's face.** Measured `orb - (P.yaw + PI)` over a live autopilot
   run: it lived between 25 and 74 degrees, i.e. the lens was ALWAYS at least 106 deg round from
   the snout. Twenty-two rounds of "flank bias" tuning had been measured against the SMOOTHED
   MOVEMENT yaw, not the body, and the side-flip threshold (1.15 rad) was smaller than the bias
   itself (1.30 rad) — so the sign flipped every frame and the arm sat behind the skull.
2. **No enemy in the game could not be killed by walking into it.** Every unit — tank, heli, jet,
   silo, drone, blimp, worm, mech — died to contact damage. There was no "too big to bully" target.
3. **Nothing big and slow existed.** The whole army was fast, fragile and disposable.
4. **The city had no landmark threat** you had to chase across blocks.
5. Level 19 was the last level; there was no ramp left after the SUBTERRA TITAN.
6. My first hauler drove across rooftops (no road logic) and read as a black hole in the frame.
7. Its first hull was 12 m wide on an 11 m street — it straddled the kerbs and clipped every facade.
8. Its block-avoidance probe used a 9 m pad, wider than the gap between a block edge and the lane
   centre, so the vehicle judged itself permanently blocked and never moved.
9. The chase camera had no idea the hauler existed and happily parked inside a 26 m hull.
10. There was no health read-out for a multi-minute target, so you could not see your progress.

### What changed
- **CAMERA — THE FLANK FIX (biggest change of the round).** The arm is now anchored to a smoothed
  **body** yaw (`bodyYaw`, lerp 2.0/s) at a fixed **2.02 rad** off the tail axis — a front
  three-quarter: eye, jaw, brow, belly scutes and claws are all in frame while the monster walks.
  The side sign only swaps after the body has genuinely swept 200 deg (a U-turn), never mid-strafe.
  Shots went from "the back of a green box" to a monster you can actually see.
- **NEW ENEMY: THE WAR HAULER** (land dreadnought). Tracked, olive hull, rotating 12-tube missile
  rack, drone bay, radar dish, hazard stripe. It drives the ROAD GRID (axis + lane state machine,
  snaps to the lane, changes street at the intersection nearest the kaiju), keeps ~46 m, and answers
  with a **three-missile salvo** every ~8 s and **launches two hunter drones** every ~15 s.
  1250 hp x level hpMul — roughly eight breaths or four SLAMs. Damaged by breath, roar, SLAM,
  trample and RUSH; it body-checks back for light damage. Death is a 30 m shockwave, a ground ring,
  a fire, a scorch, $2600 and a "HAULER DESTROYED!" plate.
- **NEW OBJECTIVE TYPE** `carrier` ("DESTROY THE WAR HAULERS") with its own minimap ring,
  off-screen arrow (orange, labelled HAULER) and end-panel line.
- **3 NEW LEVELS — 20 Hard Landing, 21 Convoy Route (IRON ARMY, 2 haulers), 22 Iron Tide
  (3 haulers + MECH, night, barrage).** NL 19 -> 22; the level select now lays out 5 x 5.
- **Waves**: `carriers` joined the wave plan — wave 1 gets the first pair, later waves a fresh one.
- **Camera obstacles**: the hauler pushes a 15 x 28 x 15 m box into `nearB`, so the solver dollies
  out instead of ending up inside it.
- **Art**: hull 0x9aa07c + warm grey steel + orange rack (legible in shadow), whole vehicle scaled
  0.62 so it fits the avenue.
- Verified with shot.mjs on levels 4, 20, 21, the level select and the win card:
  **zero console errors, 60 fps.**

## Still weak (round 24 starts here)
- **The hauler is hard to SEE.** It is street-level in a dense city, so it spends a lot of time
  behind a facade and the arrow + minimap ring carry the whole discovery load. It needs either a
  taller silhouette (smokestack / raised command cupola), a dust plume, or a hunt beacon pillar.
  **This is the #1 thing to fix next.**
- **No boss health bar for the hauler.** The mech has one (`bossWrap`); the hauler should reuse it.
- **The camera still flips to the rear** during fast combat turns: the 200 deg U-turn rule fires and
  the arm swings through the back on its way round.
- **The kaiju is still a stack of rounded boxes.** Bigger head, a neck curve and real legs are the
  obvious next model pass; the outline hides a lot but the money shot is still lumpy.
- **Facades are one repeated tile**; no roof furniture read from the street, no signage.
- **The city edge is empty** — flat green plane and giant cones.
- **Civilians are capsules, cars are boxes.**
- **Worms have no ground hole and no slam telegraph.**
- **Level 1 is still short**; no touch/gamepad support; sound is sparse on success.
