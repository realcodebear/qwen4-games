# Hay Run - round notes

## Earlier rounds (summary)
**R1-R3** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery + stars, engine audio, particles, milestone posts; ACES + bloom + grade,
PMREM env, sky shader, patchwork ground, textured road, `groundH()`, wind-swayed grass, round
bales, detailed tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R4-R7** campaign: contracts (quota + clock + load), score/combo, stars + best in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge; camera re-framed twice.
**R8-R9** 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a real air
state, 12-card menu; checkpoint gates with a perfect line + streak multiplier, camera dissolve
under canopies, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower; game feel (handbrake became a real drift, steering
retuned, verge assist, road widened, skid marks, drift FX, gate HUD pill); art pass.
**R13** windfall bales, bulls, farm barriers, 4 more contracts (16 / 48 stars), 8 gates, fixed a
real `hide is not defined` crash, intro tips turned into a queue.
**R15-R17** geometric gate fade, camera re-framed, BACK ON THE LANE chevron, WINCH, real pause,
water shader fixed, 2048 px macro map, ground palette rebuilt, right edge became one instrument
column, messages to the left gutter, timber gate arch, 3-2-1-GO countdown.
**R18-R19** HAY RUSH mode, flooded fords, 18 contracts / 54 stars; side jobs, seeded learnable
layouts, track records, `spot()` relaxed, `TIME_CURVE`.
**R20** camera boom 23.4 / eye 8.15, dial hub plate, night foliage + timber tinting, ford water
fixed at night, fail card names its cause, side-job panel beats instead of double-toasting,
menu cards show bales + clock.
**R21** (bugs/controls/camera) launch-on-W during the countdown, steering rack 20/26 rad/s, camera
leads the road heading, real trailer collision against the collider hash, floats carry a dark
plate, dashboard stands down under the result card, canopy cull widened.

## Round 22 - focus: visual quality and art direction

### The 10 worst problems I saw after 8 screenshots
1. **The pasture was neon felt.** Every green in the frame - ground mesh, macro quilt, grass
   clumps, crop planes - landed on the same acid lime once the sun, ACES and a 1.15 saturation
   grade got hold of it. Nothing in the picture was the loudest colour, so nothing read.
2. **The lighting was flat.** Sun 3.1 with hemi 0.8, plus a 0.5 fill and a 0.55 bounce: every
   surface came out the same value, `shadow.intensity` was 0.62, and the ground got no shaping
   at all. The farm read as a lit illustration, not a place with a sun in it.
3. **The sun direction the shadow map used was the wrong one.** `SUN_OFF` was baked once from
   contract 1's `SUN_DIR` and never recomputed, so every later contract cast its shadows from a
   direction that did not match the sky.
4. **Contract 1 had no time of day.** `sunEl 0.58`, white-warm `0xffeec4`, blue-white horizon:
   the first thing a player sees is the flattest possible light.
5. **The lane was a pale tan ribbon.** At `#916c41` with a pale crown it was *lighter* than the
   grass in the sun, so road and field merged into one shape and there was no sense of a track.
6. **A bare brown trunk filled the corner of the frame.** The canopy dissolve hid the crown but
   left the trunk standing, and hedgerows were planted only 12-17 m off the lane - on the inside
   of a bend the camera cuts in and stares at bark.
7. **The ground micro-texture was camouflage.** The speckle spanned green 78..206 at 12 m of
   tiling, which at speed reads as a camo pattern rather than turf.
8. **The load read as three fat tubes.** `BALE 1.40 x 1.06 x 1.46` - barely taller than wide -
   with a low-contrast cap, so the hero object looked like piping.
9. **The toast was the only sentence-case thing in an all-caps interface** ("perfect line!"),
   which made a deliberate piece of feedback look like a debug log.
10. **The crop fields were the brightest shapes on screen** - hard-edged chartreuse slabs beside
    a lane that is supposed to be the hero.

