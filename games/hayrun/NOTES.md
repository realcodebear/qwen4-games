# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** campaign: 8 contracts (quota + clock + load), score/combo, stars + best score in
localStorage, level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving
combo, hit-stop, floating score, rain/fog/night looks, river valley + bridge, landmarks.
**R5** fixed the runaway score / invisible stars bug, rebuilt the night contract and the river,
pulled the camera back, re-textured bales/road/grass, wooden toast pill, menu fixes.
**R6** golden bales, camera re-framed, lit-tinted grass, distance score, new delivery crane camera,
fail-card time, clocks loosened, start swoop, load feedback.

## Round 6 (summary) - bugs, controls, camera, game feel
Golden bales (they no longer read as timber), camera pulled back to 24 m / aim 17 m down the road,
grass re-tinted, distance score from the first metre, quota box re-worded, new delivery crane camera,
fail card records elapsed time, clocks loosened ~18%, start swoop + GO! pop, straw off a sliding
load, floating text raised clear of the cab.

## Round 7 - focus: art direction (lighting, colour, HUD)

### The 10 worst problems found by playing it
1. **Grass tufts were unlit `MeshBasicMaterial`** - they were *brighter* than the lit ground, so
   every meadow frame was covered in glowing green scribbles / paint splatters.
2. **No lighting contrast at all.** hemi 1.0 + fill 0.7 + sun 2.9 with ACES flattened everything:
   no shape on the trees, no readable shadow under anything, the whole farm looked like a table.
3. **The hero rig had no contact shadow.** Its sun shadow always falls behind the trailer, out of
   frame, so the tractor and trailer looked like they were hovering.
4. **The ground was one flat sheet of neon green.** The patchwork quilt of crops was invisible and
   the ground texture was so subtle it added nothing at 10 m vertex resolution.
5. **Wheat fields read as static noise** - thousands of separate thin spikes, not a crop.
6. **Trees were one flat mid-green each**, no tonal ramp, so a canopy was a blob; and some were so
   bright lime they looked plastic next to the turf.
7. **The sky/horizon was a grey wash**: the blue came in too slowly, the haze band was too wide, and
   the far hill rings were fogged to a pale grey smear with no depth.
8. **The HUD was five disconnected panels** of different sizes with 8 px letterspaced labels; the
   score plate floated under the dial like an afterthought and the progress bar was a separate box.
9. **The road was a paper strip** with a hard cut edge into the grass - you could not read where the
   track ended, especially off-road.
10. **Night headlights were a coloured fireball.** The hot spot + additive cones + bloom produced a
    red/green blob across the road in front of the cab, the worst-looking frame in the game.

### What changed
- **Grass and flowers are lit now** (`MeshLambertMaterial` + a small emissive floor that follows the
  time of day), tufts made shorter and denser near the verge with a power-curve falloff, and the
  whole meadow re-tinted. The scribbles are gone.
- **Lighting rebuilt for contrast**: hemi 1.0 -> 0.8 with a darker ground bounce, fill halved, sun
  up, exposure per level raised to compensate. Tree, fence and post shadows now read clearly and the
  farm has shape again.
- **Contact-shadow pools under the tractor and the trailer** (soft radial-gradient quads parented to
  the rig, faded at night) so the vehicle is always grounded.
- **Ground**: palette de-neonised and harmonised, a broad colour "drift" added on top of the crop
  quilt, a darker band beside the road, and a much stronger ground texture at a 6 m repeat.
- **Wheat** stalks are now as wide as their spacing, so a field reads as a golden mass with plough
  striping instead of static.
- **Trees**: 4-block canopies with a 0.7 -> 1.2 tonal ramp, a wider hue palette (including two
  yellow-greens and a blue-green), a warm `FOLIAGE_BASE` multiplier, darker bushes, lighter pines,
  and hedgerow trees pushed to 12-17 m off the road so a canopy never crowds the frame.
- **Sky**: the blue comes in much faster, the haze band is tighter and squared off; the far hill
  rings are unfogged with baked-in haze colours, so the horizon has three readable depths.
- **Grade pass**: split tone (cool shadows / warm highlights) + a gentle S-curve + more saturation.
- **Road**: a raised dirt berm lip runs down both sides and the roadside stones are denser, so the
  track has an edge.
- **HUD**: the contract bar and the progress bar are now one panel (same width, shared corners), the
  score plate is dial-width and tucked under it, all the 8 px labels are 9-10 px, warn/toast moved
  clear of the new stack.
- **Night headlights**: hot spot replaced with a soft wide low-penumbra beam, the additive cones are
  gone. No more fireball.

### Still weak (start the next round here)
- **The trees are still boxes.** The tonal ramp helps, but a canopy is four stacked cubes; a real
  silhouette (tapered, irregular, with a few leaf clusters) is the next big look jump.
- **The shadow sides of everything go navy.** The cool-split-tone plus a blue hemi is still too
  strong on the unlit faces; it needs a warm bounce from the ground instead.
- **Contact shadows are guesswork**: fixed quads under the rig, so they do not respond to hills,
  jumps or the sun angle, and they are still too subtle on bright dirt.
- **One route for all 8 contracts** (unchanged since round 5) - the biggest depth gap in the game.
- **Rain is still round white blobs**, and mud still has no ruts / drag / sound of its own.
- **The camera still jumps high** when the rig ducks under a canopy (seen when warping into a
  hedgerow); it should slide, not crane.
- **Perf unverified** outside headless: 10k grass instances, 220 individual particle meshes (each
  its own draw call - they should be one InstancedMesh), plus the composer.
- Sound has never been heard; balance has never been played by a human.
