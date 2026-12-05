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
- **R6 - bugs / controls / camera**: warm charcoal dog + red bandana, clouds,
  ground cover thinned, minimap zoom-to-fit, soft shadows, real night, camera
  pulled back / raised with instant yaw, tighter bark rings.
- **R7 - art direction**: ground palette + code-built tiling detail texture,
  grass rebuilt as wind-aligned clumps, tighter flower drifts, `rbox()` rounded
  boxes on every sheep / dog / leaf, five tree species, HUD regrouped into real
  panels, menu scrim instead of a full-screen backdrop blur, round star sprites,
  night hills pulled to the fog colour, ragged crop fields.

## Round 8 (this round) - focus: NEW CONTENT
Zero console errors. Verified with shot.mjs: title, level select (13 cards),
brief, first seconds, walking, sprinting (stamina 100 -> 32 in 4 s), bark,
mid-round, the new bull charging and hitting, a golden fleece pickup, both new
weather levels, the Grand Final at night, the win card and the fail card.
Two full autoplay runs: level 1 won in 21.5 s, level 12 (Bull Pasture, 2 bulls)
won in 39.4 s - the new content does not break the loop.

### The 10 worst problems I saw at the start of the round
1. **No new content since R3.** Ten levels, four hazards, all of them known.
   Nothing in the game taught you anything after round 5.
2. **The night flock was unreadable.** `applyTod()` ran *before* `spawnEntities()`,
   so every wool material of a new level was minted with no emissive lift: under
   moonlight the Grand Final flock was a clump of blue-grey boulders.
3. **16 head wrapped the HUD pips onto a second row**, shoving the score under
   the panel edge on the two biggest rounds.
4. **The PEN sign filled the whole screen** whenever you ran a sheep in - a 3 m
   board six metres from the lens, with no fade.
5. **Trees right behind the dog did not fade**, so the chase view was regularly
   blocked by a green pillow (the brief card camera sat inside one too).
6. **Rain-less storm was the only missing weather** - every level looked and
   played identical apart from the clock and the hazard count.
7. **Wool materials leaked**: each sheep minted 3 uniquely-jittered materials
   per level and none were ever disposed.
8. **Nothing rewarded exploring the meadow** - the space between the flock and
   the gate was dead ground with no reason to cross it.
9. **The bull-scale problem** (found while building it): a full-size bull stood
   between the chase camera and the dog and swallowed the frame.
10. **New mechanics had no onboarding** - a player met bulls and gales by dying.

### What changed (content first)
- **NEW ENEMY: the bull.** `buildBull()` - humped russet hide, pale underside,
  swept horns, nose ring, angry brows, tail swish. AI: graze -> rear (red `!`,
  snort, dust) -> 1.7 s charge at 16 m/s that drums dust and shakes the camera;
  a hit stuns the dog for 1.15 s, costs 34 stamina, shoves it 2.8 m and panics
  the flock. **Barking at a charging bull makes it swerve: +150, WHOAH! pop,
  ring, snort.** Sheep flee it much harder than the dog does, so a bull is also
  a herding tool. Minimap dot, hazard chip, level tag.
- **NEW MECHANIC: golden fleece.** 3-4 per new level, bobbing and spinning with
  a halo and a ground ring, sparkle trail when you are near. Run through one:
  **+250, +6 s, chime, gold burst, ring, toast.** They are scattered off the
  flock->gate line, so collecting one is a real risk/reward choice.
- **NEW WEATHER: the gale.** `cfg.storm` gives a breathing, slowly veering wind
  that pushes every loose sheep downwind (harder while they are panicked), 420
  pooled rain streaks kept out of the near field, and lightning every 7-16 s:
  double screen flash, hemi + sun spike from a saved baseline, sub-bass thunder.
  A wind arrow is drawn on the minimap so the push is readable.
- **THREE NEW LEVELS (11-13), 13 rounds total**: *Wind Over the Hill* (storm +
  crows + mud), *Bull Pasture* (2 bulls + a ram, wide race walls), *The Blackout*
  (night + storm + 2 bulls + 2 wolves + 3 crows + 16 head). New head counts,
  pars and times; old levels untouched.
- **Onboarding toasts** at 1.6 / 3 / 4.4 s for bulls, gale and fleeces, plus new
  chips on the brief and hazard tags on the level cards; the title now says
  "13 rounds" and mentions bulls and fleeces.

### What changed (fixes)
- **Night wool**: `woolGlow(key)` factored out and called again after the flock
  is built; lift raised to 0.46 warm (dog 0.52). The flock finally reads as
  sheep at night instead of rocks.
- **Wool jitter quantised** to 1/15 steps so materials are shared and reused
  instead of leaking three per sheep per level.
- **HUD pips** are 10 px wide and never wrap: 16 head fits one row.
- **Pen sign fades** out within 9 m of the camera; **tree canopies fade** within
  `r + 3.2 m` (was `r + 1.6`), so the view behind the dog clears.
- **Bull scaled to 0.74-0.82** so it is enormous next to a sheep without eating
  the screen.
- **Rain tuned** twice: thinner (0.03 x 0.62), 0.34 opacity, spawned in an
  annulus 7-30 m out and recycled if it comes within 6 m of the lens.
- **Fleece pop text** shortened to `+250` at 0.7 scale (it was a screen-wide
  banner).

### Still weak (honest list for round 9)
- **The bulls are a novelty, not yet a difficulty.** They only target the dog,
  so a careful player can ignore them completely. They should sometimes target
  the *flock* (a bull loose among sheep is the real farm disaster), and there
  should be a visible "safe lane" tell.
- **The storm is visual, not tactical.** The wind pushes sheep but nothing in
  the world reacts to it: no bending grass, no swaying trees, no puddles, no
  wind sound. It should read as weather, not as a filter.
- **Levels 11-13 have only been autoplayed on 12.** 11 and 13 are unmeasured;
  13 in particular (16 head, night, storm) may still be unfair.
- **The mud patches are still hard-edged discs** and the trodden trail is still
  a flat beige slab near the pen - both read as decals, not ground.
- **Grass is still individual clumps.** The real fix is a shader-driven ground
  or instanced blades with LOD; that remains the top art problem.
- **No colour grade / AO.** No contact darkening under the animals, no post
  chain beyond a weak bloom.
- **The horizon is still paper** (flat instanced cones, no tree-line, no haze).
- **No music**, and the sheep are still one silhouette family (no heavy-fleece
  vs shorn variation, no size range beyond lamb).
