# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space, duck into barrels, collect GOLD RINGS, thread RIBBON GATES,
ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE windows for x2,
fight out of RIP CURRENTS, grab the PEARL, dodge the CLOSE-OUT wall, fight a HUNTER that
follows your line, hit REEF KICKERS for double-trick air, and brace against GALE wind.
**19 beaches + a bonus mode**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?win` results,
`#nosea` / `#nolip` hide the ocean / lip.
`window.__S.surge()`, `__S.jump()`, `__surf.dbg()`, `__surf.cam(...)`, `__surf.ramp/hunter/pod/
gates/pearl/win/fail`, `__T` are the inspection toolkit. shot.mjs `auto:` needs `window.DBG`
which this game does not have — use `?play` in the URL plus `wait:` / `eval:` actions.

## Rounds 1-26 (condensed)
- **R1-R6** dead attract mode killed; chase rig rebuilt; sets and lulls; the dead Space launch
  fixed; scoring re-based; shells magnetised; bigger wipeout; HUD rework; art direction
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
- **R18-R19** THE CLOSE-OUT as a hazard class, then made fair: FOAM MASS with a front face, a
  painted DANGER BAND, a FACE PRESSURE METER, a 34 m READ WINDOW slow-mo, a SKETCHY tier.
- **R20** THE SCORE ECONOMY WAS BROKEN. Rebased every payout, cut the flow trickle, retargeted
  every beach (TARGET_SCALE 1.5, STAR3_SCALE 2.15); pickups moved onto the water.
- **R21** CAMERA RE-RIG (rider 45 px -> 115 px), the curl thinned, aliasing cut, FEVER/COMBO
  reined in, pops moved onto the rider. **62 fps.**
- **R22** ART DIRECTION part 2: proved with a per-pixel vFace pass that the flat region was the
  UPPER FACE; rebuilt it, re-banded the mesh, broke up the foam mask, low warm sun, readable
  landing call, deep-sea locked cells, calmer sparkles.
- **R23** NEW CONTENT: **THE HUNTER**, **REEF KICKERS**, **THE GALE**, four new beaches
  (16-19), three new section rhythms, three new HUD chips.
- **R24** READABILITY + THE RACE: collision-proof HUD layout, PACE READOUT, "passing your best",
  hunter beacon + wind-up, kicker rebuilt with fat bands, all 20 targets audited.
- **R25** THE WATER WAS FULL OF CONFETTI: real alias fixing with `pxFade`/`aliasFade`, specular
  exponent relaxes with distance, near-field chop cut, pace curve, rocks lifted at the waterline.
- **R26** CAMERA RE-RIG (further back, tighter lens, the whole wave in one frame), speed blur cut
  to a quarter, PACE MADE HONEST (`need = target*u`, quiet until u>0.20, a top CRUSHING tier).

## Round 27 (this round) — THE FACE, SOLVED
Focus: visual quality and art direction.

### The 10 worst problems at the start of the round
1. **The wave face was still an airbrushed gradient.** Twenty-six rounds of "deeper striations"
   did nothing because every striation was keyed on world **X** — and the chase cam looks at the
   face 8 degrees off its surface, so a metre across the face is 2-3 pixels. The detail was
   destroyed by projection before the tonemap ever saw it.
2. **The trough shadow was eating the ocean.** `col *= 0.26 + 0.96*form` applied to everything
   with `vFace <= 0` — which is *all* open sea — so the entire outboard two-thirds of the world
   rendered at a quarter brightness. That, not "the left half is empty", was why the left half
   was a dead navy slab with no detail at any distance.
3. **Deep water went to near-black navy.** `mix(col, uDeep*0.80, ...)` past x=80 made the darkest
   thing in the frame the water on the left while the sky above it was the brightest.
4. **No aerial perspective anywhere.** `uFogNear` is 420 m, so nothing in the playfield was ever
   hazed: the water 300 m away sat at exactly the same value as the water under the board. Every
   depth cue in the frame came from size alone.
5. **The wake was a laser.** The ribbon's rails were brightest exactly where the geometry ends,
   so the wake drew as a hard-edged pure-white stick from the board to the bottom of the frame.
