# Sheepdog Round-Up - round notes

## Old rounds (summarised)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R12**: the bull, golden fleece, the gale, levels 11-13, the ground
  detail FRAGMENT SHADER, `camClear()`, prize-ewe rosette, tree band.
- **R13/R14**: the magpie (steal minigame), THE RALLY, levels 14-16, dog coat pass.
- **R15/R16**: playthrough polish, THREE-QUARTER chase rig, one-press-to-play,
  THE CALL, minimap wedge, level-select tags.
- **R17**: VISUAL PASS - split-tone grade, palette, bloom, fog, chase-rig axis fix.
- **R18**: THE CREEK (sheep will not cross water, the ford is the only way),
  levels 17-18, the dog rebuilt structurally, sprint streaks, win camera.
- **R19**: FUN AND DEPTH - gate waypoint, per-sheep identity, DOG COATS, the
  long-run sprint, HURRY, the gold CALL, rebuilt level select, `window.__clock()`.
- **R20**: light rig de-blued, screen-constant text pops, crowd rig + lens cull,
  beacon fade, the gateway is not blockable, THE SADDLE, tighter clocks, cohesion
  scales with head count, straw-gold palette, thinner bark waves.
- **R21**: bugs / controls / camera / feel - the bark light stopped blowing the
  dog out, one shockwave instead of six, the chase rig leans toward the animal
  being worked, `camYaw` 6.5 -> 10.5 rad/s, the dog is now a solid animal
  (position push-out), personal space 4.1 m, menu orbit anchored on the clear
  side, leather coat, a CHAIN WINDOW bar.

## Round 22 (this round) - focus: visual quality and art direction
Shot log: title, brief card, 2 s of play, a bark, a 70 s autopilot round (9
shots), the pause card, plus four diagnostic frames while hunting a pale patch
under the dog. **Zero console errors in every pass.**

### The 10 worst problems found this round
1. **The meadow was covered in dark green litter.** A blade is a vertical quad,
   so under a 45-degree sun `dot(N,L)` is ~0.25 where the ground gets ~0.8: every
   one of the 15 000 clumps rendered at a THIRD of the value of the sward it
   stands on. The `GRASS_EM` "self lift" was 0x1e3818 - a hint. The result was
   thousands of dark arrow-shaped specks painted over the field, in every frame,
   and it was the single most placeholder-looking thing in the game.
2. **Bark waves were printed circles, not waves.** `ringGeo` was a
   `RingGeometry(0.93, 1)` - a hard-edged 7%-thick annulus. Scaled to the CALL's
   22 m reach that is a 1.5 m wide flat yellow band sweeping across the bottom of
   the frame. Every CALL and every bark looked like a debug overlay.
3. **The golden fleece had a solid white SQUARE under it.** Same geometry, and
   the fleece's own ring material never carried a map at all once the geometry
   became a quad - a 2 m additive white tile on the grass.
4. **The dog's ground marker was a pale blob on the grass.** Twelve rounds of
   re-solves (dashes -> soft halo -> disc) and every version painted a light
   patch under the animal - the one thing a chase camera must never have.
5. **The dog was still a hole in the picture.** `INK` was 0x33333f and `SOOT`
   (ears, jaw, paws, spine - where the eye goes first) was 0x14151c. The camera
   is always above and behind, so you see the animal's own shadow side: a cut-out
   on a sunlit sward. And the saddle was 0xe8452f at full sun, the most saturated
   pixel on screen, sitting on the player character like a fire-engine backpack.
6. **Trees were placeholder broccoli.** ONE 0.8 m box for the trunk from ground
   to canopy (a smooth pipe with a square flare), five near-identical saturated
   greens, and a single bright 0x8acb4f "top" colour mixed in by height - so no
   tree had an underside, a mid tone or a crown. A row of identical stickers.
7. **The mid-paddock "young saplings" were 9 m slim firs** that capped the top of
   every frame from the chase camera.
8. **The stamina / bark gauges were debug meters**: two full-width gradient pills
   (lime->yellow->orange, then ice blue) with white caps and no frame detail.
9. **The menu / brief / pause cards were flat cream rectangles** with a 2 px
   border - a web form floating over a farm, with no material, no frame and no
   weight; they also had no separation from the meadow behind them.
10. **The whole picture was one hue.** Ground, grass, tree canopy and distant
    hills were all the same saturated green with no value range, so nothing read
    as lit and nothing read as far.

