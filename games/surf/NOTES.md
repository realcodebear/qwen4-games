# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden RINGS,
thread RIBBON GATES, ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE
windows for x2, fight out of RIP CURRENTS, grab the PEARL — and dodge the CLOSE-OUT, a wall of
whitewater that owns half the face with no line through it.
**15 beaches + 2 bonus modes**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?auto` autoplays,
`?win` results, `#nosea` / `#nolip` hide the ocean / lip for probing.
`window.__S.surge(hi,z)`, `__S.surgeInfo()`, `__surf.dbg()`, `__surf.cam(...)`, `__T` (renderer,
materials, scene) and shot.mjs's `eval:` / `jsfile:` actions are the inspection toolkit.

## Rounds 1-19 (condensed)
- **R1-R6** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead
  Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework; art direction
  (ripple normals, low side sun, procedural sand); SET WAVES x2; driftwood; Score Attack;
  CLOSE CALLS + FEVER; palette rebuild; LOW BOARD CAM.
- **R7-R10** ocean palette, streaming foam trail, instanced clouds, radial blur; RIBBON GATES,
  DOLPHINS, KELP, TRICK CHAIN; RUN SECTIONS (own multiplier + objective + banner), PRO mode,
  live HUD, results stats.
- **R11-R12** THREE-QUARTER SURF CAM, camera-height fix, the lip always throws, rider
  proportions, spray doubled, wipeout rig; horizon landmasses, sea-glass HUD.
- **R13-R14** RIP CURRENT + PEARL RUSH, beaches 12-13, menu fit to 720 px, debug switches;
  pop column, combo fuse, JUDGE GRADE S-D + coaching line, fail panel, rated level grid.
- **R15-R16** wipeout cam re-rig, splash rescale, HUD hidden behind the verdict, one number format;
  **THE CAMERA WAS THE GAME** — base rig looks DOWN THE LINE, lens height is the face meter,
  carve banks the horizon.
- **R17** ART DIRECTION: three-lobe ocean specular, swell bands + whitecaps, chroma to zero,
  gold rings, rider arms/hair, cloud fresnel, wet basalt rocks.
- **R18** THE CLOSE-OUT as a hazard class (high/low bands, telegraph chip, beach 14, Barrel Jam).
- **R19** made the close-out fair and the aerial a ladder: FOAM MASS with a front face, a painted
  DANGER BAND, a FACE PRESSURE METER, a 34 m READ WINDOW slow-mo, a SKETCHY LANDING tier.
- **R20** THE SCORE ECONOMY WAS BROKEN (31,673 against a 7,500 target). Rebased every payout
  (`smul`/`emul`), cut the flow trickle 41/s -> 14/s, retargeted every beach; pickups moved onto
  the water; the pop column re-flowed.
- **R21** CAMERA RE-RIG (rider 45 px -> 115 px), the curl thinned 3.0 m -> 1.85 m, aliasing cut,
  FEVER/COMBO reined in (`FEVER_SCALE 0.5`, `COMBO_MAX 5`), pops moved onto the rider. **62 fps.**

## Round 22 (this round) — ART DIRECTION: find the flat region, then kill it
Focus: lighting, materials, colour, composition, effects, HUD. Nothing may read as placeholder.

### The 10 worst problems, found by looking at 12 screenshots AND by probing the renderer
1. **The wave was a smooth turquoise sheet** (round six of this complaint) and five previous
   rounds had all guessed at the cause. I finally PROVED it: a per-pixel vFace colour-coding
   pass (swapped into `oceanMat` at runtime through shot.mjs `jsfile:`) showed the flat region is
   **the upper third of the FACE, vFace 0.6-0.9**, seen at a grazing angle from 4 m — NOT the back
   of the wave, not the lip, not the trail. Every old detail term there was a low-frequency
   function of `vW.x`, and at that angle `vW.x` compresses to a few pixels while `z` stretches
   across the screen, so it averaged out to a gradient.
2. **The whitewater slope behind the lip was five rows of a 74-row mesh** — one smooth quad
   8 m wide by 40 m long. No fragment noise can structure a smooth sheet.
3. **The R17 "shallow channel" term started at x = -12.5, which is ON the back of the wave**, so
   the whole slope was mixed 82 % toward a flat pale sand colour. That was the pale sheet.
4. **The foam mask was built with a pile of `max()` terms**, so once the crest band fired it was
   1.0 across the entire outer wave and every structure term underneath was multiplied away.
5. **The sun sat at 44 degrees elevation, off the top of the frame.** Nothing in the scene was
   directionally lit: no rim on the crest, no shadow side, no glitter road.
6. **The rider had no elbows** — one straight capsule per arm — so from the only angle the game
   is ever seen (directly behind) the silhouette was a stick figure.
