# Harvest Day - round notes

## Earlier rounds (condensed)
- R1 rules/feel: start screen, fences, collisions, mud, wheat rebuild, grain economy,
  barn guidance, minimap, day timer + ranks, driving feel, audio, camera.
- R2/R4 art + campaign: ACES + bloom, skies, mountains/clouds/pond/windmill, glass HUD;
  level shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups.
- R5-R7 world: slim stalks, bigger plots, neighbour farms + hedgerows, camera rebuilt,
  tilled soil texture, steering authority, GL-point dust pool.
- R8-R11 content: crows, night stage + headlights + fireflies, 16 levels, windrow mounds,
  real sheaf models, cut milestones, drill rows, medal chips.
- R12-R13 grade: crop regraded twice, real time-of-day tinting, sky rewritten, overview became
  an angled drone shot, cumulus clouds, contact shadows, HUD tightened.
- R14-R15 juice + grade: cut VFX rebuilt, off-field boundary fixed, unload tower + camera,
  HUD restructured, end-game pressure, dust/chaff darkened, grain ears stopped shadowing.
- R16 bugs/feel: crop regraded twice, drill rows structural, three-quarter chase rig,
  delivery rebuilt as a moment, ragged plot fringe, intro-cutting bug fixed.
- R17 art direction: canopy floor quad per cell, lighting rebalanced + warm rim light,
  sky gradient rewritten, pasture rebuilt, follow rig in polar space, bloom threshold up.
- R18 content: TUMBLEWEEDS (pooled instanced hazard), THE RIVAL FARM (clone combine,
  race bar, minimap ring, OVERTAKE banner), levels 17-21.
- R19 fun/depth: BONUS CONTRACTS - two deterministic side goals per field, live HUD
  block, banner + chime + payout on the win panel, best count per field on the card.
- R20 layout + rig: start screen rebuilt to fit 720p, chase rig lowered 4x closer,
  hero light + per-panel emissive on the combine, crop AO ramp lifted, 60 fps restored.
- R21 THE CROP REBUILD: crossed vertical cards with a painted 34-blade canvas texture.
  Fixed the black half, the distant speckle, the plywood fringe, the windrow, the
  near-black stubble. HUD compacted, level names no longer clipped.
- R22 art direction pass: chaff rebuilt as tumbling hair-thin slivers, sunset split into
  warm light / cool shadow, the barn got a real pitched roof, the HUD was re-skinned as
  warm barn wood, mountains got baked gradients + snow caps, hero lighting on the combine
  rear, three crop colour drifts, pasture patches, tamed sheaves, deeper sky, menus
  re-skinned, night headlights toned down.
- R23 content: SUPPLY CRATES (turbo / magnet / spare grain, instanced, gem + glow column),
  BLITZ score-attack mode, HEXAGON field shape, five new fields (22-26), crow wings fixed,
  contracts extended to crates + blitz, menu grid reflowed.
- R24 THE STORM: a moving rain cell with a centre/radius/velocity that lodges the crop it
  passes (new LODGED crop state: tipped, squashed, wet khaki, 45% tank fill, 75% score),
  telegraphed on the HUD and minimap, grip loss + wind shove + travelling gust shader,
  cloud discs + slanted rain streaks + branching-free bolt + thunder + cold full-screen
  flash, a "lodge less than X%" contract, three storm fields (27-29), targets discounted.

## Round 25 (this round) - focus: full playthrough polish, frame rate, rough edges
Played 20 PNGs: menu, first 5 s of level 1, follow / overview / cinematic, mid-cut,
the barn approach, the win panel, the lose panel, level 29 at night, crow field.

### The 10 worst problems found
1. **The game ran at 30-46 fps the moment the player cut anything.** Measured
   1,161,581 triangles per frame. The windrow ridge was 31 boxes (372 tris) living in
   the SAME 4096-instance mesh as the standing crop, so every uncut cell shipped a
   zero-scaled copy: 4.6 M vertices/frame for geometry nobody could see.
2. **The barn had no gable wall.** The pitched roof floated over an open triangle, so
   from the yard and the overview you looked straight up under the rafters into a black
   void at the top of the landmark. Visible in four separate screenshots.
3. **The camera ended up INSIDE the combine at the barn.** The yard rig parks the lens
   on a fixed point beside the grain tower; driving up to the barn put that point in
   the cab. The last 20 m of every level rendered as a close-up of the tank roof with
   the header off screen.
4. **The crop was one flat sheet of yellow foam.** 24 rounds of regrading had squeezed
   every cell into a 0.05-wide lightness band, and the "patchiness" drifts were 150-370
   units long while the chase camera only sees ~60 units. The variation existed and was
   simply invisible. Open since R21.