### What changed (this round)
- **The sun is the key light again (2, 3).** `shadow.intensity` 0.62 -> 0.80, hemi multiplier
  0.92 -> 0.70, fill 0.525 -> 0.347, bounce 0.55 -> 0.40, and every contract's `sunInt` gets a
  x1.16. `SUN_OFF` is now recomputed in `applyLevelLook` and both the throw and the shadow
  camera far plane grow as the sun drops (110 -> 170 m, 260 -> 400), so a low sun keeps its
  shadow across the whole field instead of running out halfway.
- **Contract 1 is late afternoon (4).** `sunEl 0.58 -> 0.27`, `sunAz -1.95`, `sunCol 0xffd39a`,
  warm horizon `0xf0dcb4 / 0xe6cfa6`. Tree shadows now rake across the lane, which is the single
  biggest reason the frame finally has depth.
- **Targeted green desaturation in the grade (1).** Instead of a blanket saturation cut (which
  washed the straw out with the grass) the pass now measures how far green dominates red and
  blue and only pulls chroma out of those pixels - `mix(c, luma, gm * 0.42)`. Vignette 0.42 ->
  0.50, `uSat` 1.15 -> 1.00.
- **The palette came down a value (1, 10).** Meadow/deep/dry/plough vertex colours, the tree
  `GREENS` set, `GRASS_COL`, the grass material and its emissive floor, and all five `FIELDS`
  crop/soil tones were pulled one value darker and ~20% less saturated. The hay gold and the
  tractor red are now the only loud colours left.
- **The lane is dirt (5).** Base `#916c41 -> #6f5230`, speckle and streaks darkened, the two main
  ruts cut from .72 to .85 alpha, the crown highlight halved, and two extra hard cart-wheel ruts
  at 0.22/0.78 so the surface has a direction to read.
- **Trunks are culled with the canopy (6).** `trunkMesh` is registered in the dissolve, the
  radius went 15.5 -> 18 m and the vertical window to -20..16 m, and the near-road hedgerow line
  moved from 12-17 m to 16-22 m off the centre with `okTree` min 12 -> 17.
- **Turf grain softened (7).** Speckle contrast roughly halved and the blade flicks toned down;
  the macro map and the blade clumps now carry the structure.
- **Bales are drums (8).** `BALE 1.40 x 1.06 x 1.46 -> 1.50 x 1.26 x 1.50`.
- **Toast uppercase (9)** with 1.3 px tracking and a wider box, to match the contract bar.

### Verified
Menu -> Space -> countdown -> launch -> autopilot run (contract 1: gates, bridge, 22%) ->
out-of-time fail card -> retry; plus a `#all` run into contract 9 (dusk).
**Zero console errors on every run.**

### Still weak (start the next round here)
- **The sky is the flattest thing left.** The warm horizon I added lives in `low`, which the
  chase camera almost never sees; the visible slice is still one pale blue wash with chunky
  instanced blobs. It needs a real cloud band and a graded horizon at eye level.
- **The middle distance is a pale green wash.** Fog still starts at 105 m on contract 1 and the
  far hill rings are `MeshBasicMaterial`, so beyond ~120 m everything loses value at once.
  A warm aerial-perspective ramp on the ground itself would separate the planes.
- **The load still crowds the rails.** Bigger bales fixed the tube read but they now sit tight
  against the trailer sides and the two top bales overhang; the deck needs to be wider or the
  stack re-laid as 2 + 2 + 1.
- **One route.** 18 contracts and the rush still use the same 866 m lane. Biggest gameplay gap.
- **Near props other than trees still loom**: gate pylons, milestone posts, fence ends and hedge
  blobs within ~8 m of the eye. Only foliage/trunks get the dissolve.
- **Hay Rush still has one difficulty** - no tiers, no ghost, no per-gate splits.
- **Side jobs are untuned**: flat +400, two of the ten are nearly free, no both-jobs bonus.
- **Sheep and dropped-bale reload markers** are still untouched from R20.
- **The launch mechanic is undiscoverable**; the first-run tip queue still does not sell it.
- **Sound has never been heard by a human**; perf only verified in headless Chrome.