7. **The landing call was grey-on-cyan** and read as part of the water, exactly when you need it.
8. **The trick readout wrapped its subtitle onto two lines at the very left edge** (carried from
   R21 — never fixed).
9. **Locked level cells were a grayscale filter over cream**, so 13 of the 15 first things a
   player sees were unreadable grey mud.
10. **The sun-sparkle noise dots were 0.6 m cells** at a grazing angle: sub-pixel, aliased, and
    the tonemap then painted them as hard purple/yellow commas all over the water.

### What I changed
- **PROBE FIRST.** `jsfile:` + a runtime fragment-shader swap colour-coded vFace per pixel and
  ended six rounds of guessing. Keep this technique: it takes 60 seconds and it is right.
- **UPPER FACE BLOCK** (the fix for 1): high-frequency detail that varies ACROSS the fall line
  (waterfall stripes at `vW.x*7.5` and `*15`, hard-edged), rolling lumps, dark jade in the
  hollows and lit jade on the crest of each lump, thin white runners shedding off the lip, a dark
  shoulder under the lip, and real normal perturbation so the sun sparkle rides the lumps.
- **MESH RE-BAND + vertex boil** (2): NA 74 -> 96, the whitewater slope now gets nine rows with a
  lumpy profile, and the vertex shader gives the back of the wave its own rolling displacement
  (it used to be switched off for `face < 0`).
- **CHANNEL TERM MOVED** from x -12.5 to x -21 (3), and the slope got a full whitewater treatment:
  three-octave boils with hard edges, down-slope ridges, dark saturated hollows, a backlit thin
  band under the lip and a shadow where the crest overhangs.
- **FOAM BREAK-UP** (4): the boil pattern now CARVES channels back out of the accumulated foam
  on the back of the wave (`foam *= mix(1, brk, outb*…)`), leaving the lip edge itself solid.
  The crest foam is churned at three scales instead of one soft field.
- **LOW WARM SUN** (5): `SUN_DIR` (-0.72,0.70,0.22) -> (-0.80,0.44,0.30), sun colour warmed and
  brightened, fog lifted, and the camera-side bounce raised 0.62 -> 1.15 so the rider does not go
  to silhouette against the beach on every aerial.
- **ELBOWS** (6): each arm is now upper arm + a posed FOREARM group; the elbows bend into the
  carve and tuck hard in the tube, driven from the same inputs as the shoulders.
- **LANDING CALL** (7) is now a dark pill with a glowing fill — red while crooked, green with a
  green rim the instant you can land it.
- **TRICK READOUT** (8) sits clear of the frame edge on a soft dark backing with a nowrap subtitle.
- **LOCKED CELLS** (9) are deliberate deep-sea cards with light text and visible difficulty pips.
- **SPARKLE DOTS** (10) went from 0.6-1.7 m cells at full amplitude to 1-2 m cells gated by
  `det^3` and 40 % fainter. The water glitters; the purple confetti is gone.
- **GRADE**: saturation 1.30 -> 1.24 (higher pushed the speckles to purple), S-curve 0.34 -> 0.44,
  warmer highs / cooler-but-tame shadows, a whisper of cool ambient in the blacks.

### Verified with shot.mjs (zero console errors on every run)
Menu; first second of the ride; carve + pump; aerial with the new LAND IT and trick panels;
mid-run autoplay to 3,957 at 15.6 s; forced wipeout; win panel; and the object probes
(`#nosea`, `#nolip`, wireframe, vFace colour-coding) that identified the flat region.

### Still weak — start the next round here (be honest)
- **The upper-right of the frame is STILL the softest part of the image.** The face now has
  structure, but the crest band above vFace 0.9 is excluded from every detail term (by design,
  to keep the lip solid) and it is where the eye goes. Next round: give the crest band its own
  plume/silhouette treatment against the sky, and check the region between vFace 0.9 and 1.0
  specifically — do not assume the fix above covered it.
- **The palette is still monochrome cyan.** The sun is lower and warmer but nothing in the water
  is warm: no gold bounce on the face, no complementary accent anywhere except the rings and the
  board. A warm/cool split across the frame (warm sand-side water, cool offshore) is the obvious
  next move and has never been tried.
- **The beach is still only visible in a lull or in the air.** Verified again this round.
- **The sand is a flat pale plane** with props on it; no wet-sand gradient, no texture at
  close range, and it is the brightest thing in the frame so it pulls the eye away from the wave.
- **No spray/splash read on a wipeout** in the first second of the tumble (the banner lands
  before the water does).
- **Frame rate is still never measured in this round** (last measured 62 fps in R21 with 22 %
  fewer ocean vertices; the mesh is now 96 rows, so re-measure).
- Barrels Jam / Score Attack are still reskinned levels, **no per-beach medals**, the duplicate
  `barrels:[z,z]` spawn is still there, and the score curve is still tuned on autoplay.
