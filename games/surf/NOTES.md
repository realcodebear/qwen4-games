# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
thread RIBBON GATES, ride DOLPHINS out of the trough, skim hazards for CLOSE CALLS that fill
FEVER, ride SET WAVE windows for x2, fight out of RIP CURRENTS and grab the rare PEARL.
**13 beaches + an endless Score Attack**, 1-3 stars, boards + wetsuits unlock, PRO mode,
localStorage saves. `?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts,
`?auto` autoplays (the shot tool can only pass a query string — the fragment never arrives).

## Rounds 1-14 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead Space
  launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2-R6** art direction (ripple normals, form shading, low side sun, procedural sand); camera
  re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; CLOSE CALLS + FEVER; wave
  rebuilt so the camera is never inside it; palette + light rebuild; LOW BOARD CAM; night foam.
- **R7-R10** ocean palette, streaming foam trail, instanced clouds, radial blur; RIBBON GATES,
  DOLPHINS, KELP, TRICK CHAIN; RUN SECTIONS (own multiplier + objective + banner), PRO mode,
  live HUD, content density, results stats.
- **R11-R12** THREE-QUARTER SURF CAM, faceFpAt() camera-height fix, the lip always throws, board
  and rider proportions, spray doubled, wipeout rig; face palette, fog, scallop shells, churn
  foam, wake ribbon, four horizon landmasses, sea-glass HUD.
- **R13** RIP CURRENT + PEARL/PEARL RUSH, THE CHANNEL, beaches 12-13, menu fit to 720 px,
  `?all/?lvl/?play/?auto` debug switches.
- **R14** pop column (reverse-flow stack, 3 tiers), combo fuse bar, JUDGE GRADE S/A/B/C/D +
  coaching line + unlock callout, fail panel that names the gap, rated level grid, rip churn
  rebuilt as camera-facing puffs, rip re-balanced, sound on every structural beat.

## Round 15 (this round) — FULL PLAYTHROUGH POLISH
### The 10 worst problems in the frames at the start of the round
1. **The wipeout camera lost the rider completely.** Two thirds of a wipeout was a blank wall of
   teal — the look target was a point ahead on the wave while the tumbling body sat 6 m behind it.
2. **The wipeout splash was an opaque wall of 1.15 m sprites** at 3 m from the lens. Even when the
   body was in frame it was swallowed.
3. **The pop column sat dead centre at 52 %** — exactly on the rider, so "STOMPED +1,566" printed
   over the surfer it was celebrating.
4. **A wipeout had no text where your eyes were.** Only a banner at 17 % and no mention of how
   many boards were left; the lives strip did not react.
5. **The HUD stayed on screen behind the results panel with a DIFFERENT score on it** (the `.hide`
   class never won because `startRun` sets an inline opacity).
6. **The aerial rig put the rider 60 px tall in the top third** — the trick you set up was unreadable.
7. **Rocks rendered almost black** (0x4d5a66 + dark emissive) so a hazard 80 m away was a speck of
   dirt while the HUD was already shouting "ROCK 81 M". The foam collar was static and invisible.
8. **Numbers were formatted two ways on one frame**: the score panel said "8,785", the pops said
   "+5351".
9. **The wake was a flat white road** laid on the water (fully opaque rails).
10. **"Wave Logged"** was the 2-star win title — it read like a form being filed.

### What I changed
- **WIPEOUT RE-RIG (camera + look target).** The rig is now 9.2 m back / 3.6 m up / 2.6 m outboard,
  and in a wipeout the look target is aimed at the RIDER BY NAME (`camLook` is driven to
  `px, py+0.55, -1.2` instead of a point on the wave). The lens is also held 2.6 m over the water
  instead of 1.15 m, so it can never end up in the chop.
- **WIPEOUT SPLASH RESCALED.** bigSplash and the 26 droplets are 30-45 % smaller and shorter lived,
  so the mess reads as a mess and the body stays visible inside it.
- **WIPEOUT FEEDBACK.** A red `.pop.bad` in the pop column — "WIPEOUT · 2 BOARDS LEFT" / "OUT OF
  BOARDS" — and the lives strip flashes white for 0.4 s.
- **POP COLUMN MOVED** to 27 % / 46 % (the empty left-centre of the frame). Clear of the rider, the
  trick readout and the top panels.
- **AERIAL CAM TIGHTENED** (8.2 m / fov 70 → 6.1 m / fov 64, side 5.2 → 3.9): the rider now fills a
  fifth of the frame height and the beach still sits under them.
- **HAZARDS READ.** `hazMat` is lighter and warmer (0x7d8794, emissive 0x2a3540) and the rock's
  foam collar is 35 % larger and pulses outward twice a second. Rocks are now legible at 60 m.
- **HUD HIDDEN BEHIND THE VERDICT** — inline opacity fixed at all four call sites, so the panel is
  the only number on screen. Menu return is clean too.
- **NUMBER FORMATTING IS NOW ONE SYSTEM** — every pop groups thousands, matching the score panel.
- **WAKE RIBBON SOFTENED** — the churn cuts through the rails and the ribbon is a step lighter.
- **WIN TITLES**: Perfect Wave / Clean Set / Session Logged.

### Verified with shot.mjs (zero console errors on every run)
Menu, beach 1 at 2/4/5 s, pump + carve both ways, an aerial with the pop column beside it, a
wipeout at 0.5 / 1.4 / 2.4 s, the win panel, Ride Again, a 75 s autopilot run to the fail panel.

### Still weak — start the next round here (be honest)
- **The wipeout is better but not good.** The rider is now in frame and the splash is scaled, but
  the body is still a small dark shape inside foam; it needs a dedicated beat (camera holds, the
  body arcs up out of the water once, a white foam ring) rather than more camera tweaking.
- **The frame still changes very little over a ride.** Nothing in the WATER, the light or the sky
  responds to the section envelope. This is still the single biggest win available.
- **The left third of the frame is flat dark ocean** with a hard vertical seam where the wave face
  begins, on every small-wave beach. It needs off-peak swell, foam patches or birds in that water.
- **Composition is still face-heavy**: you often cannot see where the lip is until you are at it.
  The curved reef line (lip x as a function of z) from R11 is still not done.
- **The banner can still touch the rider's head during a high aerial** (banner at 17 %, rider at
  25-30 %).
- **Shells still spawn in a straight line** up the face, which reads as a queue of lemons rather
  than shells scattered on the water.
- **PRO mode is still only a multiplier + a star**, and pearls still have no telegraph before spawn.
- **No daily / streak mode.** The grade gives a number to beat per beach but nothing links beaches.
- **60 fps is assumed, not measured.** Nothing in the round profiled the frame; the rip puffs and
  the particle pool are the two things to watch first.
