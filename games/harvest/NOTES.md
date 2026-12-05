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
- R17 art direction: canopy floor quad per cell (the crop stopped being confetti on
  dirt), lighting rebalanced + warm rim light, final grade pass, sky gradient rewritten,
  pasture rebuilt with baked vertex regions, follow rig in polar space, yard rig, dirt
  furrows halved, bloom threshold up.

## Round 18 (this round) - focus: NEW CONTENT (obstacle type + rival race + 5 levels)
Played the menu, first seconds, driving/turning, all cameras, day/sunset/night, level 17
and 18, the rival loss panel and the win panel; read every PNG as a harsh reviewer.

### The 10 worst problems found
1. **Nothing new had happened in 17 rounds.** 16 levels, all the same loop: cut, unload,
   repeat. No new threat, no new rule, no mode since the locusts in R8.
2. **The tumbleweed idea had never been built at all** - the field had exactly two
   hazards (boulders, mud) and one enemy (crows) plus one event (locusts).
3. **A rival never existed.** The barn is shared scenery with no competitor, so the
   "deliver X tonnes" goal had no opponent and no drama.
4. **New mechanics would have been invisible in the HUD.** Every level stacked rows
   (crows / locusts / medals) into one panel with no room for a second race bar.
5. **The chain chip popped over the panel border.** `scale: 1.28` animates from the
   centre of the text, so "CHAIN x2" hung half off the left edge of the screen.
6. **Night headlights were a white fireball.** The additive ground patch at 0.55 plus a
   165-intensity point light bloomed into a blown white blob parked on the machine.
7. **Anything thin and straw-coloured disappears in the crop.** Directly fatal for the
   new obstacle: the first tumbleweed was 28 twigs of 0.08 width and was literally
   invisible from the chase camera (four debug rounds chasing a phantom).
8. **`shapeBox` returns HALF extents `[hx, hz]`, not a min/max box.** The first weed
   spawner indexed `bb[2]/bb[3]` (undefined -> NaN) and clamped every weed to one corner.
9. **The rival would have been a faceless timer.** A competitor you never see is not a
   race; it needed a body in the world, a dot on the map and a distance readout.
10. **Frame rate is still 30-40 fps in standing wheat** (60 on cut ground / in the yard).
    16k unculled crop instances is the cost; it was worse with a shadow-casting weed
    added, so the new props were kept cheap.

### What changed (all of it new content)
- **TUMBLEWEEDS - a new hazard type.** Pooled `InstancedMesh` weed: a faceted dark
  core plus 28 merged twig blades, rolling with a real angular velocity, wandering,
  bouncing off the fence line, riding on top of the canopy so it is readable, with a
  ground blot and a dust wake. Hit it slow: **-3 s, chain broken, header tangles, the
  weed is knocked away**. Hit it over 13.5 m/s: **SMASHED**, points x multiplier, straw
  burst, shake. Levels take `weed: n`.
- **THE RIVAL FARM - a new mechanic / second clock.** A clone of the player's combine
  in a blue-and-yellow livery (materials swapped on the clone, so no extra geometry)
  that runs a circuit around the outside of the fence, fills its tank, drives into the
  barn and unloads a load in one visible jump. It banks the same target tonnage the
  player must, in four loads, on a clock that finishes at 0.84 x the daylight limit -
  **if it gets there first you lose the day ("OUT-HARVESTED")**. Passing its tonnage on
  the way up fires an **OVERTAKE!** banner and 700 x multiplier points.
- **Five new levels (17-21)**: Weed Run (tumbleweeds), Rival Farm (the race),
  Weed Storm (8 weeds + crows in the cross), Night Derby (ring plot, night, weeds +
  rival), Harvest Derby (full plot, rival + weeds + locusts). All old levels untouched.
- **HUD**: a rival row (label, live distance, tonnage, +/- delta, blue->red bar) and a
  tumbleweed row (nearby count, turns hot); both only show on levels that have them.
- **Minimap**: straw dots for every weed and a blue ring for the rival.
- **Hint strip + level intros**: "swerve it, or hit it over 50 km/h to smash it" and
  "the rival farm is pulling ahead - X t left for them"; the level-start toast now
  names the new threat for the level.
- **Fixes**: chain chip grows from the left edge; headlight patch 0.55 -> 0.26 and the
  lamp 165 -> 95 (no more white blob); weed spawner uses the real half extents and
  spawns 70% of the time already on the plot, 30 m clear of the machine.

### Verified
Zero console errors on every run (menu, `#all`, levels 1/9/17/18, all three cameras,
day/sunset/night, the rival loss panel, the win panel). 58-60 fps in the yard and on
cut ground, 30-40 fps in standing wheat.

### Still weak (start the next round here)
- **The rival is decoration, not an opponent.** It never enters the player's plot, so
  you only meet it on the map and in the HUD. Next round: let it work a headland strip
  INSIDE the fence (or a second rival plot) so you can see it, dodge it and be blocked
  by it - and make its grain stream at the barn a real event.
- **Tumbleweeds float.** They ride at y 2.8 with a blot under them; from some angles
  they read as hovering. They want a contact shadow that follows the bob, or to roll
  on cut ground only (which is also more believable).
- **The weed hit was never seen on camera.** The -3 s and SMASH paths are exercised by
  code reading, not by a screenshot; the popup/VFX timing is unproven.
- **Frame rate in standing wheat is still 30-40 fps** headless. The crop is 16k
  instances with no culling; a distance/row LOD (or dropping the stalk mesh outside
  ~60 m) is the fix, and it has not been attempted.
- **Sunset is still one hue.** Crop, pasture, barn and sky all go the same orange and
  the pasture goes near-black. The global tint needs a per-material floor.
- **Crows read as black bats** hovering over the canopy at sunset, and the golden
  sheaves glow like orange mushrooms at night.
- **Balance is still unplaytested by a human** - the star thresholds and now the rival
  rate (0.84 x the clock) are guesses.
- **Auto drive has never been exercised** on a weed/rival level (it will drive into
  weeds and never dodge them).
- **Sound has never been heard** (headless).
