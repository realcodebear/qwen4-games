# Sheepdog Round-Up - round notes

## Old rounds (summarised)
- **R1/R2**: voxel meadow, flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R12**: the bull, golden fleece, the gale, the ground detail FRAGMENT
  SHADER, `camClear()`, prize-ewe rosette, tree band.
- **R13/R14**: the magpie (steal minigame), THE RALLY, dog coat pass.
- **R15 - R18**: playthrough polish, THREE-QUARTER chase rig, one-press-to-play,
  THE CALL, minimap wedge, level-select tags, VISUAL PASS, THE CREEK.
- **R19 - R22**: gate waypoint, per-sheep identity, DOG COATS, HURRY, the gold
  CALL, rebuilt level select, light rig de-blued, screen-constant pops, crowd
  rig, gauges as recessed tracks, trees with tapering trunks.
- **R23**: THE FOX + its den, hay bales + trough as solid props, sprint as a
  resource, the 8x3 level grid.
- **R24**: BONUS GOALS, flock tonal variety, bark juice, mid-paddock cleared,
  the mill rebuilt, HUD collisions, dog lifted for dusk.
- **R25**: the dog rebuilt on collie proportions with a real gait; 3D canopy
  occlusion; chain bar as a countdown; a fence-pin watchdog.
- **R26** (bugs / controls / camera / feel): sprint is a 6 s tool, the dog TRACKS
  the nearest loose ewe, character chase rig, an 11 m leash, no bulldozing,
  bark reacts on the frame it is pressed, sward lifted, black-and-white coat.
- **R27** (visual quality): the sun became an AFTERNOON sun (30-35 deg), the
  ground got mown bands, fog pulled to 62/285, the dog got a cream ruff/neck,
  the tail became one curve, the HUD went one palette, night stopped being a
  grey ghost.

## Round 28 (this round) - focus: NEW CONTENT
Shot log (19 shots): title, brief, first seconds, jog, a 50 s autopilot
playthrough on round 1, the pause card, level select before/after, level 23
(the donkey) at play-distance and at 5 m, a bark, level 24 (scarecrows), level
26 (night) before and after the light change, level 25 (dusk, both new
features at once), and a fresh-save level-select pass.
**Zero console errors in every pass.**

### The 10 worst things I saw this round
1. **The game had no new idea in it.** 22 rounds, every hazard is a thing that
   SCATTERS or STEALS. Nothing in the field ever does the opposite, so every
   round is the same verb for 22 rounds.
2. **The sward read as litter.** 15 000 clumps lifted +0.26 toward a bright
   palette colour and leaning 0.2-0.54 rad: at 2-3 m the field was pale green
   shards scattered on green paint, visible in every single shot.
3. **"Night" was an overcast noon.** The night sun sat 58 deg up, so a flat
   field took 0.75 NdotL; The Blackout and The Den Round rendered as daylight
   with a dark sky.
4. **The golden fleece was a gold box** with a glow ring - the one reward object
   on the field looked like a placeholder.
5. **The level-select grid broke with a long tag**: `repeat(8,1fr)` lets min-content
   widen a column, so a 9-letter hazard name pushed column 8 off the card.
6. **The dog is still a black blob** from the chase camera: no head-to-body
   break at speed, and a red nub on the hip that reads as a wound.
7. **The camera can still end up inside a tree canopy** (seen on round 1 at
   t=40 s): the dog is fully hidden behind opaque leaves with no fade.
8. **The mid-frame is empty** - the lower third of every frame is bare grass.
9. **Materials are all flat Lambert**: no specular, no gradient, no rim anywhere.
10. **Locked level cards are still grey disabled boxes.**

### What changed
- **THE GUARD DONKEY - a new animal AND the first mechanic that works against
  you instead of for you.** A grey donkey with a red halter wanders the middle
  of the field. Inside its 9.5 m patch a sheep STOPS fleeing, goes back to
  grazing and drifts TOWARD it (`updateSheep`: desX/desZ damped by up to 72%,
  scare drained at 2.6/s, tired refilled). One donkey parked on the drive is a
  hole in the round that no amount of pushing will close. The answer is the
  verb you already have: **BARK within 15 m and it gets up and moves** - a
  bray (three-tone Web Audio glissando), a BRAY! pop, a gold ring, +120, and a
  3.4 s trot away from the dog before it settles again. It is a body (the dog
  is shoved out of it), it has a walk cycle, flicking ears and a switching
  tail, and it is drawn on the minimap as a dashed blue calm disc with a grey
  dot. New bonus goal: **Move every guard donkey**.
- **THE SCARECROW - a fence you did not build.** A post, cross-arms, a straw
  head, a floppy hat and a red coat that sways with the wind and flaps when a
  sheep brushes it. Sheep refuse to enter its 6.2 m (+1.4) patch, so it is a
  soft no-go island you must bank the flock around. Spawns are forced 14 m away
  from the gateway and 13 m from the pen, so no round becomes unsolvable.
- **FOUR NEW ROUNDS (23-26), 78 stars total**: *The Guard Donkey* (one donkey
  on the drive), *Straw Men* (three scarecrows + bales + a ram), *Calm and
  Chaos* (two donkeys, two scarecrows, a bull and a wolf at dusk), *The Trial
  of Fields* (night: two donkeys, three scarecrows, six bales, a gale, two
  bulls, two wolves, magpies, two foxes). Brief chips, level-select tags and
  the bonus-goal row all describe the new features.
- **THE SWARD IS A CARPET AGAIN (2).** The clump lerp dropped 0.26 -> 0.11
  (dry 0.42 -> 0.20), the +0.02 lightness went, and the blade tilt dropped
  0.2-0.54 -> 0.10-0.30. The field now reads as one fuzzy surface at chase
  height instead of 40 000 pale claws - the biggest single visual change of
  the round, and it applies to every level.
- **NIGHT IS NIGHT (3).** The moon went from [40,58,-30] to [46,20,-36] (20 of
  62 units of elevation) and the sky bounce came down 0.62 -> 0.44, so the
  ground takes a third of the direct light it used to, shadows run long across
  the paddock and the lantern / gate beacon / white wool carry the scene.
- **THE FLEECE IS A FLEECE (4).** Twelve unequal locks, a five-lock hanging
  skirt and an asymmetric silhouette instead of six equal cubes.
- **GRID AND TAGS (5).** `repeat(8,minmax(0,1fr))` plus a `strawmen` tag name:
  the column can no longer be pushed off the card, and both new features get
  a tag on the level tile.

### Still weak (honest list for round 29)
- **The donkey mechanic is not tuned.** Its patch is 9.5 m and the drain is
  strong, but nothing tells the player WHY the flock stopped: there is no
  on-screen cue when a sheep is being calmed (a calm mote drifts over the
  patch, but it is too subtle at 20 m). A "CALM" pop over the first sheep
  caught, and a HUD chip while any sheep is calmed, would do it.
- **The scarecrow is invisible from the dog's side.** It reads at 40 m but has
  no ground decal or shadow spill, so a flock can bounce off an invisible line
  in the near field.
- **The dog is still a black blob** (problem 6) - untouched this round.
- **Camera-in-canopy** (problem 7) - untouched.
- **Flat Lambert everywhere** (problem 9) - the biggest remaining render win.
- **Locked level cards** (problem 10) - still grey boxes.
- **The mid-frame is still empty** (problem 8): no trodden lanes near the
  working area, no foreground props.
- Bonus goals are still not tuned per level, the endgame still drags for the
  last two sheep, and there is still no flock queue at the gateway.
- **No endgame content for the new features**: the donkey and the scarecrow
  never appear together with a fox or a magpie until round 26.
