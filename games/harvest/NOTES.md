# Harvest Day - round notes

## Earlier rounds (condensed)
- R1 rules/feel: start screen, fences, collisions, mud, wheat rebuild, grain economy,
  barn guidance, minimap, day timer + ranks, driving feel, audio, camera.
- R2/R4 art + campaign: ACES + bloom, skies, mountains/clouds/pond/windmill, glass HUD;
  level shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups.
- R5-R7 world: slim stalks, bigger plots, neighbour farms + hedgerows, camera rebuilt,
  tuft v3, steering authority, material pass, GL-point dust pool, tilled soil texture.
- R8-R11 content: crows, night stage + headlights + fireflies, 16 levels, windrow mounds,
  real sheaf models, cut milestones, swath snapped to the pass, drill rows, medal chips.
- R12-R13 grade: crop regraded, real time-of-day tinting, sky rewritten, overview became
  an angled drone shot, cumulus clouds, contact shadows, HUD tightened.
- R14 juice: cut VFX rebuilt, off-field boundary fixed, unload tower + dedicated unload
  camera, difficulty raised, HUD restructured, end-game pressure, stars stagger in.
- R15 grade: crop re-registered, windrow re-coloured, dust/chaff darkened, HUD `.pop`
  collision fixed, rank from stars, second hill ring, grain ears stopped casting shadows.
- R16 bugs/feel: crop regraded twice (gold not olive), drill rows made structural,
  three-quarter chase rig, HUD value order, message diet, delivery rebuilt as a moment,
  ragged plot fringe, neighbour fields got real drill rows, intro-cutting bug fixed.

## Round 17 (this round) - focus: VISUAL QUALITY & ART DIRECTION
Shot the menu, first seconds, driving, turning, all three cameras, day/sunset/night,
the yard approach and the overview; read every PNG as a harsh reviewer.

### The 10 worst problems found
1. **The wheat was pale confetti on black soil.** 4096 tufts on a 2-unit grid leave
   real gaps; from the chase camera you looked straight through them at near-black
   tilled dirt, so the "field" was a scatter of bright specks, not a crop.
2. **Everything was over-lit and washed out.** sun 2.05 + hemi 0.52 + fill 0.22
   through ACES at 1.06 exposure clipped every gold surface to white. No contrast,
   no shading, the classic flat tech-demo look.
3. **The sky had no blue and no sun.** The gradient exponent (0.30) put the entire
   visible dome within a hair of the horizon colour - a pale grey band. The sun was
   never in shot and there was no warm side to the sky.
4. **The fog greyed the whole world.** near 250 / far 780 turned the mountains into
   flat white paper cutouts and left a featureless grey haze band on the horizon.
5. **The pasture was a green tablecloth.** One 256 tile stretched over 21 world
   units = no texture at all in frame, one flat saturated green, clashing with the
   gold field and going fluorescent at sunset.
6. **The dirt furrows read as corrugated metal.** At .30/.26 alpha the plough
   striping came through every cut swath as rusty rails.
7. **Sunset turned the wheat to mud and the grass to near-black.** The tint could
   only desaturate the crop; with a low warm sun the canopy lost its gold entirely
   while the sky stayed brilliant orange.
8. **The chase camera fell off the machine in a turn.** It damped its world x/z, so
   a fast turn lagged half a second and the combine slid off the bottom edge.
9. **The barn approach - the climax of every level - framed a roof.** Camera y 24 vs
   a 26-unit ridge: the last 40 m was a top-down view of shingles with a speck.
10. **Bloom caught the clouds and the sun halo**, turning them into blown white
    blobs (worst in the drone shot), and the HUD's hatched "in tank" bar read as
    yellow/black caution tape.

### What changed
- **Canopy floor (the big one).** New `floorMesh`: one flat quad per cell at 45% of
  plant height, tinted a shade darker and less saturated than the ears. The canopy
  is now a continuous golden mass with visible drill rows instead of confetti on
  dirt. Wired into paintWheat / setWheat / the tint list / every needsUpdate.
- **Crop regrade #2**: heads HSL 0.122 / 0.93 / 0.505, stalks 0.108 / 0.82 / 0.235,
  windrow 0.118 / 0.88 / 0.545 - true wheat gold that does not clip.
- **Lighting rebalanced**: sun 1.72, hemi 0.42, exposure 0.98, plus a new warm
  `rim` directional that follows the sky (day 0.36 / sunset 0.62 / night 0.12) so
  props get an edge highlight and separate from the ground behind them.
- **Final grade pass** (ShaderPass after OutputPass): saturation 1.10, contrast
  1.06, warm-highlight / cool-shadow split tone and a soft vignette. Graded in
  tone-mapped sRGB, not linear HDR, so nothing clips.
- **Sky rewritten for depth**: gradient exponent 0.52 (real blue above), a warm
  sun-side wash on the horizon, stronger layered haze. Fog pushed to near 420 /
  far 1250 so the mountain rings keep their shape and colour.
- **Pasture rebuilt**: 512 texture at a 3.7-unit tile with two-scale blade strokes,
  dry drifts and clover specks, on a 120x120 subdivided plane carrying baked
  vertex colour (dry/damp regions), so the ground has areas instead of one tone.
- **Crop glow**: the four crop materials carry a small sky-driven emissive
  (`CROP_MATS`), so the wheat stays gold at sunset and visible at night.
- **Follow rig rewritten in polar space** (azimuth / distance / height damped
  around the machine, shortest-arc): a turn now swings the camera around the
  combine instead of falling behind it, and the machine cannot leave the frame.
- **Yard rig**: inside 48 m of the delivery pad the chase camera eases down to
  12.5 and swings to the side, framing the combine against the barn, silo,
  windmill and GRAIN POINT sign. Verified by shooting the whole approach.
- **Dirt furrows halved** in alpha and softened at the ends.
- **Bloom threshold 0.86 -> 0.93**, cloud emissive toned down, headlight cones
  dimmed 0.26 -> 0.15; goal-bar ghost hatch replaced by a soft gold wash.

### Verified
Zero console errors on every run (menu, `#all`, all cameras, day/sunset/night,
yard approach, level 7). 60 fps in the field and in the yard, 50-57 in the
overview and mid-turn.

### Still weak (start the next round here)
- **The crop is still noisy up close.** The floor fixed the mass, but individual
  tufts are spiky boxes; a softer, rounder ear or a second, shorter "filler"
  blade pass would close it further.
- **Sky band is still pale from the chase camera.** The rig only ever shows the
  bottom ~12 degrees of the dome, so the "nice" upper sky is never seen. The
  horizon colour needs to carry the art direction, or the rig needs a higher
  pitch for part of the time.
- **The distant pasture still repeats.** Vertex colour regions help from above
  but the tile is visible from the ground; it wants a second, larger-scale
  texture or a world-space noise in the shader.
- **The HUD is still a flat dark-green slab** with no material of its own; the
  minimap is a plain yellow rectangle. Next round: real panel treatment.
- **Balance is still unplaytested** - no human has finished a level; the star
  thresholds are guesses.
- **Auto drive has never been exercised** (watchdog, headland turn, tank-full).
- **Sound has never been heard** (headless).
