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
- R17 art direction: canopy floor quad per cell, lighting rebalanced + warm rim light,
  final grade pass, sky gradient rewritten, pasture rebuilt, follow rig in polar space,
  yard rig, dirt furrows halved, bloom threshold up.
- R18 content: TUMBLEWEEDS (pooled instanced hazard: swerve or smash over 50 km/h),
  THE RIVAL FARM (a clone combine that banks the same tonnage outside the fence, with a
  HUD race bar, minimap ring and an OVERTAKE banner), levels 17-21, weed/rival HUD rows.

## Round 19 (this round) - focus: FUN AND DEPTH (goals, rewards, replay)
Played: menu, level 1/2/4/17/21, follow + overview + cinematic, day + sunset, auto drive,
the win panel, the level-select card.  Read every PNG as a harsh reviewer.

### The 10 worst problems found
1. **Every field had exactly one goal.** 21 levels, all "deliver X tonnes before the
   clock".  Nothing to chase besides the three stars, so a finished field had no reason
   to be replayed - the single biggest "why is this not fun" answer.
2. **The level-select card said "SIXTEEN FIELDS" above a grid of 21.**  Hard-coded copy
   from R8, never updated.
3. **The crop read as grey-green rubble on yellow dirt.**  Stalks were
   HSL(0.108, 0.82, 0.235) - dark and heavily saturated - so under the blue hemisphere
   light the plant body rendered as olive shards and the bright ears sat on top like
   confetti on gravel.  The row banding (0.115 x 1.30) added dark troughs that made it
   worse.  This is the surface you look at 100% of the time.
4. **Contracts (or any side objective) had no home in the HUD** - every row slot was
   already taken by crows / locusts / weeds / rival on the busy levels.
5. **A side goal that cannot be completed is worse than none.**  Sheaf placement can
   fail on a tight plot (`pick()` returns -1), so "collect all 3 sheaves" could be
   impossible on a field that only spawned 2.
6. **The combine still reads dark** - the header is red in the model but sits in its own
   shadow from the chase rig, and the whole machine is the darkest object in a bright
   golden frame.
7. **The follow camera puts the machine on the bottom edge**, half under the hint strip,
   with two thirds of the frame empty crop and nothing to look at.
8. **Tumbleweeds are near-black brambles** that read as spiders at a distance, and they
   still float above the canopy.
9. **Frame rate is 25-43 fps in standing wheat** (measured this round on levels 2, 4, 21);
   16k unculled crop instances, no LOD.
10. **Sunset is still one hue** - crop, pasture, barn and sky all go the same orange and
    the plot loses its value structure.

### What changed
- **BONUS CONTRACTS - a second goal layer on every field (the big one).**  A pool of
  seven contract types (grab every golden sheaf, push the chain to x4/x5, smash 4
  tumbleweeds, scatter 6 crow flocks, finish without hitting a boulder, get the first
  load in before 42% of the daylight is gone, bank the first load before the rival).
  Every field is dealt **two** of them **deterministically from its index**, so a field
  always plays the same and the card can promise them up front.  They tick live in a
  new HUD block (checkbox, progress, points), pay a banner + chime + straw burst +
  screen flash the moment they complete, and pay out on the win panel; the best count
  per field is saved in `save.ct` and printed on the level-select card next to the
  stars.  `ctHit()/ctBreak()/ctBonus()` are the single funnel every event goes through.
- **Contracts are always possible.**  The sheaf contract reads the number that actually
  spawned (`lv._sheaves`, set after `placeFieldProps`) instead of the requested count.
- **Crop regrade #3.**  Stalks are now a mid warm straw (HSL ~0.114, sat 0.66, light
  0.30+) instead of dark olive, the row banding on stalks and ears is roughly halved,
  the canopy floor is lifted to light 0.33 so the mass closes into continuous gold
  instead of showing dirt, and the grain ears are 15% wider so the tips overlap.
- **Level select + tagline are generated** from `LEVELS.length` ("TWENTY-ONE FIELDS ·
  TWO CONTRACTS EACH"), and the selected field's card now lists its two contracts and
  the best contract count.
- **Win panel** reports `CONTRACTS n/2 +pts` in green (or "no contracts completed" in
  amber) above the star advice.
- **Debug hooks**: `window.DBG` now exposes `scene, camera` and the five crop
  InstancedMeshes so a render can be diagnosed by toggling layers.

### Verified
Zero console errors on every run: menu, `#all`, levels 1/2/4/17/21, follow + overview +
cinematic, day + sunset, auto drive, the win panel, the level-select card.

### Still weak (start the next round here)
- **The machine is still the darkest thing in the frame.**  The header is red in the
  model but never reads red from the chase rig.  It needs its own rim/emissive lift or
  a brighter paint, and the follow rig needs to sit ~4 units higher / look ~7 units
  closer so the combine is not half off the bottom edge under the hint strip.
- **The crop is better but not solved.**  It now reads as a gold mass at a distance and
  at sunset, but up close it is still individual shards.  The real fix is density or a
  distance LOD, not colour - and the LOD is also the fps fix (25-43 fps in standing
  wheat; drop the stalk mesh beyond ~60 m and cull rows behind the camera).
- **Sunset is still one hue.**  Needs a per-material floor so the pasture and the barn
  keep some value separation from the crop.
- **Crows read as black bats** and tumbleweeds as black spiders; both need a value or
  rim lift, and the weeds still float over the canopy.
- **Auto drive ignores contracts** - it will never detour for a sheaf, so watching a
  demo run never shows the new layer off.
- **Balance is still unplaytested by a human**; contract points (900-1400) and the star
  thresholds are guesses, and the rival rate (0.84x the clock) is untouched.
- **Sound has never been heard** (headless), and the new contract chime is untested.
