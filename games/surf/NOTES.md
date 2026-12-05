# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space, duck into barrels, collect GOLD RINGS, thread RIBBON GATES,
ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE windows for x2,
fight out of RIP CURRENTS, grab the PEARL, dodge the CLOSE-OUT wall, fight a HUNTER that
follows your line, hit REEF KICKERS for double-trick air, and brace against GALE wind.
**19 beaches + a bonus mode**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?auto` autoplays,
`?win` results, `?bail` wipeout after 3 s, `#nosea` / `#nolip` hide the ocean / lip.
`window.__S.surge()`, `__S.jump()`, `__surf.dbg()`, `__surf.cam(side,h,dist,ahead,lookX,lookY,fov)`,
`__surf.ramp/hunter/pod/gates/pearl/win/fail`, `__T`, `__S.nanScan()` are the inspection toolkit.
NOTE for future rounds: shot.mjs `auto:` needs `window.DBG.auto/st` which this game does not have —
use `?auto` in the URL plus `wait:`/`shot:` actions instead.

## Rounds 1-25 (condensed)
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
- **R15-R16** wipeout cam re-rig, splash rescale, HUD hidden behind the verdict, one number
  format; **THE CAMERA WAS THE GAME** — base rig looks DOWN THE LINE, lens height is the face
  meter, carve banks the horizon.
- **R17** ART DIRECTION: three-lobe ocean specular, swell bands + whitecaps, chroma to zero,
  gold rings, rider arms/hair, cloud fresnel, wet basalt rocks.
- **R18-R19** THE CLOSE-OUT as a hazard class, then made it fair: FOAM MASS with a front face, a
  painted DANGER BAND, a FACE PRESSURE METER, a 34 m READ WINDOW slow-mo, a SKETCHY tier.
- **R20** THE SCORE ECONOMY WAS BROKEN (31,673 against a 7,500 target). Rebased every payout,
  cut the flow trickle, retargeted every beach (TARGET_SCALE 1.5, STAR3_SCALE 2.15); pickups
  moved onto the water.
- **R21** CAMERA RE-RIG (rider 45 px -> 115 px), the curl thinned, aliasing cut, FEVER/COMBO
  reined in, pops moved onto the rider. **62 fps.**
- **R22** ART DIRECTION, part 2: proved with a per-pixel vFace pass that the flat region was the
  UPPER FACE; rebuilt it (waterfall stripes, lumps, runners), re-banded the mesh, broke up the
  foam mask, low warm sun, readable landing call, deep-sea locked cells, calmer sparkles.
- **R23** NEW CONTENT: **THE HUNTER**, **REEF KICKERS**, **THE GALE**, four new beaches
  (16-19), three new section rhythms, three new HUD chips.
- **R24** READABILITY + THE RACE: collision-proof HUD layout, PACE READOUT, "passing your best",
  hunter beacon + wind-up, kicker rebuilt with fat bands, all 20 targets audited.
- **R25** THE WATER WAS FULL OF CONFETTI: real alias fixing with `pxFade`/`aliasFade` (every
  high-frequency term fades at the distance it stops being resolvable), specular exponent relaxes
  with distance, near-field chop cut, pace curve, darker banner plate, rocks lifted at the
  waterline, full loop walked.

## Round 26 (this round) — GET OUT OF THE WALL
Focus: camera, bugs and feel in the first ten seconds.

### The 10 worst problems at the start of the round
1. **The camera was standing INSIDE the wave.** 6.4 m back, 2.9 m outboard, 2.8 m up, with a face
   that is 14 m wide and 13 m high, the lens sat ~6 m from a near-vertical wall and looked ALONG
   it. Every face-texture term was foreshortened into a few pixels, so the right half of every
   frame was one airbrushed turquoise gradient. Twenty rounds of "the wave does not read as a
   wave" were this geometry, not the shader.
2. **The radial speed blur was destroying the image.** `uSpeed*0.055` with taps starting at
   r=0.10 smeared the outer half of the frame by ~3 % of the screen width per tap at full pump —
   a second, independent cause of the same mush, and it got WORSE the better you played.
3. **The pace readout was pure noise.** `need = target*u^1.5` against a payout that is linear in
   distance: +410 %/+472 % "ON TARGET" in the first five seconds and -66 % a minute later on the
   same line. It taught the player to ignore the only progress feedback in the game.
