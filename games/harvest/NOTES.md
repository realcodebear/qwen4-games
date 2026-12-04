# Harvest Day - round notes

R1 start screen, fences, collisions, mud, wheat rebuild, grain economy, barn
guidance, minimap, day timer + ranks, driving feel, audio, camera re-tune.
R2 (kept): full art pass - ACES + bloom, brighter wheat, stubble, steep 3/4
chase cam + sight-line guard, new skies, mountains/clouds/trees/pond/windmill/
yard props, glassmorphism HUD. R3/R4 (kept): campaign with shapes, stars,
skins, localStorage, golden sheaves, chain multiplier, popups, per-level goals
and clocks. R5 (kept): slim wheat stalks, plots enlarged, sky/fog matched,
neighbouring farms + hedgerows. R6 (kept): camera rebuilt, wheat tuft v2, own
stubble mesh, fog/horizon retune, steering authority. R7 (kept): material pass
(MeshPhong + specular), light rig with a shadow box that rides the harvester,
wheat tuft v3 with baked root-to-tip colour, GL-point dust pool (no more
particle cubes), tilled soil texture, horizon pushed to haze, HUD tightened.

## Round 8 (this round) - focus: NEW CONTENT
Playtested with 12 screenshots: menu, level select (14 fields), intro swoop,
first seconds of driving, turning, level 5 (crows), night mode, sunset boulder
field, overview.

### The 10 worst problems at the start of the round
1. **The campaign had no new ideas after level 4.** Rocks, bales, mud and
   sheaves were the whole content list; levels 5-10 were the same four things
   in a different shape.
2. **Nothing in the world ever moved or reacted.** No enemy, no hazard that
   looks back at you; the only "game" was a timer.
3. **The wheat read as a field of small palm trees** - 9 tall thin stems with
   5 long fronds per plant, gaps everywhere, so the canopy never closed and the
   soil showed through.
4. **Cut ground read as a scatter of white paper.** The stubble tufts were pale
   (L 0.58-0.75), tall and thin, so the swath looked like litter, not cut stubble.
5. **There was no level-start beat** - the machine just appeared and the clock
   started while the camera was still flying in.
6. **Only two skies** (day / sunset) although the combine already had headlights
   and a beacon; night was the obvious missing stage.
7. **The crows-free HUD had no way to show a threat** - only goal / tank / field
   / clock rows.
8. **The minimap could not show anything but static props**, so moving hazards
   would have been invisible.
9. **The combine had no sense of place at night** - no light cones, no lamp
   pool on the crop.
10. **`window.__h` debug hook and the leftover `dbg` counters were still shipped.**

### What changed
- **NEW: crows.** A flock (per-level `crows` count) lands on the standing crop.
  A perched crow pecks a cell every few seconds; that cell is cut with **no
  grain in the tank**, feathers fly and a "PECK!" popup shows. Drive the header
  within 11 m and the whole flock explodes off in every direction - bonus score
  (60 x mult each), feather + dust burst, chime, camera shake. The flock keeps
  respawning while there is crop left, but its total damage is capped at 3% of
  the plot (`peckAllowance`) so it can never make a level unwinnable. Crows are
  two InstancedMeshes (body + a dihedral V built with `mergeGeometries`) so the
  flap is a per-instance x-scale, and they are 1.6x scaled to read above the
  canopy.
- **NEW: night stage + headlights.** A third `looks.night` (deep blue sky, cool
  moon sun, dark hemi, tight fog), a hashed star field in the sky shader behind
  `uStars`, additive headlight cones parented to the cab, a soft lamp pool on
  the crop, 130 blinking fireflies as one Points cloud, and a **Night** button
  next to Day / Sunset.
- **NEW: 4 levels, 14 total.** 5 Crow Panic, 9 Night Shift, 10 The Triangle
  (new `tri` headland shape in `inShape`/`shapeBox`), 13 Midnight Master
  (full field, night, 16 crows). Existing levels 4-14 now carry crows so the
  mechanic is introduced before it is tested. Level select, stars, skins and
  unlocks all scale to 42 stars automatically.
- **NEW: level-start beat.** `state.intro` = 2 s: the camera swoops down from 62
  units up into the chase rig (damp lambda 1.5), driving and auto-drive are
  locked, the clock does not run, and the level name / goal / crow count are
  toasted before a "GO!" chime.
- **Wheat rebuilt as a canopy.** 11 short fat near-upright stems (was 9 tall
  thin ones) + 7 wide low leaves, instance scale 2.5-3.15 (was 1.8-2.35) and a
  shorter height range, so plants overlap into a continuous golden canopy
  instead of scattered palms.
- **Stubble rebuilt**: shorter, wider, darker straw plus a flat basal plate;
  `COL_CUT` pushed from L 0.58-0.75 down to 0.36-0.51 so a cut swath reads as
  cut ground.
- **HUD**: a "Crows in crop" row (green / amber / red by pressure), a crow
  warning in the hint bar, and dark red-ringed dots for perched crows on the
  minimap.

### Still weak (start the next round here)
- **No second moving hazard.** Traffic on the dirt road (a rival tractor or a
  hay truck) is the obvious next "enemy type"; crows are the only live thing.
- **The triangle level's headland is hard to read** - the plot edge is a hard
  shape boundary with no fence or hedge along it, so it looks like the wheat was
  clipped with scissors.
- **Crows are still small dark darts** at chase distance; they need a white
  belly patch or a brighter wing edge to pop against dark cut soil, and the
  scatter VFX could use a few more feathers.
- **Night is playable but murky**: the crop goes olive and the boulders turn
  into grey slabs. A cooler ambient plus a warm rim from the beacon would fix it.
- **Boulders read as flat grey litter** from the chase cam - they need a darker
  base, a mossy top and a shadow decal to sit in the ground.
- **No windrow ridge** left along each pass; the stubble alone still undersells
  the harvest.
- **The combine is still a green box from behind** (cab, auger and grain tank do
  not read at chase distance).
- (`window.__h` and the debug hit counters were removed this round.)
- Sound mix is still unverifiable headless.
