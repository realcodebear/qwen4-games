# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY** paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the thermals,
scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion crows / kiln
fireballs / dust devils / cinder rain / THE BACKDRAFT / **THE ARC** / **THE CRUSH**, grab the caged
lanterns, and light the beacon. **Every canyon carries THREE BOUNTIES**; 3 stars + a letter rank +
a best score per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.

## Old rounds, summarised
- **R1-R6** — unplayable demo -> a real game (flight model, camera, menus, juice, HUD, skins),
  then content (geysers, mills, gates, wisps), a beat-based course generator, a colour pass,
  real 3D instanced buttes.
- **R7** — art direction: stone fBm texture, cool accent light rig, 3-layer aerial perspective,
  the balloon rebuilt (lathe profile, gores, crown, cables, burner, flame), sky de-striped.
- **R8** — crows, kiln statues + fireballs, dust devils; 4 new canyons; THE DRIFT; deaths name
  themselves; hazard voices; fairer openings.
- **R9** — readability + juice: readable rings, `#floorshade`, toasts out of the play area,
  one consolidated HUD panel, best-score chip, combo drain bar, loss panel names the killer.
- **R10** — bloom + a custom grade pass, lethal stone as the brightest warm thing with an ink
  outline, the cloud deck rebuilt as a ceiling, mill sails / gate halo / summit beacon rebuilt,
  fog pulled back, UI de-cluttered.
- **R11** — the near shoulder layer was inside the flight lane; pushed back, hazed cooler;
  camera lead and vertical framing re-tuned.
- **R12** — ART DIRECTION: bedded stoneTexture, real butte wallTexture, the painted far range
  deleted, sky re-graded, dune relief + a dry wash + scree fans, the cool accent moved into the
  LIGHT RIG, night is night again, every UI panel recut from fired clay.
- **R13** — cinder rain, THE BACKDRAFT, caged lantern charms (AEGIS / MEND), 2 new canyons,
  2 new skins, 5 new course beats.
- **R14** — FUN AND DEPTH: three named bounties per canyon that tick off live and become the
  stars, banked badges on the level-select card, risk-pays shaving, chain milestones, slow-mo on
  the beacon catch, and the colour reset (cool accent out of the albedo, terracotta rock).
- **R15** — HUD legibility pass: bigger bounty plate, key-cap control row, goal in two lines.
- **R16** — BUGS / CONTROLS / CAMERA / FEEL: the burner no longer dies in six seconds, a
  four-ember opening comb on every canyon, ember magnetism, the balloon is the camera anchor,
  a cast shadow under it, PULL UP is loud, the bottom UI de-cluttered, end panels fixed.
- **R17** — ART DIRECTION: the lavender far-range rectangle became instanced mesa geometry, the
  cloud deck is lit from below (the ceiling is finally visible), the light rig was lowered so the
  envelope stops clipping to white, the sky got a four-zone value story, the grade pass does the
  composition, DAWN/DUSK are warm rock again, the golden gate is a real 3D object, embers are
  crystals, and Kelly green became teal-mint.

## Round 18 (this round) — NEW CONTENT: two new hazards + three new canyons

### The 10 worst problems I saw when I started (screenshotted first, judged harshly)
1. **THE BACKDRAFT is a COLUMN, not a WALL.** Flagged in R13, R16 and R17 and still true: the
   "wall" was a 17-unit plane textured with the vent gradient, which fades to nothing at its left
   and right edges — so it rendered as a 4-unit orange stripe at the frame edge. A hazard that is
   the whole level was the least visible thing in the game.
