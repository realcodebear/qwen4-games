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
- R14 juice: cut VFX rebuilt (straw flung out of the header sides), off-field boundary
  fixed to the visible headland, unload tower + dedicated unload camera, difficulty
  curve raised, HUD restructured, medal chips named, end-game pressure, per-level
  fastest finish, stars stagger in, chase camera pulled back.

## Round 15 (this round) - focus: full playthrough polish
Played start -> cut -> turn -> overview -> cinematic -> day/sunset/night -> unload ->
win -> lose -> restart, ~25 screenshots, reading every PNG.

### The 10 worst problems found
1. **The crop did not read as wheat.** Head hue 0.098 is *orange*, and lightness 0.59
   under a 2.05 sun + ACES washed it to a flat pale-khaki carpet with no depth.
2. **Cut vs uncut was inverted.** The windrow was baked near-white (1.38, 1.28, 0.96),
   so every finished pass was a smear of white paper / snow across the field.
3. **The dust wall was smoke.** Puffs baked 0xd9c396 and 2.8 units across hid the
   machine in a white cloud exactly where the player looks.
4. **Straw particles were pale cream planks** (1.15 x 0.24 boxes at 0xf3d383) - they
   read as scattered paper, not chaff.
5. **A ghost "CHAIN x4" flashed half off the left edge of the screen** every time the
   chain incremented, over the HUD panel. (Root cause below.)
6. **The rank contradicted the stars**: `['D','C','B','A','S'][stars]` with stars capped
   at 3 could never produce S, so a 3-star PERFECT HARVEST said "rank A".
7. **The unload camera framed the barn roof**, pushed the combine off the bottom edge and
   hung in that pose for seconds after the pour finished.
8. **The windrow read as floorboards**: a 0.98-wide flat plate per cell joined into
   continuous wooden planks from any low camera.
9. **The horizon was a featureless white haze band** - everything past fog.far dissolved
   into the sky colour, so there was no ridge line anywhere.
10. **Wasted GPU**: the grain ears cast shadows into a shadow map that nothing in the
    crop receives, costing a 4k-instance shadow pass for no visible effect (37-50 fps
    dips in the field).

### What changed
- **Crop regraded for real.** Heads now hue 0.113 / sat 0.80 / light 0.48 with a wider
  dark-light spread per plant and per drill row; stalks 0.121 / 0.52 / 0.235. The ear
  gradient tip dropped from 1.12 to 1.00 and the head emissive from 0x2a1a04 to
  0x140c02, so the canopy stops glowing flat. Net effect: a golden wheat field with
  visible rows instead of an orange felt carpet.
- **Value order fixed**: standing crop = brightest gold, windrow = warm mid-gold
  (0.92, 0.72, 0.32) / HSL light 0.455, cut soil = dark tilled brown (light 0.135).
  A finished pass now reads instantly as "straw on dark soil".
- **Plants slimmed**: canopy leaves 0.40 -> 0.24 wide, grain ears 0.17 -> 0.135. The
  tuft reads as a stalk with a head instead of a lettuce rosette.
- **Windrow rebuilt**: base plate 0.98 -> 0.66 wide, crown 0.52 -> 0.40, loose strands
  10 -> 16 and longer, so the ridge is fuzzy straw rather than a board.
- **Dust and chaff recoloured and shrunk**: dust 0xd9c396 -> 0xa98b5c and 0xd2bd93 ->
  0xa3854f, spawn height and size down ~25%; straw 0xf3d383/0xd9942a ->
  0xe6bd58/0xc07d1c on 0.86 x 0.15 slivers. The machine is visible while it chews.
- **HUD ghost fixed (real bug).** `ui.comboWrap.classList.add('pop')` collided with the
  global `.pop` popup rule (`position:absolute` + `animation: popUp` whose keyframes
  carry `translate(-50%, ...)`), so the chain chip was pulled out of the panel and
  snapped half off-screen on every chain-up. Renamed to `.cpop` and scoped the popup
  rule to `#pops .pop`.
- **Rank derived correctly** from the star count (D/C/A/S).
- **Unload camera rebuilt**: a grounded 3/4 shot anchored to the unload pad
  (25, 12.5, pad.z + 19) looking between the combine and the hopper, with a slow drift.
  The auger, the grain ribbon and the barn door are all in frame at readable size.
- **Second, nearer hill ring** (54 low broad cones at r 300-430, muted blue-green) so the
  horizon has a ridge line inside the fog instead of only white haze.
- **Grain ears no longer cast shadows**; fps sits at 60-66 through the field.
- DBG.st() now reports heading, speed and `unloading` (used to chase the camera bug).

### Still weak (start the next round here)
- **The unload tower is still small and still sits in the barn doorway**, so from most
  angles the combine hides the hopper. It wants to move off to one side, get bigger and
  carry its own light at night.
- **Neighbour fields are still flat tan rectangles** from the drone camera; the row
  texture repeats only ~7x over a 200-unit patch.
- **Crow / locust messaging is still triple** - the HUD row, the bottom hint and the
  level-start banner all say the same thing. Not touched this round.
- **The near hill ring is subtle**; from the follow camera it is a faint blue smudge.
  It needs either more contrast against the sky or a proper layered silhouette.
- **Straw still settles on the ground in a wide fan** and stays there until it expires;
  it should fall into the swath or fade faster.
- **Balance unverified by a real player**: level 1 wants ~84% of 2704 cells in 3:50.
  Measured cut rate is ~30 cells/s while driving straight, so it is achievable but there
  is no slack for a bad first run. No playtest data.
- **Sound is still unverifiable headless**; the mix has never been heard.
- **Auto drive** was still not exercised this round; its watchdog is untested.
- **Perf measured headless only** (60-66 fps in the field now); real hardware unknown.
