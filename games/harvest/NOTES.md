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
- R20 layout + rig: start screen rebuilt to fit 720p, chase rig lowered 4x closer,
  hero light + per-panel emissive on the combine, crop AO ramp lifted, 60 fps restored.
- R21 THE CROP REBUILD: crossed vertical cards with a painted 34-blade canvas texture
  (replaced ~216-triangle box tufts - 20x cheaper and it finally read as wheat).
  Fixed the black half (forceUpNormal), the distant black speckle (no mipmaps),
  the plywood fringe, the floorboard windrow, the near-black stubble.  HUD compacted,
  right-hand buttons collapsed into one card, level names no longer clipped.

## Round 22 (this round) - focus: visual quality and art direction
Played: menu -> level 1 -> drive/cut/turn -> follow, overview, cinematic -> day,
sunset, night.  14 PNGs read as a harsh reviewer.

### The 10 worst problems found
1. **Chaff read as litter.**  Straw was a `0.86 x 0.15 x 0.15` box scaled up to
   ~1.1: a fat dark-brown matchstick.  Dozens littered the field in follow view
   and were pure black rectangles at night.  The single ugliest thing on screen.
2. **Sunset was ONE hue.**  `tint:[1.02,.86,.70]` multiplied every material and the
   ambient was warm pink too, so gold crop, green pasture and brown mud all
   collapsed to orange.  Flagged in R21, never fixed.
3. **The barn was a low-resolution sprite.**  The gable was six stacked slabs -
   a literal 6-step staircase in a pale grey-blue roof that blew out to white.
   The game's main landmark looked like torn paper.
4. **The HUD panel was a black debug box.**  Near-black green card, dim grey
   labels (`#8fa882`, `#9fb392`), unstyled-looking checkboxes.  Flagged R21 and R22.
5. **Mountains were flat grey cardboard** - five-sided cones, one flat colour,
   hard silhouettes pasted on the sky.
6. **The combine's rear was a black lump.**  The chase camera only ever sees the
   back, and every rear panel was `matGreenDark`/`matDark`.  The hero object had
   no readable silhouette.
7. **The crop was a uniform yellow mat.**  Every cell sat in a narrow colour band,
   so from the chase camera the plot had no patches, no drifts, no depth.
8. **The pasture was acid-green felt** - `#6ea63f` tiled with nothing to break it.
9. **Golden sheaves were glowing orange lamps.**  Flat `0xffc21e` + hot emissive
   + a 0.6-opacity additive halo quad, so they read as chess pieces with lamps.
10. **The day sky was a pale grey wash** and the start card was a flat green slab
    that clashed with everything else in the game.

### What changed
- **Chaff rebuilt.**  Straw is now a `0.075 x 0.075 x 1.5` hair-thin sliver that
  tumbles on all three axes, brighter gold, self-lit so it never goes black;
  spawn speeds/sizes/lifetimes retuned so it arcs out of the header instead of
  littering.  The pool went 820 -> 900 for the same cost.
- **Sunset split into warm light / cool shadow.**  Tint eased to `[1,.93,.85]`
  and the hemisphere light flipped to a cold blue-violet (`0x6d7fc4` / ground
  `0x3d4a52`).  Overview at sunset now reads as gold crop, dark pasture and
  blue-violet peaks instead of one orange wash.
- **The barn got a real pitched roof**: two sloped slabs, eave fascia, barge
  boards following the slope, a ridge cap, and a dark warm slate roof material.
  It now reads as a barn from follow, overview and cinematic.
- **HUD re-skinned as warm barn wood**: `rgba(78,60,30,.62) -> rgba(28,22,12,.80)`
  with a gold top rail; labels, rows, medal chips, contract boxes and the
  minimap frame all lifted to cream/gold.  Contracts read as a goal list, not
  a settings dialog.
- **Mountains**: 7-sided cones with a baked vertical gradient (hazy foot -> rock
  -> a small snow cap) in vertex colours, plus the same treatment on the nearer
  hills.  Tone was walked back after the first pass blew them out white.
- **Hero lighting**: a second cool `heroKick` light draws an edge along the
  roofline and header; the rear panels, rear platform, mudguards, chaff spreader
  and tailings deflector were recoloured off the near-black materials, and the
  green paint itself was deepened so it no longer blows out under the hero light.
- **Crop colour**: a third, much wider drift (`g3`) now swings hue *and*
  lightness across the plot, so there are real pale-gold and deep-amber patches.
- **Pasture**: drier base green plus sixteen large soft radial patches (mown
  strips, dry drifts, hollows) baked into the tile.
- **Sheaves**: pale straw body, low emissive, halo ring 0.5 -> 0.20 and the
  crossed glow quads 0.6 -> 0.28.  They are wheat bundles that catch the light.
- **Sky**: taller blue falloff and tighter haze bands so the dome has volume
  instead of being one pale band.
- **Grade**: saturation 1.10 -> 1.22, contrast 1.06 -> 1.09, warm highlight up.
- **Menus**: card and level tiles re-skinned to the same warm wood language,
  twenty "locked" captions replaced by the padlock alone, overlay dim warmed
  from green-black to amber-brown (fixes the R21 "muddy brown win panel").
- Fence recoloured from near-white plastic to weathered cream.
- **Night headlights tamed.**  Found on the last pass: the point lamp (95) +
  additive ground patch (0.55) + 0.72 bloom fused into one blown white flare
  whenever cinematic put the camera near the header.  Lamp 95 -> 48, patch
  0.55 -> 0.34, cone 0.26 -> 0.18, night bloom 0.72 -> 0.52.

### Verified
Zero console errors on every run: menu, level 1 driven and cut, follow /
overview / cinematic, day / sunset / night, menu re-open.  60 fps in follow and
cinematic, 45-58 in overview.

### Still weak (start the next round here)
- **The crop is still the weakest surface.**  From follow it is a continuous
  canopy but it is uniform - the painted blade texture repeats identically on
  every cell and the drill rows do not read at the chase angle.  Two extra
  blade textures chosen per cell, or a per-cell UV offset, is the fix.
- **The windrow still reads as a stack of dark slabs** in cinematic; it needs
  to be a soft golden ridge, not nested boxes.
- **No plot-edge cue.**  Drive onto the headland and the crop leaves the frame
  with no warning.  Still open since R21.
- **Trees and hedgerows are cheap low-poly cones/blobs**; they are the last
  obviously-placeholder thing in the frame.
- **The contact shadow blob is barely visible** now that the scene is brighter;
  the combine still sits slightly light on the crop.
- **Auto drive still ignores contracts**, so a demo run never shows the R19 layer.
- **Balance is still unplaytested by a human**; contract points, star thresholds
  and the rival rate are all guesses.  Sound has never been heard (headless).
- Crop cards have **no mipmaps**, so there is some shimmer at the horizon in
  overview.