### What changed
- **SWARD LIGHT (1).** `GRASS_EM` is now a real sky/ground bounce, not a hint
  (noon 0x1e3818 -> 0x3d6a2b, and the same ratio at every time of day), and a
  clump is lifted 26% towards the tuft palette (+0.02 lightness) instead of 10%,
  because grass tips catch the light. The field reads as herbage again.
- **REAL SHOCKWAVES (2, 3).** `ringGeo` is now a textured quad with a soft
  radial falloff baked into a canvas (a bright core at r=0.82, feathered both
  ways, plus a wide faint halo). The bark's two waves are additive, 11 m and
  6.5 m, and gone in a third of a second. The CALL no longer paints a 22 m
  circle at all - it is a small halo plus a fan of 14 gold motes thrown out
  towards the flock. The fleece ring got its map back.
- **NO GROUND MARKER (4).** The dog's ring is deleted; `u.ring` is an empty
  Object3D so nothing else breaks, and the facing chevron behind the animal took
  over the old pulse and the stun tint (and is 40% brighter). The dog is readable
  on its own now that the coat is fixed.
- **THE DOG READS (5).** `INK` 0x33333f -> 0x4c4d5c and `SOOT` 0x14151c ->
  0x2b2c36: still black against the sward, but it keeps a lit top plane and the
  ears/jaw/paws stop being holes. The saddle is a working leather copper
  (0xa8542a / 0xc97a3e) with a CREAM PIPING edge - a bright thin line on a dark
  back, which is what makes it read as equipment instead of a red box. The
  neck collar came down to 0xb0402a.
- **TREES REBUILT (6, 7).** `trunkParts()` builds a root flare, THREE tapering
  six-sided trunk segments with a per-segment bark value, a lean, and two bare
  limbs reaching up into the canopy. Five species palettes, each a real three-tone
  set (shade / body / sun-lit crown) with per-tree hue jitter; a shade tree is now
  a dome of low dark lobes with small bright crown lobes on top, so a canopy has
  volume instead of one flat sticker. Inner "saplings" are 2.0-2.7 m instead of
  9 m. (An amber species was tried and cut - at 11% it read as fallen croissants.)
- **GAUGES (8).** Recessed dark tracks with a gold hairline, four etched tick
  marks, a label scrim, a straw-and-ember stamina fill and a pale slate bark
  fill; no more rainbow.
- **CARDS (9).** Every card is now a paper notice: two crossed grain gradients
  over a warm radial sheet, a double gold rule (an inner `::before` frame), a
  deeper drop plus an inner bottom shadow so it sits on the meadow.
- **CHAIN BAR (bonus).** The label sat inside a 9 px bar so CHAIN WINDOW overflowed
  it and the bar read as a clipped strip under the score. It is 13 px now with a
  dark track, a light label and 2 px more panel padding.
- Verified: no console errors in all thirteen passes, including the diagnostic ones
  and two 26-70 s autopilot rounds that penned 3-6 head.

### Still weak (honest list for round 23)
- **The palette is STILL green-dominant.** The lift fixed the litter but the
  frame is meadow-green -> tree-green -> hill-green with only the wheat field and
  the fence for warmth. It needs a real art-direction pass: warmer straw in the
  dry drifts, a cooler blue-green in the far distance, and a couple of non-green
  anchors (stone trough, red barn door, hay bales) placed in the working ground.
- **Tree canopies are still lumpy-spherical.** They read better than R21 but a
  broadleaf should have a flat-ish underside and an irregular outline; the lobes
  are all the same size and all convex. Firs are still cones of stacked blobs.
- **Sheep have no contact darkening.** They have real shadow-map shadows, but a
  soft ambient-occlusion blob under each animal (and under the dog) would stop
  the flock looking like it is hovering by a centimetre.
- **The pause card still covers the dog** (R20 note, untouched) and the card is
  now nicely styled but still dead-centre over the action.
- **The sky is still a flat pale band** at the horizon and the distant farm still
  reads as cardboard cut-outs with hard edges; there is no aerial perspective
  gradient between the paddock, the tree line and the hills.
- **The endgame corner bug is untouched** (R21): the last head still dies pinned
  against the fence with the round timing out.
- **The camera still cannot show a subject that is behind you** (R21).
- **Grass may now be slightly too uniform** close to the camera - the near field
  is a fairly even light green with little large-scale drift. A little more
  macro colour variation would help.
- **Stamina is still almost never spent** (R21): sprint may be too cheap to matter.