6. **Score pops were the least readable thing on screen** (21 px pale cyan, stacking into one
   column), for the single most important feedback in the game.
7. **The speed blur still smeared the bottom-left water** into ribbons even at R26's quarter
   strength, because the taps still started at r=0.26.
8. **Foam puffs turned into bokeh discs.** Both foam clouds used `PointsMaterial` with
   sizeAttenuation, so a puff 2 m from the lens drew as a 400 px soft white disc over the wave —
   the "big soft white blobs" nobody had identified since R19.
9. **Nothing out past the break.** No sets, no swell lines, no whitecaps between the wave and the
   horizon: the middle distance did not exist.
10. **The rider had no bright/dark partner.** The composition was one continuous mid-cyan field
    from the trough to the horizon, so nothing in the frame separated.

### What I changed
- **THE FACE IS NOW KEYED ON HEIGHT, NOT ON X (the big one).** A new block in the ocean fragment
  shader builds the face out of `vFace` — the one axis the lens does not foreshorten, worth
  300-600 px of frame — instead of world x: seven laminar sheets down the wall (sunlit crest of
  each fold, shadowed foot), a second slower fold so the rhythm is not a comb, and thin bright
  runners of already-peeled water sliding between them, masked by a slow noise so they break up.
  These read at 5 m and at 200 m alike. This is the first round where the face has structure in
  the screenshot rather than in the shader source.
- **THE OCEAN IS NOT DARK ANY MORE.** The trough shadow now falls off within 34 m of the face
  (`mix(1.0, 0.26+0.96*form, shelf)`), deep water is `mix(uDeep,uMid,0.42)` instead of navy ink,
  and every surface fades into horizon haze from 70-760 m (harder out to sea). The frame finally
  has a bright side and a dark side, and a middle distance.
- **OFFSHORE SETS.** Four swell lines standing 24/61/120/201 m out past the break, each gated by
  its own travelling set window, with whitecaps scattered where a set is firing, a lit seaward
  face and dark water behind. One noise field plus four Gaussians.
- **THE WAKE IS FOAM AGAIN.** The rails now peak *inside* the ribbon and fade to nothing at its
  edge, the width profile is wider, the alpha falls off along its length and again as the tail
  runs toward the lens.
- **FOAM PUFFS CLAMPED.** Both clouds moved to a small shared `puffMaterial()` shader: 96 px size
  cap, full fade inside 8 m of the lens, texture-tinted. The near-camera bokeh discs are gone.
- **Speed blur is a corner effect** (`0.016 -> 0.008`, taps start at r=0.42).
- **Score pops**: 26/38/19 px, the pickup pop is gold, and each new line is nudged sideways so a
  burst fans out instead of stacking.

### Verified with shot.mjs (zero console errors on every run)
Menu; the opening seconds; pump; carve; aerial; 18 s of continuous play; barrel section; the win
panel; the wipeout path. **75 fps** measured in headless Chrome at 1280x720 (the first real
measurement since R21 — the ocean overdraw is fine).

### Still weak — start the next round here (be honest)
- **The mid-field of the face (15-60 m) is still soft.** The sheets read in the near and upper
  face but between them and the crest the water is still a smooth turquoise wash. The next step
  is probably a screen-space detail pass (derivative-keyed) rather than more world-space terms.
- **The left half is better but not filled.** The offshore ridges are only a few pixels tall from
  an 8.8 m lens, so surface detail there can never read. It needs TALL content: mist plumes on
  the distant sets, a headland or island on that side, birds, other surfers down the line.
- **The beach is a flat sand plane with repeating palms** and is only visible in some sections.
- **The HUD is still three separate plates** with 6-9 px labels. It is legible but it reads as an
  overlay, not as part of the game; it wants one composition, not three.
- **Carving still reads weakly** — A/D moves the face meter and banks the horizon but the rider
  barely shifts on screen.
- Barrel Jam / Score Attack are reskinned levels; no per-beach medals; difficulty is tuned on an
  input-free run, not on a real beginner.
