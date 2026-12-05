# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank -> chain blazes for a combo -> beat your bonus objectives.

## Structure
11 missions + an ENDLESS mode (level-select cards with stars, best score, 3 stars +
localStorage, `#all` unlocks, the endless card is always open) + a **WATCH AUTOPILOT** demo
(menu button, or `#bot`; any key hands the stick back). Start -> select -> play -> win/lose
panel with rank. ESC pause, R restart, M mute.

## Rounds 1-6 (summary)
- **R1** flight model + chase camera rewritten; fires, rooftop collision, water jet + reticle,
  street furniture, HUD. **R2** art direction: dusk palette, real asphalt/facade/roof textures,
  instanced traffic, richer HUD.
- **R3** tactical minimap, burning cars, winch rescues, gas cylinders, fire spread, hull
  damage, 3 missions + ENDLESS. **R4** water jet rebuilt, results screen with rank/stars,
  bonus objectives, marker de-stacking, FIRE SURGES.
- **R5** balance pass, water economy, facade tints, autopilot as a test harness.
- **R6** blaze billboards (killed the orange cone), point-size clamp (killed the white
  balloons), camera reframe actually applied, city contrast, menu attract shot.

## Round 7 (this round) — focus: art direction / lighting / colour
### The 10 worst problems found by playing it
1. **THE CITY FLOOR WAS A DEBUG GRID.** Pale white kerb lines at 0.55 alpha and yellow dashes
   at 0.72 on a flat blue-purple asphalt, over the whole map. Half of every screenshot was
   graph paper.
2. **THE ASPHALT ALBEDO WAS BLACK.** `#191614`-ish tarmac (~0.017 linear) is a quarter of real
   asphalt. Combined with a `color` multiplier it rendered as a black hole in every palette.
3. **DARK FOG = BLACK CARDBOARD CITY.** Every palette's fog was a dark grey-mauve (0x4a4260).
   Aerial perspective at dusk is the *sky* colour, so every distant tower rendered darker than
   the sky behind it — a wall of black cutouts with yellow stickers on them.
4. **THE BLAZE WAS A CANDLE.** ~7 m wide at low heat on a 17 m roof, flat orange, no incandescent
   heart, no light spill. The core verb of the game had no visual weight.
5. **NO SMOKE PLUME AT ALL.** Only two camera cards right over the roof. A blaze 100 m away
   was invisible — you could not grade the city at a glance, which is the whole skill of the game.
6. **THE WATER JET WAS INVISIBLE** and its aim aid was **a solid green laser** (`0x7fffb0` at
   0.26 additive) straight down through every rooftop. It read as a debug gizmo.
7. **THE STREETS WERE DEAD.** Every car parked, flagged in R4, R5 *and* R6 and still not done.
8. **THE MINIMAP WAS A PLACEHOLDER.** Grey rounded rectangles on a grey box, no streets, no
   height, no legend, no heli heading. It looked like a debug overlay.
9. **THE START SCREEN WAS A WALL OF THREE PARAGRAPHS** of 14-16 px text over a muddy scene,
   with a plain orange `<h1>`. No title treatment, no hierarchy.
10. **STREETS WERE UNLIT AT NIGHT.** Emissive bulbs floating with nothing under them, so the
    city floor was the only dark thing on screen.

### What I changed
- **Road tile rewritten**: warm charcoal tarmac with large-scale patchiness (radial blotches,
  resurfaced strips, tar seams and cracks) so it never tiles into a grid; every painted marking
  cut to ~40% of its old alpha; manholes given rims; anisotropy 4 -> 8.
- **Palette pass**: all 8 fog colours re-picked as real dusk aerial perspective (bright, warm,
  desaturated) and hemisphere ground colours warmed. Fog range pulled in to 105-400 m. The
  horizon plane now takes the fog colour so the ground dissolves instead of ending.
- **Exposure/level**: asphalt albedo lifted to real-world value, ground albedo `0xb8b0a8`.
- **Blazes**: bigger (8.6-15 m wide, 11.5-24.5 m tall), a white-hot incandescent heart
  (`vec3(1.90,1.05,0.36)`) that blooms, tighter alpha edge so the tongues separate.
- **NEW: a third card per blaze — the PLUME.** A tall, wide, slow-rising, noise-torn column
  (2.3x wide, 2.9x tall, soot at the roots -> lit grey at the top) that follows the wind. A
  distant blaze now reads as a column across the skyline.
- **Water jet**: 25% wider, deeper blue body, more foam and rim, higher alpha. The green
  drop-line became a faint cyan guide at 0.13/0.035 opacity.
- **NEW: moving traffic.** Two `InstancedMesh`s (body + cabin) on generated street lanes with
  per-car speed, direction and looping wrap; animated in `updateTraffic(dt)` with zero
  allocation. The streets are no longer a car park.
- **NEW: lamp light pools.** A warm additive decal under every street lamp, so the streets
  read as lit at night instead of the bulbs floating over black.
- **Minimap rewritten**: dark plate, street grid, blocks shaded by height with outlines, a
  radar sweep, warm halos on every blaze, a view cone + glowing heli arrow, frame and compass.
- **Start screen rewritten**: eyebrow tag, gradient FIREHAWK logotype, one-line tagline, a
  compact keys card, one-line footer. Text went from ~130 words to ~35.

### Still weak (start the next round here)
- **The city floor is still too uniform.** It is no longer a grid, but from cruise altitude it
  is one big mid-brown field. It needs block-level tonal variety, more pavement contrast, and
  the street grid should be legible from 150 m.
- **The water jet is still thin** at 40 m standoff. It needs a wider atomising fan and a real
  splash crown, not just a wider cylinder.
- **The camera still clips the helicopter** at the left edge when the aim point leans hard to
  a near blaze. The reframe safe box (±0.55) does not account for the rotor disc.
- **Facade windows are still flat yellow rectangles.** No bloom bleed, no interior silhouettes,
  no per-building colour temperature.
- **No colour grade.** The image is lit but not graded: no lift/gamma/gain, no bloom on the
  fire beyond UnrealBloom's default, no heat shimmer over a blaze.
- **Smoke particles do not collide or billow** — the plume card carries the whole read.
- **Mission-select cards are still plain**; locked cards show nothing about the mechanic.
- **No music**, and the results panel has no celebratory VFX beyond confetti.
- **Difficulty is still only measured with the perfect autopilot.** Missions 6-8 and the
  endless ramp are guesses.
- **No camera occlusion** for setbacks at low altitude.
