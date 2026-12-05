# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x, 5 in a row = free OVERDRIVE), BURN the jet pack for 2x
points, grab coins to refill the jet, ride updrafts, dodge crows / storms / whirlwinds / drones /
lasers, pop the chute (SHIFT flares), stick the bullseye on the beacon pad.
13 drops + SKY RUN (endless) + CHAIN. 1-3 stars + S/A/B/C rank + GOLD/SILVER/BRONZE medal,
4 suits, endless top-3 leaderboard, `#all` unlocks all.

## Round 12 — focus was ART DIRECTION. The ground rewrite is the round.

### The 10 worst things in the frames I reviewed
1. **THE GROUND WAS A CONFETTI QUILT.** 135 parcels from a 12-colour palette spanning near-black
   brown to pale cream, every one with a hard dark hedgerow and 20 % black furrows. Not farmland —
   maximum local contrast everywhere. Nine rounds had blamed fog, tiles and the camera. It was the art.
2. **THERE WAS NO AERIAL PERSPECTIVE, AND I FOUND THE LINE.** `scene.fog.near = fogFar*.30` runs
   every frame — 1300 m at 700 m altitude. Nothing the player can see took ANY haze, so the ground
   2 km away and the ground at his feet had identical contrast. That expression is the mathematical
   reason the game "looks like a map" for ten rounds. Editing `scene.fog` at the top of the file
   does NOTHING: this line overwrites it. **Anyone touching fog must edit THIS line.**
3. **THE UPDRAFT WAS A STACK OF WHITE HOOPS DOWN THE FALL CORRIDOR.** Round 6 noticed hoops read as
   gates; the "thin ribbon" fix still left 4-5 white circles below the player, in a game about
   flying through hoops. Plus an additive cyan cone that washed the green fields into mint jelly.
4. **THE WIN CINEMATIC WAS A WALL OF CORAL RINGS WITH THE HERO'S ARM CLIPPED BY THE FRAME.** The rig
   sat 6.5 m above the pad at 21 m out, skimming across a 22 m disc. The last image of the game was
   not the character.
5. **THE LANDING PAD WAS OFF SCREEN IN THE LAST EIGHT SECONDS.** At 46 m altitude the pad is 13 m
   away and 46 m BELOW the aim point, so it fell under the bottom edge. The finale's subject was a chevron.
6. **THE COMBO CHIP WAS A 380x44 SLAB OF FULL-SATURATION ORANGE** parked bottom-left over the play
   area for most of a drop — the brightest object in the frame, reading as an alarm.
7. **THE OFF-LINE WARNING WAS A PULSING ORANGE SIREN** that fired in the first second of every drop.
8. **THE LEFT HUD WAS FIVE BOXES IN FOUR STYLES** — gates chip, hearts pill, coin pill, misses box,
   jet box; none of the same width or alignment.
9. **THE SPEED STREAKS WERE HARD-EDGED WHITE LINES** from 36 % of the frame radius outward: over
   blue sky they read as cracks in the screen.
10. **BALLOONS WERE DARK EGGS**, and one cream balloon against cloud left only its brown basket
    floating in the sky. The wind turbines were 12 px white pins with red dots = litter.

### What I changed
- **GROUND REWRITE (`fieldTexture`).** 2048 px, 72 BIG parcels instead of 135 small ones, one
  palette inside a narrow value band (hue does the work, not lightness), jittered superellipse
  outlines instead of rounded rects, hedgerows on 45 % of fields only, furrows on 50 %, baked fine
  grain, a muted teal river instead of the blue plastic pipe, softer woodland.
- **AERIAL PERSPECTIVE FIXED** (see #2): `near = altitude*.72` (the ground under you must stay
  crisp), `far = 2650+alt*1.7`. The world finally has a foreground, a middle and a back, and the
  ground dissolves into the hills instead of running to a hard edge.
- **UPDRAFT IS NOW AIR.** 11 soft additive puffs streaming UP a 26 m shaft, fading at the top; the
  tori are gone. It cannot be mistaken for a gate at any distance.
- **LANDING CINEMATIC** is a 3/4 hero shot at 31 m out / 15 m up: whole pad, beacons, confetti and
  the hero's face and V-arms in frame.
- **CHUTE CAMERA SINKS WITH THE PLAYER** (`lowK`): below 160 m the aim point drops toward the pad,
  so the landing site climbs into the bottom third while the horizon stays up top.
- **CANOPY REBUILT**: 10 gores with seams and a crown-to-skirt value ramp, a fabric hem torus, a top
  vent, and a squashed (1.12,.78,1.12) profile — a parachute, not a beach ball.
- **HUD**: hearts + coins + misses are ONE 214 px instrument strip with hairline dividers, the same
  width as the gates chip above it, and the jet chip lines up under it. Combo is now a small dark
  glass readout (caption over a big number). The warning is a dark chip with a coral dot.
- **SPEED STREAKS** are tapered gradient strokes, warm, thinner, pushed out to the outer 52 %.
- **CLOUDS**: 84 big puffs (26-60 m) instead of 132 popcorn-sized ones; the near wisps moved out to
  r>300 so they stop sitting on the fields. Cloud shade colour deepened for form.
- **BALLOONS**: near-white gore texture with seam lines only (the old grey gore was MULTIPLIED by the
  instance colour, darkening half of every balloon), an emissive lift, and every palette entry is
  saturated enough to survive a white cloud behind it.
- **TURBINES**: 7 tall ones at 760-1380 m instead of 11 short ones that read as litter.

### Still weak (start the next round here)
- **THE FAR GROUND IS STILL A PALE WASH NEAR THE HORIZON.** The haze ramp works, but the last 400 m
  before the hills go almost white-yellow and the ridge rings read as flat paper cut-outs sitting on
  top of it. The ridge colours need to sit IN the haze.
- **CLOSE-UP PROPS ARE STILL WEAK.** At 40 m the barns are 4x2.7x5.5 m boxes that read as red
  confetti, the conifers are single cones, and the pad's "mown clearing" is a pale halo on the grass.
- **THE MENU CARD IS UNCHANGED SINCE ROUND 8** and is now the plainest thing in the game: a cream
  rectangle. The in-game art has moved far past it.
- **THE GATE RINGS ARE FLAT MATTE PLASTIC.** No inner glow, no depth cue between the "next" gate and
  the ones behind it.
- **NO ATMOSPHERIC LAYER.** The sky is a clean gradient with nothing in it above 900 m; late drops
  are still mostly empty blue. No god rays, no contrails.
- **DRONE, LASER AND WHIRLWIND VFX ARE UNCHANGED** (round 8/9 leftovers) and are now the weakest
  objects in an otherwise rebuilt world.
- **NO AUDIO VERIFICATION AT ALL.** Twelve rounds; headless Chrome cannot hear it.
- **NO TOUCH TESTING**, no narrow-viewport pass since round 8. **CHAIN AND SKY RUN UNTESTED.**
- **THE DIFFICULTY NUMBERS ARE STILL GUESSES.** The follow-bot threads 29/29 on drop 1.

Old rounds, still true: `shock()` is camera-facing and must NOT be used for anything on the ground
(use `dustRing`); the camera rig must stay a shallow-ish look-down or the gates leave the frame; the
menu backdrop is a low orbit looking up the column; the OFF-LINE warning must stay driven by the aim
point and must not fire before the 1.6 s grace; bloom is wired up but deliberately OFF (white smear);
keep `window.__dbg()` (the follow bot needs `nscr`, `pad`, `chute`, `ended`).
