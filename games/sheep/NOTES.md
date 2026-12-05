# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - content**: 13 levels with a curve, rams, crows, wolves, lambs, prize
  sheep, mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R4 - R7**: neutral tone mapping, collie rebuild, ground cover rewrites,
  warm wool palette, herding fixes, real night, camera pull-back, rbox on every
  animal, five tree species, HUD panels.
- **R8 - new content**: the **bull** (rear tell -> charge, bark to swerve),
  **golden fleece** pickups, the **gale** (wind, rain, lightning), levels 11-13.
- **R9 - juice / readability**: grass rebuilt as tapered blades, dog scaled up,
  grass kick-up when running, shake + hit-stop on penning, bulls pick a victim,
  orange danger ring, rain retuned, last-15 s tension audio.
- **R10 - full playthrough polish**: 13 levels verified error-free, sward grass
  (15 k clumps), soft ground decals for the pen floor, contact blobs under every
  animal, countable stars, round-name minimap label, lantern moved off the PEN
  sign, time-of-day rain, tighter fleece, bull onboarding toasts.

## Round 11 (this round) - focus: bugs, controls, camera and game feel
Shot log: title, brief, first seconds, sprint, bark, mid-herd (5/6), level 8,
level 13 (night), wolf round (dusk), level select, win card, all 13 levels in
one pass. Zero console errors throughout; 57-60 fps in headless Chrome.

### The 10 worst problems at the start of the round
1. **The trodden trail was a striped rug.** R10 softened the trail edge, but the
   dirt band, the mud and the speckle were all baked per VERTEX on a 1.8 m mesh,
   so a 3 m gradient was sampled at 1.8 m spacing. The path rendered as hard
   diagonal bands with stair-stepped edges - the ugliest thing in the frame.
2. **The chase camera sat too low and too close.** At 8.3 m up / 12.8 m back the
   dog's own back took a third of the screen and the flock was behind it.
3. **The camera drove through geometry.** Fence posts, pen rails and tree trunks
   regularly ended up across the middle of the screen, worst at the gate.
4. **The player reticle was a 2.5 m pale dashed disc** - it read as a bald patch
   of grass and told you nothing about which way the dog was facing.
5. **"WOOF!" was a metre-tall sprite parked on the dog**, blanking out the middle
   of the screen and the flock you were watching with it, every 1.5 s.
6. **Sprinting had almost no feedback** - the speed wash was so faint it might as
   not exist, and the dust puff was one small box.
7. **The dog disappeared in a heap of sheep** (and at night it was the BRIGHTEST
   cream object on the field, i.e. a sheep).
8. **The prize ewe wore a flat blue slab** on its back and two blue plates on its
   face. From the chase camera it read as a rendering bug, not a prize.
9. **The meadow grass still read as scattered dark scraps** - the tuft colour lift
   was too strong against the ground, so 75 k instances looked like litter.
10. **The last sheep of a round is a 60 s chase** - it runs at max speed into a
    far corner and the round stops being fun (seen in the autoplay log: 5/6 at
    30 s, then a minute of chasing one ewe at (-30, 30)).

### What changed
- **Ground detail moved into the fragment shader** (`groundMat()` /
  `groundU`, injected into `MeshLambertMaterial` via `onBeforeCompile`). Only the
  low-frequency macro palette stays in the vertex colours; the trail distance,
  the edge wobble, the ruts, the mud pools and a two-octave per-pixel sward
  texture are all evaluated per pixel from the world position. `syncGroundUniforms()`
  feeds the 7-point trail polyline and up to 8 mud pools as uniforms on every
  level build. This is the single biggest change of the round: the banded rug is
  gone, the path has a soft organic edge and a hint of wheel ruts, and the field
  has real surface texture at every distance.
- **Chase camera rebuilt**: 9.9 m up / 13.9 m back (was 8.3 / 12.8), so you look
  over the dog at the flock. New `camClear()` walks the boom from the dog towards
  the eye point in 10 steps and keeps the furthest point that is not inside a
  fence, a pen rail, a race wall, a tree trunk or below the terrain - the camera
  now pulls in instead of pushing through.
- **Player marker replaced**: a tight 2.05 m warm arc plus a **gold chevron on the
  ground behind the dog pointing where it faces** (placed behind so the body never
  hides it), which flares on every bark.
- **WOOF! shrunk to 46 % and given a fast fade** (0.5 s life, 2.4x fade rate),
  lifted to 3.3 m and pushed just ahead of the dog instead of on top of it.
- **Sprint feedback**: the edge speed wash roughly doubled, sprint dust doubled
  (2 puffs, 3.4 m/s) on top of the existing grass kick-up and FOV pull.
- **Dog readability**: coat scale 1.16 -> 1.26; the night emissive lift dropped
  from 0.52 to 0.17 (it was making the player the brightest sheep on the field)
  and the **red bandana now carries the night glow** (3.6x) with a cool rim on
  the dark fur.
- **Prize ewe re-marked**: the blue slab is gone. It now wears a gold rosette on
  a stalk, a gold shoulder band and a spinning star bobbing above it - obvious
  from 25 m and it looks like a prize.
- **Grass tufts toned down**: colour lift 0.30 -> 0.22 toward the tuft palette,
  lightness +0.045 -> +0.02, so the sward is a texture instead of litter.

### Still weak (honest list for round 12)
- **The last-sheep stall is NOT fixed.** Problem 10 above is listed but untouched:
  a fleeing ewe still sprints at full speed into a corner for a minute. The fix
  needs the fatigue term to actually bite (it recovers too fast) plus a rule that
  makes the last 2 sheep gate-hungry while they are still *being chased*, not just
  while they are quiet. This is the biggest gameplay problem left.
- **The camera boom still lets a charging bull or a tree canopy fill the frame**
  when it is *behind* the dog rather than between dog and camera; `camClear` only
  tests the boom, not what is in front of the eye.
- **Difficulty is still only "more hazards".** No level changes the *rule*: no
  closing gate, no moving target, no order-of-entry requirement.
- **Night is still murky.** The dog no longer looks like a sheep, but the ground,
  the pen and the hazards are all within a few percent of each other in value.
  It needs a per-tod warm/cool ground multiply and a stronger lantern pool.
- **The `herd` test bot still cannot finish a round** (it stalls the same way the
  player does), so there is still no autoplay signal for levels 5-13.
- **No music.** The bed is birds + wind + an occasional baa.
- **Sheep are one silhouette family** (no heavy-fleece vs shorn, no size range
  beyond the lamb).
- **Trees are placed inside the working paddock**, so the dog spends rounds
  weaving around trunks in the middle of the field where the flock should be.
- **The sprint edge wash also fogs the sky**, which looks like haze rather than
  speed at high FOV.
