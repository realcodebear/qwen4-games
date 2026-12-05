# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space, duck into barrels, collect GOLD RINGS, thread RIBBON GATES,
ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE windows for x2,
fight out of RIP CURRENTS, grab the PEARL, dodge the CLOSE-OUT wall, fight a HUNTER that
follows your line, hit REEF KICKERS for double-trick air, brace against GALE wind,
**thread SKY HOOPS in the air** and **cross the pull of WATERSPOUTS**.
**21 beaches + a bonus mode**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?win` results.
`window.__S.surge/jump/win/end/start`, `__surf.dbg()`, `__surf.cam(...)`, `__surf.ramp/hunter/
pod/gates/pearl/spout/hoops/win/fail`, `__T` are the inspection toolkit. shot.mjs `auto:` needs
`window.DBG`, which this game does not have — use `?play` plus `wait:` / `eval:` actions.

## Rounds 1-27 (condensed)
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
- **R22** ART DIRECTION part 2: rebuilt the upper face, re-banded the mesh, broke up the foam
  mask, low warm sun, readable landing call, deep-sea locked cells, calmer sparkles.
- **R23** NEW CONTENT: **THE HUNTER**, **REEF KICKERS**, **THE GALE**, four new beaches
  (16-19), three new section rhythms, three new HUD chips.
- **R24** READABILITY + THE RACE: collision-proof HUD layout, PACE READOUT, "passing your best",
  hunter beacon + wind-up, kicker rebuilt with fat bands, all 20 targets audited.
- **R25** THE WATER WAS FULL OF CONFETTI: real alias fixing with `pxFade`/`aliasFade`, specular
  exponent relaxes with distance, near-field chop cut, pace curve, rocks lifted at the waterline.
- **R26** CAMERA RE-RIG (further back, tighter lens, the whole wave in one frame), speed blur cut
  to a quarter, PACE MADE HONEST (`need = target*u`, quiet until u>0.20, a top CRUSHING tier).
- **R27** THE FACE, SOLVED: the face striations were keyed on world X (foreshortened to 2 px) and
  are now keyed on `vFace` (height); the trough shadow no longer darkens the whole open sea;
  deep water is not navy ink; aerial haze from 70-760 m; the wake is foam again; offshore SETS
  with whitecaps; foam puffs clamped. 75 fps.

## Round 28 (this round) — NEW CONTENT: THE AIR AND THE FUNNELS
Focus: real new content — a new mechanic, a new enemy, two new beaches.

### The 10 worst problems at the start of the round
1. **The air was empty.** Twenty-seven rounds of aerials are all scored off the rider's own body
   (spin/flip/grab). Nothing in front of him to fly AT, so a launch was a place to fidget and the
   whole vertical axis of the game had no purpose beyond a trick counter.
2. **Every hazard is a point you steer around.** There was no hazard with a FIELD: nothing in the
   game could reach you, drag you, or change the line you had already chosen.
3. **Nothing tall existed in the world.** The frame is one flat band of water from trough to
   horizon; the offshore sets are a few pixels high from an 8.8 m lens, so the left half of the
   frame has had no vertical content since R22 and never will.
4. **The beach is a flat sand plane** with repeating palms, huts and parasols, no shoreline, and
   it occupies half the frame on every beach where it is visible.
5. **The menu no longer fit.** 20 cards already touched the bottom of a 720 px screen; adding
   content pushed the last row, the kit selectors and the ride controls off-screen.
6. **The rock's white-water collar was a hard torus** and at 15 m it drew as a big grey-white
   CRESCENT lying on the face — the single most "what is that shape?" artifact in the game.
7. **Foam puffs were still bokeh discs** (96 px cap, fade only inside 8 m): every splash was a
   field of soft white circles over the wave.
8. **"LAND IT" stayed on screen through a wipeout** — the landing call is only refreshed while
   you are in the air, so a wipe mid-flight left it sitting over the splash for 2.3 s.
9. **The banner was a 690 px slab** that swallowed the top of the frame and wrapped to two lines
   on every teaching message.
10. **No per-new-mechanic feedback**: nothing told you a hoop chain existed, how many were left,
    or that you were being pulled.

### What I changed
- **SKY HOOPS (new mechanic).** Every launch lays a chain of glowing rings along the arc the
  rider is *actually going to fly*: the world scrolls at `G.spd`, so a hoop placed at
  `z = spd*t`, `y = y0 + vy*t - 10.5t²` arrives exactly `t` seconds from now. That is why every
  hoop is reachable — they are the shape of your own jump drawn in the air. Thread all of them
  for an AIR GAUNTLET bonus; miss some and you get `n/total`. New HUD chip with a per-chain
  counter, new section rhythm **THE AIR GAUNTLET** (`obj: hoop`), a goal-row counter, a stats
  line, and a teaching banner. Hoops and spouts are exempt from the near-lens cull (they were
  vanishing 12 m out, exactly when they mattered).
- **WATERSPOUTS (new enemy + new mechanic).** A 26 m funnel standing on the face with a dark
  inner core, a spinning sheath, 150 orbiting droplets and a soft churn disc at its foot. It has
  a **26 m suction field**: inside it, your line is dragged toward the funnel's own fp and your
  speed is eaten; inside 2.7 m it takes the board. Crossing one clean pays SPOUT PASSED. New
  chip (pull gauge), telegraph entry (`WATERSPOUT 45 M · CARVE UP`), section rhythm
  **THE FUNNELS**, goal-row counter. It is also the tallest object in the game.
- **Two new beaches** (20 Hoop Grand Prix — ramps + hoop chains; 21 Spout Alley — spouts, gale,
  close-outs), both in the unlock chain before Score Attack, which now also has spouts and
  hoops. Everything old still spawns exactly as before.
- **Fixes**: rock collar is now a soft foam disc (the crescent is gone); puff cap 96 -> 58 px and
  the near fade moved out to 13 m; `LAND IT` is cleared on every wipeout; the menu was tightened
  ~100 px (title, how-to, keys, grid, cells) so all 22 cards + kit + PRO fit at 720 px; hoop and
  gauntlet payouts re-based against the R20 economy (110 + 200+120n, not 200 + 420+260n);
  the how-to line and the goal row now teach both new things.

### Verified with shot.mjs (zero console errors on every run)
Menu (22 cards fit); beach 1 opening + carve + pump + aerial; the air gauntlet on beach 20 with
hoops threading and the chain chip; spouts on beach 21 at 110 m, 45 m and contact; a wipeout and
the fail path; the win panel; `checkNaN()` clean.

### Still weak — start the next round here (be honest)
- **The spout is still faint against a white lip.** The dark core helps but at 60 m it reads as a
  smear, not a funnel. It needs a stronger silhouette (a wider torn base, a visible debris ring,
  and maybe a dark shadow band painted on the water under it).
- **The spout's pull is invisible until it is beside you.** The chip works, but you cannot see the
  field. A ripple/curvature on the water inside 26 m would sell it.
- **The beach is still a flat sand plane** with repeating palms and huts, no shoreline foam, no
  wet sand, no surf line. It is the worst-looking part of the game and it is on screen half the
  time on some beaches.
- **The left half of the frame is still empty.** No headland, no island, no mist plumes, no
  down-the-line surfers. The spout is the only tall thing in the game.
- **The mid-field of the wave face (15-60 m) is still a smooth turquoise wash.**
- **The HUD is still three separate plates** with 6-9 px labels; it reads as an overlay, not as
  part of the game. The new hoop/spout chips make the left column longer and busier.
- **Carving still reads weakly** — A/D moves the face meter and banks the horizon but the rider
  barely shifts on screen.
- Difficulty of the two new beaches is tuned on an input-free run; a real beginner will lose all
  three boards to rocks on Spout Alley before they ever see two spouts.
