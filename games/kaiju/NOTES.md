# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 16 levels, 3 skies,
civilians to panic, war blimps, barrage zones, 4 skins, 3 difficulties, stars + best scores,
`#all` unlocks everything, `#lv7` boots into level 7, **`#endless` boots ENDLESS RAMPAGE**.

## Rounds 1-15 (kept, summarised)
- **R1-R3** camera solver + camera-relative WASD, jump/slam, monster rig, trample/topple/rubble,
  HUD chips + minimap + threat arrows, pause; art direction (facade UV patch, podiums, roof caps,
  contact shadows, sky shader, asphalt, procedural hide, desaturated debris); ATOMIC BREATH, ROAR,
  artillery silos with ballistic shells, MECHA-GORILLA boss, night sky, persistent rubble, level select.
- **R4-R6** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows, killable gunships,
  adaptive score + ambience + heartbeat, slow-mo, grid level select; camera rewritten as a line-of-sight
  solver, HUD consolidated, local tactical minimap, stars + end panels; camera re-graded, beam cam
  broadside, dust rebuilt, destruction slabs, objective arrows.
- **R7-R9** film grade pass (split tone, vignette, grain), city BOWL, menu diorama, sphere-swept tail,
  coloured minimap, result card, paved spawn plaza; HUNTER DRONES, levels 12-13, mech OVERDRIVE,
  facade variation + shopfronts, popup system rebuilt; RAMPAGE meter + KAIJU FURY, three-wave army,
  difficulty setting, audio motifs, drone blips.
- **R10-R11** game-feel round: camera leads the run, `lensPart` (towers sink out of the way), neck +
  tapered tail, ATOMIC BREATH rebuilt (fat beam, flare, embers, scorch), FURY identity, RUSH wake,
  SLAM crater, RAMPAGE BEACON + arrow.
- **R12** art direction pass: street-level chase framing, corridor widening, facade tiles, kaiju skull,
  dorsal fins, night window emissives.
- **R13** content round: 170-citizen civilian system with panic/bowl-over + the `panic` goal, WAR BLIMP
  (cluster bombs, sky slam), OFF-MAP BARRAGE zones, cities 14-16, DBG autopilot + probes.
- **R14** ENDLESS RAMPAGE mode (wave director, self-rebuilding city, best score/wave), start screen
  rebuilt as a poster, rubble re-read as ruins, one-palette minimap, camera re-graded, objective arrow
  pills, DBG.st()/endless()/rebuild()/give()/end() test hooks.
- **R15** vitals slimmed, 5-column level select, hint pill, minimap plates.

