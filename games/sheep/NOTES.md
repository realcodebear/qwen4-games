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
  animal, countable stars, round-name minimap label, tighter fleece, bull
  onboarding toasts.
- **R11 - bugs / camera / feel**: ground detail moved into the FRAGMENT SHADER
  (trail, ruts, mud, per-pixel sward - the banded "striped rug" is gone), chase
  camera raised to 9.9/13.9 m with a `camClear()` boom walk so it no longer
  drives through fences and trunks, the pale dashed reticle replaced by a tight
  warm arc + gold facing chevron, WOOF! shrunk to 46 % with a fast fade, sprint
  feedback doubled, prize ewe re-marked with a gold rosette instead of a blue
  slab, grass tuft colour lift toned down.

## Round 12 (this round) - focus: art direction (lighting, materials, colour, composition, HUD)
Shot log: title, brief, first seconds, run + sprint, bark, night level (x2),
level select, mid-herd day. Zero console errors in every pass.

### The 10 worst problems at the start of the round (all visual)
1. **The dog read as an office chair.** From the only view the player ever gets
   (behind, above) the back was: two fat cream hip slabs + a red stack of three
   slabs + a 0.44 m white tail brush = a seat, a red cushion and a chair back.
   The player character was the most furniture-like object in the game.
2. **Trees grew in the middle of the working ground.** 17 trunks scattered over
   the whole 76 x 76 m paddock, so the dog spent rounds weaving around canopies
   where the flock should be, and a foreground tree ate a quarter of the frame.
3. **Only three tree silhouettes**, all the same "broccoli", same trunk tone -
   the field was a repeating pattern, not a landscape.
4. **The grass read as scattered litter.** A blade is a VERTICAL quad, so under
   a high sun it rendered ~40 % darker than the ground it stood on; 75 k
   instances of that is a field of dark green scraps.
5. **Lighting was flat matte clay.** Sun 3.2 + hemi 0.80 + fill 0.34 put every
   surface within a few percent of the same value: no shape, no depth, shadows
   barely visible.
6. **The trodden trail was a sand smudge** - a wide tan blob with a soft organic
   but *large* footprint in the middle of the field.
7. **The sky was an empty blue gradient.** Clouds sat at 62-108 m and 190-450 m
   out, i.e. above the top edge of a chase camera's view; the horizon band and
   the flat mountain silhouettes were all that was up there.
8. **The HUD panels were cold green glass over a green field** - the same hue as
   the meadow, so they read as smudges and matched nothing else in the game
   (the menus are warm parchment).
9. **Night was a lime-green soup.** (Regression found mid-round after fix 4:
   the new constant blade self-lift does not know what time it is, so the field
   glowed bright green under a night sky.)
10. **Sheep out-shone the lantern at night** (wool emissive 0.46) - the flock
    was the brightest thing on the field, brighter than the gate beacon.

### What changed
- **Dog rebuilt for the back view.** Bright markings moved OFF the backline onto
  the flanks (tan haunch + flank panels) and the low legs (short white sock over
  a small dark paw); the back is now one continuous dark mass with a raised
  spine ridge; the body is narrower and longer. The bandana is a thin kerchief -
  a throat knot plus two flat wings flaring over the shoulders - instead of a
  red slab stack. The tail is a slim tapering brush, dark at the root, cream
  only on the last third, carried higher so it silhouettes against the ground.
  Coat lifted from 0x3a2f26 to a warmer 0x4c3a2b so the player is a dark ANIMAL,
  not a black blob. Skull blaze narrowed to a slim strip.
- **Trees moved out of the working ground.** Big trees are now only in a 13 m
  band just inside the fence (`edge < FENCE - 13` rejects the middle) and at
  least 16 m from the flock/dog spawns; the middle of the field gets 11 low
  bramble bushes and young firs that frame the shot without blocking a run.
  Occluder radius and fade are per-species (a bush no longer blanks the camera).
- **Two new species**: a slim conical fir (7 stacked tapering blobs) and a low
  bramble/hedge, so the paddock edge has three shapes and the middle two.
- **Grass self-lift, time-of-day aware.** `grassMats` collects every sward
  material; `GRASS_EM` gives each tod a lift value (noon 0x39682a ... night
  0x0e1a12) and `applyTod` re-applies it. The litter look is gone and the field
  is a sward at every hour without glowing at midnight.
- **Lighting contrast**: sun 3.2 -> 3.9, hemi 0.80 -> 0.62, fill 0.34 -> 0.26
  (noon and morning). Tree and animal shadows now read on the ground and the
  lit/shaded sides of a canopy separate.
- **Trail softened**: dirt strength 0.72 -> 0.52 and the falloff widened from
  4.6 m to 6.2 m, so it is a worn path instead of a sand patch.
- **Clouds**: every third cloud is now a low distant bank (300-430 m out, 22-36 m
  high, 55 % scale) so something sits on the horizon line; the tall ones stay.
- **HUD recoloured** to a dark warm barn-timber glass with a gold hairline edge
  (`--glass`, `--edge`), which separates from every hue in the world and matches
  the parchment menus.
- **Night rebalanced**: wool emissive 0.46 -> 0.24 (dusk 0.17 -> 0.13) so the
  flock is readable but no longer self-lit; the grass lift drops to 0x0e1a12.

### Still weak (honest list for round 13)
- **The dog still is not great.** It is no longer furniture, but from 20 m it is
  a dark shape with two pale patches and the tail is hard to read. It needs one
  more pass: a bigger, higher, more vertical tail brush and a warmer tan saddle
  so the silhouette has a bright anchor.
- **Sheep are still one silhouette family** - a cluster of the same spheres. No
  heavy-fleece vs shorn, no size range beyond the lamb, and the faces are never
  visible from the chase camera. This is now the least interesting object in the
  frame.
- **The last-sheep stall is STILL not fixed** (carried from R11, untouched twice
  now): a fleeing ewe sprints at full speed into a far corner for a minute.
  Biggest gameplay problem in the game.
- **The `herd` test bot still cannot finish a round**, so there is no autoplay
  signal for levels 5-13.
- **Sky is only half fixed.** Low cloud banks exist now but the mountain bands
  are still flat single-colour silhouettes with a hard edge, and there is no sun
  glow or horizon haze band at eye level.
- **The camera boom still lets a canopy or a charging bull fill the frame** when
  it is behind the dog rather than between dog and eye (`camClear` only tests
  the boom).
- **Difficulty is still only "more hazards"** - no level changes the rule.
- **No music.** The bed is birds + wind + an occasional baa.
- **Fences and props are still 1-tone brown boxes**: no post shadows, no
  weathering, no two-tone rails; hay bales are plain tan cubes.
- **The ground texture tiles at 110x** (~2.7 m per tile), so its blotches alias
  into a fine noise at distance; it wants a lower repeat plus a second, larger
  octave.
