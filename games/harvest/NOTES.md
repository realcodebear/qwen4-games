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
- R18 content: TUMBLEWEEDS (pooled instanced hazard), THE RIVAL FARM (clone combine with
  a HUD race bar, minimap ring and an OVERTAKE banner), levels 17-21.
- R19 fun/depth: BONUS CONTRACTS - two deterministic side goals per field, live HUD
  block, banner + chime + payout on the win panel, best count per field on the card;
  contract impossibility fixed; crop regrade #3; generated level-select copy.

## Round 20 (this round) - focus: FULL PLAYTHROUGH POLISH
Played: menu -> level 1 -> driving -> cut -> out-of-field -> follow / overview /
cinematic -> day / sunset / night -> win panel.  Read every PNG as a harsh reviewer.

### The 10 worst problems found this round
1. **The start screen was clipped off the top of a 720p window.**  The title
   "HARVEST DAY" was cut in half and the Start button was under the fold.  The
   first thing anyone sees was a broken layout.  Unacceptable.
2. **The combine sat at 83% of the way down the frame, tiny and dark.**  The
   chase rig was 22.5 up / 22.5 back looking 23 units *in front of* the machine,
   which is simple geometry: the machine lands 18 deg below frame centre, half
   under the hint strip, at ~3% of the frame area.  Flagged in R19, never fixed.
3. **The machine was the darkest object in a bright golden frame.**  Mid-green
   Phong in its own shadow; the red header never read red from behind.  The hero
   object of the game was a silhouette.
4. **The crop was brown rubble with gold confetti on top** - the single worst art
   problem left.  Verified by rendering the canopy floor magenta: the brown was
   NOT soil showing through, it was the crop's own baked fake-AO ramp starting
   at 0.42, i.e. the lower two thirds of every plant rendered near-black.
5. **36-52 fps** in standing wheat with the old rig (and the old rig showed less
   crop, so the true cost was worse than it looked).
6. **Level 21 sat alone on a fifth grid row**, leaving a dead band between the
   grid and the info card.
7. **Sunset was still one orange hue** over crop, pasture and barn (R19 carry-over).
8. **Night overview was pure black** outside the headlight pool - fence, trees and
   barn all vanish.
9. **Nothing in the frame tells you where the plot edge is** when you drive onto
   the headland: the machine ends up in a big empty dirt yard with the crop off
   in a corner and no cue to turn back.
10. **The HUD panel eats a quarter of the screen** and the right-hand stack is
    three loose groups of buttons with no hierarchy.

### What changed
- **Start screen rebuilt to fit.**  Title 46->33 px, tagline, level tiles, info
  card, skin row and key chips all compacted (~150 px of vertical space recovered)
  and `max-height: 97vh` + `overflow: auto` on the overlay so it can never clip
  again on a short window.  The grid is now **7 columns**, so 21 fields is exactly
  three tidy rows with no orphan tile.
- **Chase rig rebuilt (the big one).**  `CAM_Y 22.5->12.2, CAM_D 22.5->19.5,
  CAM_A 23->14`.  The combine now sits about a third below frame centre at
  roughly four times the on-screen size, the header and the cut lane are both in
  shot, and the horizon is back so you can see where you are going.
- **Hero light + emissive paint.**  Every body panel now carries a low emissive
  of its own hue (recomputed per skin, so a red or blue combine never goes grey
  at dusk), the paint values are a step brighter, the header is a true vermilion,
  and a new shadowless warm `DirectionalLight` rides just above/behind the camera
  aimed at the combine every frame.  It drops to 0.20 at night so the headlight
  cones still own that frame.  The machine now reads as a big green machine with
  a red-and-white hazard tail from every angle.
- **Crop rubble fixed at the source.**  `mergeBoxes()` fake-AO ramp 0.42->0.74
  (the plant base is no longer black), the canopy floor quad grew 2.35->3.4 so
  neighbours overlap and no soil pixel survives inside the plot, the floor is a
  real gold instead of a shadow tone, and the per-plant jitter and row banding
  are cut roughly in half.  The field now reads as one continuous golden canopy
  from the chase camera, at day, at sunset and at night.
- **Frame rate.**  The lower rig plus the regraded crop measures **60 fps** in
  standing wheat in follow, sunset and night (was 36-52).

### Verified
Zero console errors on every run: menu, `#all`, level 1 driven for 10 s, follow +
overview + cinematic, day + sunset + night, driving out onto the headland.

### Still weak (start the next round here)
- **Sunset is still one hue** and **night overview is still pure black** outside
  the headlight pool.  Both need a per-material floor so the pasture, trees and
  barn keep value separation from the crop.
- **No plot-edge cue.**  Drive onto the headland and the crop leaves the frame
  with no warning.  Needs an on-ground edge decal or a "back to the crop" arrow.
- **The cut swath still reads weakly from the chase rig** - you mostly see it out
  of the corner.  The windrow needs to be brighter/taller, or the camera needs a
  slight downward bias while the header is in crop.
- **The HUD panel is still a quarter of the screen** and the three right-hand
  button groups have no hierarchy; both want a collapse.
- **Crows read as black bats** and **tumbleweeds as black spiders** (R19 carry-over).
- **Auto drive still ignores contracts**, so a demo run never shows the R19 layer.
- **Balance is still unplaytested by a human**; contract points, star thresholds
  and the rival rate are all guesses.
- **Sound has never been heard** (headless).
- The crop is now continuous but slightly **flat** up close - it may want a touch
  more large-scale drift (the `g` term) once the base is bright.