## Round 16 (this round) — BUGS, CAMERA, GAME FEEL
### The 10 worst things I saw (all fixed)
1. **Bright saturated "sticky notes" covering the ruined city.** The single ugliest, longest-lived bug
   in the game (R14 tried to fix it and missed). ROOT CAUSE found this round by binary-searching the
   instanced meshes with `DBG.mesh(k,false)`: `shopMesh` and `awnMesh` were **missing from the
   `instanceMatrix.needsUpdate` list** in the building animation loop, so a collapsing tower kept
   drawing its street-level shopfront band and its coloured awning plate FLOATING over the ruin.
   Both meshes are now in the upload list (and in `lensPart`'s too). The street is clean again.
2. **The camera craned up to a top-down survey plane.** The old solver searched 12 angles x 4
   distances x 3 lifts (144 candidates, 3 line tests each) every 0.22 s and its "climb out of the
   canyon" last resort lifted the lens by up to 19 m; `fixY` also shoved it to `b.h+7` when it clipped
   a tower. Result: half of every level was played from the rooftops looking at a diorama.
3. **The camera could not be trusted to stay behind you** — it re-rolled its angle every 0.22 s and
   visibly hunted, which made fast running feel drunk.
4. **ATOMIC BREATH — the signature attack — was invisible.** Additive white over a bright sky plus
   bloom turned it into a puff of fog, and during the breath the camera solver happily swung round
   BEHIND the kaiju so the beam was foreshortened into a smear.
5. **The hint pill was clipped mid-word** ("E FURY when ...") because it was capped at 640 px.
6. **The vitals card was a four-bar tower** eating the bottom-left quarter of the screen.
7. **The minimap was TV static**: 105 m of city in 176 px meant every block was ~5 px, standing and
   dead alike, so it communicated nothing.
8. **Collapsed blocks kept their bright podium plate** (full footprint, `col*0.78`) — a second,
   smaller source of the sticky-note look.
9. **Blocks could FREEZE half-sunk**: `lensPart` only animated buildings inside the camera's near
   set, so one that drifted out mid-sink stayed at 30% height forever — another flat plate.
10. **ENDLESS RAMPAGE was unplayable** — it "won" three seconds in. R15 made the bonus goals part of
    the win condition, endless has no goals (`OBJ` empty) but sets `targetDone=true`, and
    `goalsDone()` is true for an empty list, so the first squashed car fired `winLevel()`.
    (Also: the awning colours were raw neon, which read as candy wrappers from above.)

### What changed
- **Camera REWRITTEN as one spring arm** (`updateCamera`): a low, close arm (CAMD 46, CAMH 14.5 above
  a chest-height look point), 10 candidate angles tested with a single dolly-in march per angle
  (full distance -> 0.60), hysteresis so the held angle wins ties, and a lift of at most 9 m as an
  absolute last resort. `fixY` now shoves the lens OUT sideways instead of up over the roof. 10x fewer
  line tests per pick, and the pick runs every 0.10 s. The kaiju now fills the lower half of the frame
  with the street rushing past it — and the camera never surveys the city again.
- **Breath is a laser now**: opaque fog-free electric-blue body, thin hot core, halo dropped to 0.17,
  beam light cut from 48 to 24, core fatness 0.62 -> 0.92, and during the breath the angle search is
  limited to +/-0.24 rad so the camera holds the broadside shot and the beam crosses the frame.
- **Ruins read as ruins**: no podium on a dead block, the collapsed body is darker, the awning is
  tinted toward the facade, and shopfronts/awnings need a fully standing block (sh > 0.92).
- **Sinking blocks always finish**: `lensPart` keeps a `sinkSet` of every block that is not fully
  standing and drives it to its target even after it leaves the near set; `buildCity` clears it.
- **Minimap**: radius 105 -> 68 m, standing blocks are bright slate plates that lighten with height,
  wrecks are dark rust squares with a cross — you can see which half of the city is left at a glance.
- **HUD**: hint bar short enough to fit whole; the vitals card is now HP + one row of three slim
  meters (RUSH / ATOMIC / RAGE) + the roar chip — half the height, a third less width.
- **Endless is playable again**: the instant-win check is skipped in endless mode.
- **Debug hooks** kept/added: `DBG.mesh(name,visible)` (the tool that found bug #1) and `DBG.squash(n)`.

Verified with shot.mjs: start screen, first 10 s of play, WASD/RUSH/leap/SLAM, breath (broadside,
blue, crossing the frame), roar, a 26 s autopilot run of level 1 to the 3-star result card, forced
30-building demolition from a high camera (no plates), and the endless rebuild path. **Zero console
errors** in every pass.

## Still weak (round 17 starts here)
- **The kaiju is still the weakest asset.** From the chase camera you see a green rounded mass: the
  arms hide behind the torso, the dorsal fins are small, and the head is only slightly bigger than the
  shoulders. A limb/silhouette pass (bigger splayed arms visible from behind, taller fins, longer neck)
  is still the biggest remaining visual win.
- **The camera is better but not yet "street"**: at CAMD 46 the monster is ~40% of the frame. It could
  go to ~38 with the look point raised, but it must not regress into the climb.
- **Civilians are still capsules** (R13 carry-over) — fine at the new camera distance, still no faces.
- **Barrage zones are still plain rings** — no hatch fill, no countdown number (R13 carry-over).
- **Endless has no mid-run variety**: waves escalate numerically but never change the rules. Mutators
  ("blackout wave", "double-score wave") are the obvious depth add, plus the promised "last enemy"
  bonus timer so the middle of a run is not quiet.
- **The muzzle flare is a big white ball** that eats the head at close range; it should be a ring.
- **No touch or gamepad support**; skins are still colour swaps only.