4. **The first fifth of a ride cannot be judged at all.** Measured spread over the opening 200 m:
   204 vs 2,582 points on the same beach with the same input, because the payout is section
   bonuses and shells and neither has landed yet.
5. **"ON TARGET" had no upper tier.** Being 3x ahead and exactly on target both said the same
   thing, so the HUD never told you that a run was going well.
6. **The camera swung 2 m vertically with face height** (`h += hi*1.1 - lo*0.9`), so the framing
   changed more than the ride did — the wave filled or left the frame depending on where you were
   on the face, which reads as instability, not feedback.
7. **The wave face still had no near-field detail.** With the blur cut and the camera pulled out
   it is better but not fixed: within 15 m the face is a smooth gradient with soft white blobs.
8. **The left half of the frame is still empty open sea.** No sets, no landmass, nothing to look
   at; the beach is a 20 px strip on the horizon except during an aerial.
9. **Big soft white particle blobs** sit against the wave on the right at close range — they read
   as bokeh discs, not foam.
10. **Floating score pops are tiny grey text that overlap each other** (+662/+497/+341 stacked).

### What I changed
- **CAMERA RE-RIG (the big one).** Base rig is now `side 1.7, h 3.9, dist 10.4, ahead 28,
  lookX -7.4, lookY -0.15, fov 60`. Standing FURTHER BACK with a TIGHTER lens instead of closer
  with a wide one: the trough, the face, the lip and the curl all fit in one frame, the wall
  recedes to a vanishing point instead of filling the screen, the beach and palms read over the
  crest, and the rider is still ~110 px. Verified by sweeping six rigs live with `__surf.cam`.
- **The face-height modifiers were halved** (`hi*1.1 -> hi*0.7`, `lo*0.9 -> lo*0.6`, etc.) so the
  rig still tells you where you are on the face without re-framing the shot every carve.
- **Speed blur cut to a quarter** (`0.055 -> 0.016`) and moved out to the corners
  (`smoothstep(0.10,0.62,r) -> (0.26,0.78,r)`). It is now a garnish, not a filter.
- **PACE IS HONEST NOW.** `need = target * u` (linear, the shape the money actually arrives in),
  and the readout stays quiet until `u > 0.20` instead of computing a ratio from noise. A new top
  tier reads `★ CRUSHING IT` above +25 %. R20's targets were left exactly as they are — the
  inflation was the curve, not the numbers (I tried re-pricing every beach by +15 % first, measured
  it against a full ride, found an idle run at -22 % by the halfway mark, and reverted).

### Verified with shot.mjs (zero console errors on every run)
Menu; opening seconds; carve; pump; aerial; landing; 18 s of continuous play; a 60 s run on
Jelly Alley; the win panel; the bail/wipeout path.

### Still weak — start the next round here (be honest)
- **THE WAVE FACE IS STILL A SMOOTH GRADIENT.** Better than R25 (you can see it as a wall now) but
  within 15 m it has no foam, no runners, no texture. I believe the remaining cause is that the
  face is a 14 m wide / 13 m high near-vertical surface, so ANY texture keyed on world x is
  compressed to a few pixels at the viewing angles we use. The fix is probably geometric, not
  shader: make the face LESS vertical (widen FACE_W or flatten the exponent) so it can be seen
  across its width, or add a second detail pass keyed on screen-space derivative instead of world x.
- **The near-camera white blobs (problem 9) are unfixed** — I did not find which pool emits them.
- **The left half of the frame is still dead.** Needs content: offshore sets rolling toward the
  camera, a headland, birds, other surfers down the line.
- **The beach is a flat desert plane with repeating red cones**, visible in every aerial.
- **Score pops** (problem 10) are untouched: small, grey, and they stack.
- **Frame rate is still unmeasured** since R21, and the camera now sees more of the ocean, so the
  overdraw probably went UP. Measure it.
- Carving still reads weakly: A/D moves the face meter and banks the horizon but the rider barely
  shifts on screen, so the core control has little visual consequence.
- Barrel Jam / Score Attack are reskinned levels; no per-beach medals; difficulty is still tuned
  on a run with no player input, not on a real beginner.
