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
- **R21**: bugs / controls / camera / feel - bark light tamed, one shockwave,
  the chase rig leans toward the animal, faster `camYaw`, the dog is a solid
  animal, personal space 4.1 m, menu orbit, leather coat, a CHAIN WINDOW bar.
- **R22**: visual / art direction - the grass litter (blade emissive was a third
  of the sward), real shockwave texture, no ground marker, the dog reads,
  trees rebuilt with tapering trunks and three-tone canopies, gauges as recessed
  tracks, paper-notice cards.

## Round 23 (this round) - focus: NEW CONTENT
Shot log: title, level select, 4 s of play on the new bale round, a sprint +
bark, a 40 s autopilot drive, the fox round at 1 s / 10 s / 15 s / 17 s
(lurk -> stalk -> carry -> den), a free-camera prop check, the last round,
the win panel. **Zero console errors in every pass.**

### The 10 worst problems found this round
1. **Every bark painted a 10 m gold TILE on the grass.** R22's "soft" ring
   texture still had a wide halo term (sigma 0.34) which left the QUAD EDGE at
   ~25% alpha, so the additive quad showed its own square border: a rotated
   gold slab under the dog, in every bark, every penning, every CALL.
2. **The working ground was empty.** All the interest was on the fence line and
   the tree band; the middle 40 m of every paddock was flat grass, so half of
   every frame was dead and there was nothing to route the flock around.
3. **The palette had no non-green anchor.** Meadow green -> grass green -> hill
   green, everywhere, at every time of day (R22's own list, untouched).
4. **The fox did not exist** and neither did any ground-level threat that
   punished you for losing track of one sheep: the magpie drops over the fence,
   the wolf is obvious, so there was no "I must watch my back" pressure.
5. **Stamina was a lie.** Autopilot logged 100 for a whole round: 17/s out
   against 26/s back means sprint is free forever, while a printed tip says
   "stamina is your real limit".
6. **The flock was one marshmallow.** 13 sheep at the gateway interpenetrated
   into a single white blob with no individual readable, and the heap filled
   the bottom of the frame.
7. **The last head still dies against the fence** (R19-R22 note, still true):
   the bot penned 3/6 then watched three ewes pin themselves in the 6 m gap
   between the pen's back wall and the paddock fence for 50 s.
8. **The windmill is a giant pale cylinder** in the top-right of half the
   frames - featureless, clipped by the sky, the brightest object on screen.
9. **Props read as cardboard**: the mud is a hard-edged brown blob, the pen
   floor spills outside the pen with a polygon edge, and there were dark slabs
   sitting half-sunk in the sward near the flock.
10. **Nothing tells you a round has new rules.** The four new rounds needed the
    player to discover bales and foxes by dying to them.

### What changed
- **THE FOX (new enemy, new animal, new fail path).** A russet fox with a white
  tail-tip and black stockings pads around a **DEN** (earth mound, black mouth,
  gorse lobes, bones) placed on the far side of the field from the pen. State
  machine: `lurk` (waits at the den, 13 s + 9 s per fox before it commits) ->
  `stalk` (takes the sheep FURTHEST from the dog, same fairness rule the magpie
  uses; slows to 45% if the dog closes inside 7.5 m) -> `carry` (runs for the
  den at ~5.2 m/s, but it STOPS AND LOOKS if you close inside 11 m - that pause
  is the player's window) -> `flee`. A bark inside 16 m makes it drop the sheep
  (+250, "fox driven off the fold"); a sheep that reaches the den is **gone for
  good** with a LOST! pop and a red toast. Sheep scent a fox inside 9 m and get
  nervous before it arrives. On the minimap the den is a brown disc with an
  amber rim and the fox is a hot dot (red while carrying).
- **HAY BALES AND A STONE TROUGH (new solid obstacle + palette anchor).** Round
  bales (cylinder, spiral end caps, three binding straps, straw gold) and a
  stone water trough are scattered through the middle of the field on the new
  rounds, clear of the pen, the race walls, mud, water, the flock and the dog
  start. They are SOLID for the sheep (a steering force plus a positional
  push-out), solid for the dog, solid for the fox, and drawn on the minimap -
  so "pin a ewe against a bale" is a real tactic, and the straw gold and wet
  grey stone are the first non-green anchors in the working ground.
- **FOUR NEW ROUNDS (19-22), 22 rounds and 66 stars now.** *Bales in the Way*
  (the idea round: six bales, a trough, no predators), *Fox at the Hedge* (the
  fox round), *The Long Hedge* (two foxes + a bull + a gale at dusk), *The Den
  Round* (the finale: sixteen head, two foxes, a bull, two wolves, magpies, a
  gale, eight bales). Round counts, star totals and the title/sub lines are all
  derived from `LEVELS.length`, so they updated themselves.
- **THE GOLD TILE IS GONE (1).** The ring falloff is now a narrow band (r=0.78,
  sigma 0.085), a 10% halo, and an explicit `cut` that drives alpha to zero
  before r=0.94 - the quad border can no longer be seen at any scale.
- **SPRINT IS NOW A RESOURCE (5).** 30/s out (a little over three seconds of
  full tilt), 12/s back, and a dog that drops under 14 has to recover to 40
  before it can tilt again.
- **THE LEVEL SELECT STILL FITS.** 22 tiles at six columns ran off the bottom of
  the card (the last row was half-hidden and unclickable). The grid is eight
  columns and three rows now, the card is 940 px wide with tighter padding, and
  the tile name box clips instead of overlapping the number.
- **BRIEFS AND TAGS (10).** The round brief lists the foxes and the bales as
  their own chips, and the level-select tags now lead with `fox` / `bales`.

### Still weak (honest list for round 24)
- **The fox is not yet fair at long range.** With the dog 40 m away the first
  theft can land before the player has any idea a den is on the field. It needs
  a tell: a yelp / a tail-of-dust when it commits, or a slow "fox" marker on the
  HUD compass for the first few seconds.
- **Bales are only on four rounds.** Twelve of the twenty-two rounds still have
  an empty middle. They should be scattered on most levels from round 6 on.
- **The flock heap (6) is untouched.** Separation is 1.9 m positionally; a heap
  of thirteen still reads as one blob at the gateway.
- **The endgame fence-pin (7) is untouched** - the bot still parked three ewes
  between the pen's back wall and the paddock fence. `gateAim` needs to prefer
  the short way round when a rallied sheep is OUTSIDE the pen box.
- **The windmill (8), the pen-floor spill and the hard-edged mud (9)** are all
  still there; they are the three ugliest things left in a normal frame.
- **The dog still reads as a grey donkey from behind** at night and in the
  golden light - the R22 lift made it grey rather than black-and-white.
- **No aerial perspective**: the paddock, the tree line and the hills are still
  three flat bands with no haze gradient between them.
- The fox has no sound of its own (it uses a generic tone) and no death/dispose
  path other than `clearEntities`.
