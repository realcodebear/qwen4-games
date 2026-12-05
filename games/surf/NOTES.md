# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space, duck into barrels, collect GOLD RINGS, thread RIBBON GATES,
ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE windows for x2,
fight out of RIP CURRENTS, grab the PEARL, dodge the CLOSE-OUT wall, fight a HUNTER that
follows your line, hit REEF KICKERS for double-trick air, and brace against GALE wind.
**19 beaches + a bonus mode**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?auto` autoplays,
`?win` results, `#nosea` / `#nolip` hide the ocean / lip for probing.
`window.__S.surge()`, `__S.jump()`, `__surf.dbg()`, `__surf.hunter()`, `__surf.ramp(n)`,
`__surf.cam(...)`, `__T` and shot.mjs `eval:` are the inspection toolkit.

## Rounds 1-23 (condensed)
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
  cut the flow trickle 41/s -> 14/s, retargeted every beach; pickups moved onto the water.
- **R21** CAMERA RE-RIG (rider 45 px -> 115 px), the curl thinned, aliasing cut, FEVER/COMBO
  reined in, pops moved onto the rider. **62 fps.**
- **R22** ART DIRECTION, part 2: proved with a per-pixel vFace pass that the flat region was the
  UPPER FACE; rebuilt it (waterfall stripes, lumps, runners), re-banded the mesh, broke up the
  foam mask, low warm sun, readable landing call, deep-sea locked cells, calmer sparkles.
- **R23** NEW CONTENT: **THE HUNTER** (an enemy that holds station ahead and homes your line —
  lead is the fight; out-swim it past 52 m for +900), **REEF KICKERS** (a launch wedge in the
  middle of the traffic, 2.6 s of x2 tricks), **THE GALE** (steady sway + gusts that push you up
  or down the face, 90 wind streaks, WIND chip), four new beaches (16 Storm Break, 17 Hunter
  Reef, 18 Kicker Bay, 19 Typhoon Alley), three new section rhythms, three new HUD chips.


## Round 24 (condensed) — READABILITY + THE RACE
HUD layout made collision-proof (252 px chip column, banner capped at 690 px); PACE READOUT added;
"passing your best" moment; the hunter got a red beacon column and a visible wind-up; the kicker was
rebuilt as a long shallow wedge with fat bands and a cyan beacon; all 20 beach targets audited
(5.0-6.0 points/metre, no outliers).

## Round 25 (this round) — THE WATER WAS FULL OF CONFETTI
Focus: full-playthrough polish. Fourteen screenshots across the menu, the opening seconds, carve /
pump / aerial / land / wipeout / fail / win, and two different beaches.

### The 10 worst problems at the start of the round
1. **The ocean was covered in coloured confetti.** Hundreds of 1-pixel white/yellow/purple commas
   over every flat-water region. Four previous rounds had chased this by lowering frequencies,
   which only moves the aliasing distance. In a still it read as dirt on the screen; it was the
   single most "broken renderer" thing in the game.
2. **The ripple NORMALS aliased too**, so the sun spike fired in isolated pixels — the second half
   of the same bug, and the reason lowering the noise frequency never fixed it.
3. **The specular exponent was a frequency.** A 110-exponent spike on far water is a one-pixel hit
   by definition; the "sun road" was scattered commas instead of a road.
4. **The near-field chop was 6-10 cm cells at 10 m** (`vW.x*9.5` and `*17.0`): hard white dashes
   with a purple smear right under the lens, in the bottom third of every frame.
5. **The pace line cried wolf.** At 4.6 s a perfectly good line read `-73% BEHIND — GO BIG`. The
   straight-line model expects the money in the first tenth of the ride, where no money exists.
6. **The banner was 42 % opaque.** Over sky and lip it washed to grey-on-white; the PEARL banner
   ("something glowing in the set") was effectively unreadable.
7. **Rocks were near-black at the waterline** — a smudge of shadow on bright turquoise, findable
   only from the text warning (R24 admitted this and did not fix it).
8. **The waterfall stripes** (`sin(vW.x*15.0)`, 42 cm wavelength) were a high-contrast term with
   no distance fade at all — the last big source of near-field speckle.
9. **Frame rate had not been measured since R21**, while two beacons and a ramp were added.
10. **The full loop was never walked end to end in one session** — the fail panel, the win panel
    and the restart path were each only checked in isolation.

### What I changed
- **ALIASING IS NOW FIXED PROPERLY, with measurement instead of guessing.** Two new shader helpers:
  `pxFade(uv)` (cell size in pixels via `fwidth`) and `aliasFade(phase)` (phase change per pixel;
  above ~PI a term can only render as noise). Every high-frequency term — glitter, spark, spark2,
  fleck, chop, chop2, fine, cross, cross2, stA, stB — is now faded out at exactly the distance
  where it stops being resolvable, and pulled toward its mean so water SMOOTHS instead of strobing.
  The near-field chop frequencies were also cut (9.5 -> 3.6, 17 -> 7) and softened.
- **The ripple-normal perturbation fades with the pixel footprint**, and the specular exponent now
  relaxes from 110 to 26 with distance: hard chop sparkle up close, a broad clean sheen far away.
  Result: the confetti is gone from the whole frame — verified on beach 1 and beach 5, and the
  water now looks like water at every distance instead of a noise field up to 40 m.
- **PACE CURVE**: the expectation is `target * u^1.5`, the same shape as the actual payout curve.
  The opening seconds now read `-5% HOLD THE LINE` instead of `-73% BEHIND`, autoplay reads
  +130 % to +180 %, and a bad line still reads clearly behind later in the ride.
- **Banner plate** darkened to 80 % with an inset edge and a drop shadow: readable over sky,
  over the white lip, and over the close-out foam.
- **Rocks lifted** from near-black basalt to mid slate at the waterline with a sun-bleached crown:
  the silhouette separates from the water at distance without becoming a grey block.
- **Full loop walked**: menu -> play -> carve/pump/aerial/land -> wipeout -> fail panel -> win
  panel -> ride again, on two beaches, with zero console errors and `nanScan` clean.

### Verified with shot.mjs (zero console errors on every run, NANSCAN clean)
Menu; opening seconds; carve left/right; pump; aerial + LAND IT; landing; wipeout; fail panel;
win panel; Shark Point (beach 5) with the shark chip live; before/after pairs for every shader fix.

### Still weak — start the next round here (be honest)
- **THE CAMERA IS STILL THE BIGGEST WEAKNESS AND I DID NOT TOUCH IT.** The rider sits at ~57 %
  across the frame, the wave fills the right third as a soft out-of-focus mass, and the ENTIRE
  left half is flat open sea with nothing in it. Real surf footage has the beach and the peak
  over the lip; here the beach is a 20 px strip on the horizon. This is the next round's job:
  the composition, not the shader.
- **The wave wall is soft.** Everything within 15 m of the lens is a smooth blur with no foam
  detail — the crest churn reads as cloud, not water.
- **Frame rate is still unmeasured.** The shader got cheaper (fewer aliases, simpler normals far
  out) but nobody has put a number on it since R21.
- The kicker still does not read as a ramp from the only angle you see it (R24's note stands).
- The beach is a flat desert plane with repeating red cones, visible in every aerial.
- Barrel Jam / Score Attack are reskinned levels; no per-beach medals; the difficulty curve is
  still tuned on autoplay, not on a real beginner run.
