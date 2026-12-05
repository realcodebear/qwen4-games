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
- **R9 - juice / readability**: grass rebuilt from unit boxes into tapered
  blades, dog scaled up + brighter player ring, grass kick-up when running,
  screen shake + hit-stop on penning, bulls now pick a victim (dog OR nearest
  sheep) and panic the flock on a pass, orange danger ring under bulls, toasts
  moved off the minimap, rain retuned, last-15 s tension audio.

## Round 10 (this round) - focus: full playthrough polish
Zero console errors on every level (0-12), title -> brief -> play -> win/fail ->
restart, 60 fps held in headless Chrome (`__dbg().fps` == 60 while running).
Shot log: title, brief, first seconds, sprint, bark, mid-herd (x5 chain), win
card, level select, Bull Pasture, The Blackout (night), fail card, all 13 levels
loaded in one pass.

### The 10 worst problems I saw at the start of the round
1. **The meadow was still the worst thing on screen.** R9 made the blades real
   but left them up to **1.05 m tall and 0.1 m wide** at ~1 clump / 2 m2, so the
   field read as 40 000 scattered green thorns / claw marks on flat green.
2. **The trodden trail was a saw-tooth tan wound** in the meadow: the dirt lerp
   had a hard edge and the ground mesh is only 1.2 m per quad, so the border was
   a staircase.
3. **The pen floor was a beige box** dropped on the grass - a hard slab with a
   visible 0.3 m lip, plus 70 axis-aligned apron boxes poking through the
   undulating ground as a jagged tan patch.
4. **Nothing cast contact shadow but the sun**, so the dog, sheep, rams, bulls
   and wolf all floated a little on the new dense grass.
5. **The star row was unreadable**: unearned stars were 22 % opacity gold on
   cream, i.e. invisible. A 3-star win looked like a 1-star win, and the level
   grid had the same problem.
6. **The minimap label said "MEADOW" on all thirteen rounds** - it was static
   HTML that was never updated.
7. **The PEN sign read "P N"** - the lantern hung at gate-local z = 0, dead
   centre of the board, from every angle.
8. **Rain was one bright unlit colour in every time of day**, so at night 760 of
   them were white dashes scraped across a dark field.
9. **The golden fleece read as a lit hay bale** with a big target ring painted
   under it; the halo + ring were larger than the pickup.
10. **The bull's new "charges the flock" behaviour had no onboarding** - the
    brief chip and the toast both only said "bark to swerve".

### What changed
- **Meadow rewritten as a sward, not a scatter.** Blades are now 0.19-0.35 m
  tall, 0.20-0.32 m wide, 4-6 per clump, rooted on a 0.2-0.36 m mound, and the
  clump count went 4 600 -> **15 000** with the lush cull threshold dropped from
  0.44 to 0.30 so coverage is near-uniform. The colour lift is smaller (0.40 ->
  0.30 toward the tuft palette) so the grass is the field's texture instead of
  litter on it. This is the single biggest change of the round; the field now
  reads as grass from the chase camera at 60 fps (one InstancedMesh, ~75 k
  instances, no extra draw calls).
- **Trail softened**: the dirt band is now noise-perturbed
  (`trailDist + fbm * 3.4`) and fades over 4.6 m at 0.72 strength instead of a
  hard 3.6 m / 0.85 edge, so the worn path bleeds into the sward.
- **Pen floor + gate apron are now alpha-masked ground decals**: a
  noise-masked `softPatchTex()` on a plane, depth-write off with polygon offset,
  wobbly border. The 70 apron boxes are gone. Straw is flat discs lying on the
  patch instead of floating bars.
- **Contact blobs**: a shared radial-gradient blob mesh parented under the dog,
  every sheep, ram, bull and wolf. Cheap, no shadow-map cost, and it kills the
  float on the new dense grass.
- **Stars are countable**: earned = solid gold with a dark rim and a pop, empty
  = a clear grey outline stroke. Same treatment in the level-select grid.
- **Minimap label is the round name** (`elMapLbl` set in `startLevel`).
- **Lantern moved** to gate-local z = 2.15 (and its point light with it) so the
  PEN board is legible.
- **Rain is time-of-day aware**: `applyTod` now sets a `NIGHT_K` and dims /
  cools the rain colour and opacity (0.20 -> 0.12 at night, 0xa8c6de -> 0x5d7c96);
  drops shortened to 0.82 m and widened slightly.
- **Fleece tightened**: halo 3.4 -> 2.4, ground ring 1.5 -> 1.0, so the puff
  cluster is the object you see, not a glow with a crate in it.
- **Bull onboarding**: two timed toasts ("watch the orange ring: a bull charges
  the DOG or the nearest sheep", then "BARK mid-charge to make it swerve") and
  the brief chip now says "they charge the dog AND the flock".
- **HUD parks behind cards** via a `body.card-up` class in `showOverlay` /
  `hideOverlay` (belt-and-braces with the existing `body.menu` fade, which the
  old capture caught mid-transition).
- Added `fps` to the `window.__dbg()` payload so the harness can check perf.

### Still weak (honest list for round 11)
- **Night is playable but murky.** The rain and the wool glow are fixed, but the
  ground, the pen and the hazards are all within a few percent of each other in
  value: in The Blackout you mostly navigate by the minimap and the sheep glow.
  It needs a per-tod `groundMul` warm/cool multiply plus a stronger lantern pool
  around the pen, not just less light.
- **The chase camera still clips through the pen gate, race walls and a charging
  bull.** Nothing pushes the camera out of geometry, so driving a sheep in puts
  a fence post or a bull's shoulder across the middle of the screen exactly when
  you need to see the gate.
- **The win camera is arbitrary.** It parks wherever the dog stopped and shows
  half an empty field; it should frame the pen with the flock inside.
- **The `herd` test bot still stalls at 4-5/6 on round 1.** It clears its keys
  inside 1.8 m and cannot set up behind a fleeing ewe, so there is still no
  autoplay signal for levels 5-13. A bot that orbits to the gate side would fix
  that and would also tell us whether the late levels are actually fair.
- **Difficulty is still only "more hazards".** No level changes the *rule*: no
  closing gate, no moving target, no order-of-entry requirement.
- **No music.** The bed is birds + wind + an occasional baa.
- **Sheep are one silhouette family** (no heavy-fleece vs shorn, no size range
  beyond lamb), and the prize ribbon is a blue slab on the back that reads as a
  bug at a distance.
- **Grass is still individual instances** rather than a shader-driven ground
  with LOD; 75 k instances is fine here but it is the ceiling on further density.
- **Large 3D pop text ("MOO-VE!", "WOOF!") can sit half-off the flock** and wash
  the middle of the screen at low opacity; it should clamp to the action and
  fade faster.
