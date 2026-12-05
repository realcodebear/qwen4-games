# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden RINGS,
thread RIBBON GATES, ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE
windows for x2, fight out of RIP CURRENTS, grab the PEARL — and dodge the CLOSE-OUT, a wall of
whitewater that owns half the face with no line through it.
**15 beaches + 2 bonus modes**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?auto` autoplays,
`?win` results. `window.__S.surge(hi,z)` forces a close-out, `__S.surgeInfo()` dumps live surge
state, `__surf.dbg()` prints state, `__S.nanScan()` scans geometry for NaN.

## Rounds 1-18 (condensed)
- **R1-R6** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead
  Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework; art direction
  (ripple normals, low side sun, procedural sand); SET WAVES x2; driftwood; Score Attack;
  CLOSE CALLS + FEVER; palette rebuild; LOW BOARD CAM.
- **R7-R10** ocean palette, streaming foam trail, instanced clouds, radial blur; RIBBON GATES,
  DOLPHINS, KELP, TRICK CHAIN; RUN SECTIONS (own multiplier + objective + banner), PRO mode,
  live HUD, results stats.
- **R11-R12** THREE-QUARTER SURF CAM, faceFpAt() camera-height fix, the lip always throws, rider
  proportions, spray doubled, wipeout rig; horizon landmasses, sea-glass HUD.
- **R13-R14** RIP CURRENT + PEARL RUSH, beaches 12-13, menu fit to 720 px, debug switches;
  pop column, combo fuse, JUDGE GRADE S-D + coaching line, fail panel, rated level grid.
- **R15-R16** wipeout cam re-rig, splash rescale, HUD hidden behind the verdict, one number format;
  **THE CAMERA WAS THE GAME** — base rig looks DOWN THE LINE, lens height is the face meter,
  carve banks the horizon.
- **R17** ART DIRECTION: three-lobe ocean specular, swell bands + whitecaps, chroma to zero,
  gold rings, rider arms/hair, cloud fresnel, wet basalt rocks.
- **R18** THE CLOSE-OUT as a new hazard class (high/low bands, telegraph chip, beach 14, Barrel Jam
  challenge mode), generalised mode plumbing.

## Round 19 (this round) — fun & depth: making the close-out real and the aerial a skill
Focus was the user's: difficulty curve, variety, goals, rewards, juice.

### The 10 worst problems I found by playing it
1. **The close-out was invisible.** A wall of whitewater that kills you projected to a white
   smudge 40 px wide at 30 m. Unfair by definition.
2. **`SURGE_RISE = 0.50` made the telegraph a lie.** Clearing needed 9.5 m of air on Whiteout
   Alley; the highest jump in the game peaks at 6.6 m. "or SPACE" was never achievable — every
   close-out was carve-or-die, so the "read the wall" half of the mechanic did not exist.
3. **The surge texture's alpha mask erased 80% of the mesh.** It was painted for a sheet whose v
   axis meant "height above the face"; the rebuilt wall kept the mask and was transparent above
   v=0.20. (Found by adding `__S.surgeInfo()` and reading screen-space coordinates.)
4. **`__S.surge()` moved the WRONG object** — it grabbed the first `on` entry of the requested
   pool, which was usually an older surge far up the line, so every test screenshot was of a
   different hazard than the one being tested.
5. **The dodge paid for standing still.** `SHAVED IT` fired whenever the wall passed within 2.8 m
   of z even if you had never been inside its band.
6. **No read of WHICH half of the face was blocked.** "GO LOW ▼" makes you guess how low.
7. **Bailing was a coin flip with no warning.** 55° out and you lost a board; the only cue that
   you were about to eat it was a small green glow on a side panel you are not looking at.
8. **The fail panel listed every failure at once** ("98% short on score · 5 tricks short · 4 tubes
   short · made it 3% of the way") — a slap, not a next step.
9. **The wipeout spoke twice** (banner "WIPEOUT" + pop "WIPEOUT · 2 BOARDS LEFT"), so the one
   number that matters was buried in a repeated word.
10. **The wave's front face is a smooth card.** The close-out's flat curtain showed it: a plain
    white sheet with no depth cue until the puff bank landed on it.

### What I changed
- **THE CLOSE-OUT IS A MASS NOW.** `surgeGeo` rebuilt: a flat FRONT FACE standing at a constant z
  (11 m deep along the line) with a crest that rolls back over and spills down the back, spanning
  the whole face trough-to-lip so it reads as a wall crossing the wave; the danger band stands at
  full height and a 2 m skirt of churn runs either side so you can see where it starts. Plus a
  230-puff foam bank (round sprites, unit-face coords, one draw call) filling the crest and the
  front face, and the dark back sheet removed (it poked above the crest as a rectangle in the sky).
- **A DANGER BAND painted on the water** across exactly the fp range the wall owns — animated
  hazard stripes, additive, pulsing faster as the wall closes. The wall is edge-on half the time;
  the band lying on the face says "this half is blocked" from any angle.
- **FACE PRESSURE METER** in the telegraph chip: a strip of the face with the blocked band striped
  on it and a live dot for you, green when you are clear and red when you are not.
- **READ WINDOW**: 34 m out the world slows to 0.45x for half a second with a banner, so the wall
  is a set piece you plan for instead of a rock with a bigger hitbox.
- **FAIR + EARNED DODGE.** The wall now remembers whether it actually owned the half of the face
  you were on (`o.cov`); sitting in the clear half pays nothing ("WALL MISSED — no pay"). Carving
  out of the band inside 10 m pays 1.5x as LAST-SECOND CARVE. Being airborne clears it, which is
  the real skill: launch early enough and you are over the top when it lands.
- **LANDING CALL.** A centred bar + "STRAIGHTEN / LAND IT" appears in the last 6 m of the drop,
  red while you are crooked and green the instant the trick is landable (alignment + calm blend).
- **SKETCHY LANDING** tier: a landing that is off but not wild costs the combo, 38% of your speed
  and some fever instead of a board — once per clean streak. Only a wild landing, or a second
  sketchy one, takes the board. The aerial is now a risk ladder, not a coin flip.
- **Fail panel names ONE gap** (the costliest, score weighted 1.5x), plus % of the beach covered
  and your best score for that beach.
- **Wipeout pop** now carries only the boards-left number; the banner owns the word WIPEOUT.
- `__S.surgeInfo()` debug helper (live surge z, height, band, screen-space position) — this is
  what found problems 3 and 4.

### Verified with shot.mjs (zero console errors on every run)
Menu, Turtle Cove ride, Barrel Bay aerial + STOMP, Whiteout Alley high and low close-outs at
30 m / 22 m / 18 m, the read-window slow-mo, Barrel Jam, Big Wave Day autoplay wipeout, win panel,
fail panel with the new single-gap line.

### Still weak — start the next round here (be honest)
- **The close-out wall is now readable but reads as a smooth white CARD** up close — the foam
  texture boils but there is no shading gradient across the mass, so it looks painted, not wet.
  It needs a vertical light ramp (dark at the base, blown at the crest) baked into the texture and
  a second, slower-scrolling layer for parallax.
- **The right half of the frame is still a smooth cyan gradient** mid-face (R17 carry-over). The
  mid-field detail dies and there is still no sun in frame, so the glitter path has no source.
- **Score targets have never been re-tuned** against the real flow rate; x3-x6 combos still arrive
  inside 4 s of riding and the target bar sits near zero for the first 40 s of a run.
- **Barrel Jam and Score Attack are still reskinned levels**: no separate scoring rule, no mode
  HUD, no unlock reward beyond a star.
- **The lip curl is still soft** (R18 carry-over): no hard overhanging silhouette against the sky.
- **Arms read as T-pose stubs** at chase-cam distance; they need an elbow and a carve-driven pose.
- **No per-beach replay hook** beyond stars and best score — no challenge list, no medals to chase
  on a beach you have already 3-starred.
- **60 fps is assumed, not measured**, and the surge added a 230-point cloud plus a band mesh per
  active wall (max 4).
- **The landing call has never been seen by a human player** — the shot tooling keeps landing the
  trick before the screenshot fires. Verify it in a real session before tuning the thresholds.
