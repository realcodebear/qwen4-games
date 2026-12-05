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

## Round 16 — BUGS, CAMERA, GAME FEEL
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

## Round 17 (this round) — ART DIRECTION: LIGHT, MATERIAL, COLOUR
Focus was purely visual quality. The 10 worst things in the shots, and what I did:

1. **The city was a bag of saturated candy** (14 fully-saturated hues side by side: bright green,
   magenta, orange, purple). Every street read as confetti and the kaiju had nothing to stand out
   against. → `BUILD_COLORS` is gone. Each sky has a curated `PALETTES` entry: a family of warm sand /
   cream / clay and cool slate / teal neutrals plus a ~20% share of high-chroma ACCENT blocks (coral,
   gold, teal) so the eye still gets landmarks. One hue family carries the city, the accents carry the
   story. Per-building value jitter (`s.jit`) stops neighbours matching.
2. **The whole city was BLUE whatever the palette said.** Root cause: `wallTexture` painted the glass
   bay a saturated blue and the glass covers ~half of every facade tile, so the instance tint was
   swamped. → the glass is a near-neutral value ramp now; the palette colour actually shows.
3. **Nothing separated from anything else** — monster and towers merged into one mass. → `fill` was a
   dead directional light parked at the origin. It is now a cool **rim/back light that follows the
   kaiju from opposite the sun** every frame; every silhouette gets a bright edge.
4. **The kaiju was one flat plastic green.** Albedo pulled down so the sun stops clipping it to
   white-green; the hide texture went from a 5%-grey squiggle to a real scale pattern (dark seam under
   each row, bright crown, vertical banding); and a **third skin tone** (`mBack` dorsal, `mMid`) so the
   spine, tail and skull cap read as shadowed mass.
5. **The dorsal crest was a purple zipper.** 9 thin cones → **7 chunky 8.4 m cones** riding higher on
   the spine; the tail cones are dorsal hide now, so the tail is a ribbed dark limb, not a green worm.
6. **The arms were erased every time the monster walked** — the animation lerped them back to 0.14 rad
   (flat against the ribs). The splay (0.46) is the resting pose now; a dark deltoid caps the shoulder.
7. **The clouds were lambert-lit from above**, so from a street camera you only saw their unlit dark
   underside — a muddy tan blob in the corner of frame. Unlit now, tinted per sky (`SKY.cloud`), hung
   lower and closer, and they actually DRIFT (they never moved; `userData.v` was dead code).
8. **The minimap was a sheet of white confetti** — plates at 60-80% white on dark blue. Deep slate
   plates with a lit top edge, plus a `CITY SCAN` label plate and gold corner brackets, so it reads as
   an instrument instead of a debug canvas.
9. **The podium skirt was 78% of the facade colour** — a bright coloured plinth under every tower,
   half of the sticky-note look R16 chased. It is a weathered concrete plinth now (fixed in the
   endless `rebuildCity` path too, which still carried the old formula).
10. **Flat, over-exposed daylight.** Day hemi 1.0 → 0.78, blue sky bounce → neutral, fill 0.56 → 0.30,
    exposure 1.30 → 1.20, grade saturation 1.18 → 1.14; dusk raised (hemi 1.02 → 1.30, exposure
    1.22 → 1.34) because the low sun had turned the monster into a black hole in the frame.

Verified with shot.mjs: start screen, level select, level 1 first seconds, WASD run, chain combo,
breath, and level 9 (dusk) via `#all`. **Zero console errors** in every pass.

## Still weak (round 18 starts here)
- **The near-field city is now too beige.** Fixing the confetti overshot: most sunny-level towers are
  cream/sand and the mid-ground reads flat. Push 2-3 more chromatic blocks per district and give tall
  towers a distinct landmark material (glass curtain wall vs stone).
- **The kaiju is better but still not a creature.** It has a crest, a dark back and splayed arms, but
  from the chase camera the head still merges into the shoulders. Next win: a real limb pass (visible
  shoulder-to-hand line, longer snout breaking the silhouette) and a subtle inverted-hull outline.
- **The camera still surveys.** At CAMD 46 you see rooftops, not street. Dropping to ~38 with the look
  point raised is the biggest remaining "feel" upgrade, and it must not regress into the climb.
- **Civilians are still capsules** (R13 carry-over) and cars are undetailed boxes — the two things that
  most say "prototype" at street level now.
- **Barrage zones are still plain rings** — no hatch fill, no countdown number (R13 carry-over).
- **The muzzle flare is a big white ball** that eats the head at close range; it should be a ring.
- **The spawn plaza is a blank cream disc** in the middle of every opening shot — it wants paving
  joints, cracks and a few props.
- **Endless has no mid-run variety** (mutators), **no touch/gamepad support**; skins are colour swaps.