5. **A finished pass did not read as finished.** Stubble was the same gold as standing
   crop, so the cut line was only legible as a jagged edge.
6. **Crows were black slabs with a black smudge under them** (open since R18): a
   0x14171d body, a real cast shadow AND a painted ground blot stacked on top of
   each other.
7. **The menu itself ran at 39 fps** - the adaptive fix that was needed for the field
   was needed on the showcase orbit too.
8. **Frame rate collapsed in the barn yard** (41 fps parked at the grain point) and in
   the night overview; there was no safety net for the fill-rate hot spots.
9. **No test hook.** Every round has been guessing at state because the module exposes
   nothing readable to a headless browser.
10. **Draw calls are still 600-1100.** Not yet the bottleneck, but the night overview
    hit 1145 and it is the next thing that will bite.

### What changed
- **THE WINDROW REBUILD (the big one).** The ridge is now a real swept shape - a
  6-point profile extruded down the pass with tapered ends and 6 loose strands -
  40 triangles instead of 372, and it looks better (a smooth straw ridge instead of
  a heap of loose slats). Instances are **PACKED**: `windAdd` / `windRemove` keep
  slots 0..windN-1 holding exactly the cells that were cut, `windMesh.count` is the
  real workload, and `windClear` resets it per level. Locust strips swap-remove their
  windrow. **1.16 M triangles/frame became 146-180 k, and cutting no longer costs
  any frame rate at all.**
- **Barn gables**: two extruded triangular gable walls, rake trim boards down both
  slopes and a framed hayloft door on the front. The black void is gone.
- **Camera standoff**: a hard minimum of 17 units from the machine (and 8.5 up) applied
  to every non-overview, non-unload rig, re-seeding the polar chase from there. The
  machine can no longer be clipped by the camera in any situation.
- **Crop regrade #4**: the colour spread is now wide enough to see - hue swings a
  twentieth of the wheel across the plot, lightness runs 0.32 (row trough) to 0.72
  (crest), and the three drift frequencies were multiplied 3-4x so patchiness happens
  at the scale the player actually looks at. The field finally has drifts, rows and
  depth instead of one yellow mat.
- **Stubble is now pale bone straw** (lightness 0.47, saturation 0.30-0.44) against
  gold standing crop: a finished swath reads as a light lane from the cab.
- **Crows**: blue-slate plumage that catches the sky light, a cream underside that
  flashes with every flap, real shadow casting OFF (the soft ground blot is the
  readable one).
- **Adaptive resolution**: render scale tracks the measured fps, dropping in 0.15
  steps to 0.7 under 50 fps and climbing back above 58. Menu, play, all cameras.
- **`window.__dbg()`**: a read-only run snapshot (fps, js ms, level, % cut, tank,
  delivered, clock, camera, draw calls, triangles, % lodged) used to verify every
  claim above. `window.DBG` (win/fill/go/tp) already existed and was used for the
  win and lose panels.

### Verified
Zero console errors on every run: fresh load without `#all`, `#all`, menu -> level 1
driven -> overview -> Esc back to menu, level 1 won (3 stars, Next/Replay/Fields),
level 29 boot + night + lose panel ("DAYLIGHT RAN OUT", Try again / Fields), level 5
crow field, 20 s of auto drive. 60 fps in menu, follow, overview and while cutting.

### Still weak (start the next round here)
- **The picture is still "stylised blocks", not art-directed.** The sky is a washed
  grey-blue with a hard band where the grass meets the tree line, the mountains are
  flat polygons, and the daylight look has almost no blue in it. This is the biggest
  remaining gap and nobody has attacked the sky since R22.
- **Draw calls 600-1100.** The fence, bales, trees, hedgerows and yard props are all
  individual meshes. Merging the static world into a handful of buffers is the next
  real perf win and would buy headroom for the adaptive scaler to sit at 1.0.
- **Auto drive still ignores crates, blitz and the storm** (open since R24) - a demo
  run never shows the R23/R24 layers.
- **The bolt is a straight-ish white pole** with no ground light (open since R24).
- **The crop is still one painted blade texture** (open since R21); drill rows are a
  colour band only, invisible from directly above.
- **Chaff still reads as flat plates** at close range rather than hair-thin slivers,
  and the windrow ridge is quite low - from the follow cam a finished pass is more
  "pale stubble" than "ridge of straw".
- **Balance is still unplaytested by a human.** The 45% damp yield, the 20% lodge cap
  and the 13% target discount are all guesses. Sound has never been heard (headless).
- **No windrow/baling payoff**: the straw you leave behind is still decoration.
