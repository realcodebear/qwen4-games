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
- R12-R13 grade: crop regraded, real time-of-day tinting, sky rewritten, overview became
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
- R20 layout + rig: start screen rebuilt to fit 720p (7-column grid, no clipping),
  chase rig lowered 4x closer, hero light + per-panel emissive on the combine,
  crop AO ramp lifted, 60 fps restored.

## Round 21 (this round) - focus: bugs, controls, camera, game feel
Played: menu -> level 1 -> drive/cut/turn -> overview -> cinematic -> day/sunset/night
-> win panel.  Read every PNG as a harsh reviewer.

### The 10 worst problems found
1. **The crop was a bed of fallen leaves, not wheat** - the fourth regrade that had
   not worked.  Diagnosis by hiding meshes one at a time: it was never the colour.
   A tuft was 11 fat 0.15-wide boxes over a 0.4 radius, then the instance scaled it
   3.4x in X/Z, so every "plant" was **2.7 units wide and 1.1 tall** - a squat mat
   of plates with seven near-horizontal leaf plates lying on top of it.
2. **A hard black diagonal seam split the field in two** from the chase camera.
   Half the canopy rendered pure black.
3. **Distant crop turned into black confetti** (mipmapped alpha-cut cards).
4. **The plot-edge fringe rendered as solid plywood sheets** - it shared the card
   geometry but still had the old untextured material.
5. **The windrow read as corduroy floorboards** running down the field, worst at night.
6. **Cut stubble was near-black** (COL_CUT was a soil tone at lightness 0.085) so a
   finished pass looked like a hole in the ground.
7. **The HUD panel ate a quarter of a 720p frame** and the right edge was three
   loose button groups with no hierarchy.  Two rounds in a row flagged, never done.
8. **Six of the twenty-one level names were clipped** on the very first screen
   ("7. Farmer's L" was literally truncated in the source data).
9. **Sunset overview had no value separation** - crop, pasture and barn were one hue.
10. **Stubble was still 1.2 units tall** after the card swap (scaled by the old
    box-tuft numbers), so cut lanes looked like short hedges.

### What changed
- **THE CROP WAS REBUILT (the big one).**  Every cell is now a set of **crossed
  vertical cards** (3 for stalks) carrying a **canvas texture of 34 painted wheat
  blades** with alpha-cut silhouettes, tapered bases, curved leans, and grain heads
  with kernels and awns painted on the tall stems.  Local card is 1.0 x 2.4 with
  the pivot at the base and a baked 0.66 -> 1.18 base-to-tip ramp; instance scale
  is now 2.35-2.9 wide x ~1.9 tall, so a clump is an upright plant that still
  overlaps its neighbours.  6 triangles per instance instead of ~216 - the field
  got roughly 20x cheaper and reads as a crop from follow, overview and cinematic.
- **The black half fixed.**  A DoubleSide material flips the shading normal for
  back faces; with the canopy that meant every card seen from behind pointed at
  the ground.  `forceUpNormal()` patches the fragment stage to `normal = (0,1,0)`
  for all four crop materials, so the canopy shades as one lit mass.
- **The distant speckle fixed.**  Mipmaps average a thin blade with the transparent
  black around it, so every distant texel came out dark.  The crop textures now
  have no mipmaps (LinearFilter) - affordable at 24k triangles.
- **Grain heads painted into the stalk card.**  A separate ear card z-fought the
  stalk card and speckled the canopy; the ear mesh is retired (`visible = false`,
  the rest of the game still writes its matrices) and the ears live in the texture.
- **Card normals, floor, stubble and fringe.**  Fringe got the painted material;
  the canopy floor dropped to just above the soil and back up to a wheat tone
  (it is what you see *between* cards, so it must be wheat, not soil); stubble is
  the same card squashed to 0.36-0.58 with a pale-straw tint.
- **Windrow rebuilt** as a rounded ridge: nested tapered slabs with falling-away
  ends plus 26 strands thrown at random angles.  No more floorboards.
- **HUD compacted ~25%** (padding, title, rows, bars, min-width) and the three
  right-hand groups became **one CAMERA/TIME-OF-DAY card + one utility group**.
- **Level names**: tiles wrap instead of clipping; "Farmer's L" -> "Farmer's Lot".

### Verified
Zero console errors on every run: menu, level 1 driven and cut for 10 s, follow /
overview / cinematic, day / sunset / night, win panel.  60 fps in standing wheat
in follow and overview (was 36-52 before the card swap).

### Still weak (start the next round here)
- **The win panel background goes muddy brown** - the dim + sunset grade on the
  new crop loses the gold.  The panel backdrop wants a warmer, less grey dim.
- **Sunset in FOLLOW is still one hue** over crop and pasture (the overview grade
  is fine; the low camera is not).
- **No plot-edge cue.**  Drive onto the headland and the crop leaves the frame with
  no warning.  Still needs an on-ground edge decal or a "back to the crop" arrow.
- **The combine's rear panel is still very dark** and the red header never reads
  from directly behind; the hero object is lit from the front only.
- **Auto drive still ignores contracts**, so a demo run never shows the R19 layer.
- **Balance is still unplaytested by a human**; contract points, star thresholds
  and the rival rate are all guesses.
- **Sound has never been heard** (headless).
- The crop is now continuous but **slightly uniform up close** - the painted blade
  texture repeats identically on every cell, which may want a second texture or a
  per-cell UV offset once everything else is done.
- Crop cards have **no mipmaps**, so there is some shimmer at the horizon in
  overview; an anisotropic 4-level mip with a padded/expanded blade would be the
  correct fix if it ever matters.
