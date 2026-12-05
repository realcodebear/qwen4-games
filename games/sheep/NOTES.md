# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  hill bands, crop fields / woodland / haystacks / barn / windmill, glass HUD +
  minimap, hearts / BAA / dust on penning.
- **R3 - content**: 10 levels with a curve (Sunny Meadow -> Grand Final), rams,
  crows, wolves, lambs, prize sheep, mud, chain bonus, hit-stop / shake /
  vignette / toasts, victory camera, `#all` unlock, save file.
- **R4/R5**: Neutral tone mapping, collie rebuild, ground cover rewrite, warm
  wool palette, guidance everywhere, herding fixes, audio bed, loop polish.
- **R6 - bugs / controls / camera**: warm charcoal dog + red bandana, clouds
  pushed out and made emissive, ground cover thinned, minimap zoom-to-fit and
  sizing fixed, soft shadows, gate beacon toned down, real night, crows kept out
  of the camera sphere, camera pulled back / raised with instant yaw, tighter
  bark rings.

## Round 7 (this round) - focus: art direction
Zero console errors. Verified with shot.mjs: title, level select, brief, first
seconds of play, walking, sprinting, bark, mid-round, the Grand Final at night,
the win card and the fail card.

### The 10 worst problems I saw at the start of the round
1. **The meadow was a flat plastic sheet.** One saturated green over 300 m with
   no surface detail at all - a pure Lambert plane with vertex colours.
2. **Grass read as scattered litter.** Even after R6, individual thin dark
   blades fanned out radially, so every tuft was a little green claw mark on the
   ground rather than grass.
3. **Flowers were white paper scraps.** Cream / white 0.19 m discs, brighter
   than the grass, scattered as loose dots.
4. **The dog was a badger with a saddlebag.** A full-width white rump panel plus
   a white dorsal stripe turned its back into a white rectangle; no ears, so
   nothing said "collie" from above or behind.
5. **Sheep were white cartons on legs.** The "fluff" bumps were the same size as
   the body corners and sat inside the outline, so the silhouette never changed.
6. **Every hard edge was a hard edge.** Sharp cubes lit by one directional light
   are flat coloured rectangles - the single biggest reason the whole scene
   read as placeholder rather than a toy farm.
7. **The HUD was floating junk.** The clock, the yellow fuse bar and the two
   direction pills were three unparented objects hovering over the sky; the
   minimap label sat on top of the disc; the stamina bars were clipped at the
   screen edge with the icons over the labels.
8. **Every menu blurred the entire game.** A full-screen `backdrop-filter` on
   `#overlay` softened the whole 3D view into an out-of-focus mess, so the title
   and level select looked like a broken render.
9. **The night sky was full of dead pixels.** `THREE.Points` without a map draws
   hard squares; nine white squares hung over the Grand Final.
10. **Daylight grey hills under a midnight sky.** The night hill bands stayed
    far brighter than the sky, which read as a rendering bug, and the crop
    fields were a uniform yellow waffle.

### What changed
- **Ground**: new palette (deep shade green -> sward green -> sun-bleached straw
  instead of three yellou-greens), a very-low-frequency fbm drift so whole
  corners of the field are a different value, and a **code-built tiling detail
  texture** (soft blotches + 2600 fine grass strokes, tiled 110x) multiplied
  over the vertex colours. The field finally has a surface.
- **Grass rebuilt twice**: clumps of 7-11 blades, all leaning the **same way**
  (prevailing wind) instead of fanning radially, wide soft blades, colour lift
  cut to 0.26 so grass is a texture and not an object, density raised to 4600
  clumps in fbm drifts, plus dry straw seed-head wisps only in dry drifts.
- **Flowers**: 7 tight single-colour drifts of buttercup / amber / orange, heads
  a third smaller on taller stems.
- **`rbox()` / `rboxGeo()` helper** (RoundedBoxGeometry, cached): now used for
  every sheep, every dog part and every tree leaf clump. Soft edges catch a
  highlight and the placeholder look is gone.
- **Sheep**: rounded body, 15 randomly rotated fluff puffs that all break the
  silhouette, saddle marks lowered onto the wool.
- **Dog**: proper collie read - black saddle over the back, one smaller cream hip
  patch, small white belly / rump / tail brush, **pricked dark ears**, red
  bandana kept as the locator. Reads as a dog from behind, above and the side.
- **Trees**: five species tints (olive / deep green / yellow-green) instead of
  twelve identical broccolis, rounded leaf blobs.
- **HUD**: clock + fuse + both direction pills are now one glass panel; the
  minimap is a real disc with a ring and its label in a pill underneath;
  stamina / bark live in one rounded panel.
- **Menus**: `#overlay` backdrop-filter removed, replaced by a scrim. The farm
  behind the title is sharp now.
- **Sprint streaks**: fine white conic scratches replaced by a soft warm edge
  wash outside a 52% ellipse.
- **Night**: round additive star sprites, hill bands pulled towards the fog
  colour and dimmed, and **every wool material** gets a warm emissive lift at
  dusk / night so the flock you are counting does not turn into grey boulders.
- **Crop fields**: a ploughed soil slab per field plus thinner, taller, tilted
  stalks at a tighter pitch - a ragged golden mass instead of a waffle.

### Still weak (honest list for round 8)
- **Grass is better but still individual marks.** The right answer is probably a
  shader-driven ground (grass colour mixed in the fragment shader with a
  wind-animated blade normal) or a real instanced-blade system with LOD, rather
  than thousands of little boxes. This is still the top art problem.
- **No colour grade / post chain.** Only Neutral tone mapping + a weak bloom.
  A subtle warm lift, a touch of contrast and a cheap SSAO / contact darkening
  under the animals and trees would tie the whole picture together.
- **Shadows are still single-source and hard-ish.** No ambient occlusion, so the
  sheep and the dog float slightly on the grass and trees have no ground contact
  darkening.
- **The sheep are still one shape.** Twelve identical silhouettes with different
  wool tints; no ewe-with-lamb, no heavy-fleece vs shorn variation, no per-sheep
  size.
- **The horizon is still paper.** The hill bands are flat instanced cones with no
  texture, no tree-line silhouette and no aerial-perspective gradient at the
  base.
- **The mud patches are still hard-edged discs** in the world (they only read on
  the minimap).
- **No music.** Ambience and stings only.
- **Levels 7-10 have still never been played through.** shot.mjs cannot herd, so
  the pars are unmeasured and the difficulty curve is guesswork.