2. **THE DRIFT is not endless** (1150 m, generated once) and has no bounties. R17's top complaint.
3. **No campaign finale.** THE LAST ASCENT (#15) claimed to be the end and eleven more canyons
   shipped after it. There is no crescendo level.
4. **Every hazard is static or rotating.** Pillars hang, rocks bob, mills spin — nothing MOVES
   through the corridor and nothing SLAMS. The dodge vocabulary is one verb deep.
5. **The monolith/hazard palette has no cool colour.** The whole game is terracotta + gold; the
   only blue is sky. A cold hazard would separate instantly.
6. **The upper-middle of the frame is a large empty sky field** in the low-flying and night shots.
7. **The trees are brown lollipops** and the pebbles are grey dots — untouched since R7.
8. **The autopilot wins most canyons with 3 hearts** (it won #1 at 37.4 s, S rank, untouched), so
   there is no difficulty data and no idea where the curve actually lands for a human.
9. **Bounties are hand-authored, not level-aware**, and the ember bounty can print a stale count.
10. **~140 lines of dead `if(false&&idx===N)` legacy layout code** are still in the file.

### What changed
- **NEW HAZARD — THE ARC (c.arcs).** A hot segment of living lightning strung between two floating
  obsidian nodes, riding a dark spine up and down the whole corridor on a sine. It is a MOVING
  wall, not a static one: you read the sweep and be above or below it. Built from a new procedural
  `boltTexture()` (three nested jagged bolts: white core, cyan mid, violet bloom) on an instanced
  additive plane, a violet bleed strip, a dark rail box and two cone nodes. Crackle sparks come off
  it wherever it is on screen; a near miss pays heat and pops "ARC! +HEAT" exactly like a mill
  blade. Cool violet-white — the only cold colour in the game, so it separates instantly.
- **NEW HAZARD — THE CRUSH (c.crushes).** A dark monolith on a chain that docks as a stalactite
  under the deck, telegraphs with a burning ring on the valley floor and dust, SLAMS to
  ground+9 in 0.6 s (camera shake, hit-stop, a dust and ember burst on impact), holds, then is
  winched back up. You dive under it. It is deliberately DARK with a hot amber striking edge, so
  the danger line is the only thing the eye reads at speed. **It never fully retracts** — the first
  pass had it hidden in the deck 79% of the time, which means the player never sees the obstacle.
- **SIX NEW COURSE BEATS** — `arcw`, `arcgate` (an arc with a golden gate on the low road under
  it), `arcfield` (two arcs, anti-phase, a weave), `crushb`, `crushmill` (a monolith under a
  windmill: two rhythms at once), `crushrun` (a gauntlet of three slabs).
- **THREE NEW CANYONS (now twenty).**
  - **#18 THE ARC WEAVE** (night) — hand-authored opening: a slow wide arc at 78 m so the sweep is
    readable before it ever matters, then a gate under one, then two out of phase. Then the beat
    mixer takes over.
  - **#19 THE CRUSH** (storm) — the same teaching shape with monoliths at 80 / 130 / 206 / 232 m,
    a windmill in the middle and an AEGIS lantern after the gauntlet.
  - **#20 THE LAST LIGHT** (dusk, 620 m) — the real finale: arcs, slabs, cinders, kilns, flocks,
    devils and wisps, and `chaseFrom` at 60% so **the BACKDRAFT wakes up on the last leg**.
- **THE BACKDRAFT IS A WALL NOW.** New `fireWallTexture()`: 150 seamless turbulent blobs (dark
  marble, hot orange, white cores) plus soft rising streaks, tiled 2.2x2 on a **46-unit** plane,
  with a 52-unit smoke backing. Added a **22-instance ragged CREST** of flickering flame tongues
  along the leading edge and a **scorched ground bar**, plus embers rolling along the floor
  AHEAD of the front as a telegraph. It now fills the left third of the frame instead of edging
  in as a stripe. (A 150-unit "back" layer was tried and deleted — it put two hard vertical edges
  across the middle of the frame.)

### Verified this round
Start screen, level select (now "THE TWENTY CANYONS", STARS 0/60), MEADOW DAWN (regression,
unchanged), #18 at three points, #19 at four points, #20, THE BACKDRAFT, and a full autopilot win
of #1. **Zero console errors on every run.**

### Still weak (start the next round here — be blunt)
- **THE ARC's bolt is too small for how dangerous it is.** The lethal segment is `seg` tall but the
  visual plane is only `seg*1.35` and the whole rig sits at z=+1, so at speed it reads as a thin
  white squiggle next to a big violet spine. It wants a taller, brighter core and a visible
  "charge" tell before the segment arrives at your altitude.
- **THE CRUSH's monolith is a stretched box.** The box UVs smear the stone texture into wavy
  bands, and the ink outline shows as two dark vertical bars flanking it. It needs the same
  eroded, world-unit-UV geometry the pillars get (build one per crush, there are only 4-6).
- **THE DRIFT is still not endless** and still has no bounties — R17's #1 complaint, untouched.
- **No difficulty tuning.** The dev autopilot cannot dodge the new hazards, so `#autoN` now LOSES
  #18/#19/#20 by design. Nobody has measured where the human curve lands.
- **A bright blue-violet wedge appears in the night/dusk frames** (background hill layer, z=-28,
  brighter than the sunlit rock in front of it). Pre-existing, still the ugliest background thing.
- **The trees are still brown lollipops** and the pebbles grey dots.
- **The upper-middle of the frame is still empty sky** in low flight.
- **Bounties are still hand-authored, not level-aware.**
- **No music variation**, and nothing musical for THE ARC or THE CRUSH.
- **~140 lines of dead `if(false&&idx===N)` legacy layout code** are still in the file.
