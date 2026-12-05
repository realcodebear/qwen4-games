# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank -> chain blazes for a combo -> beat your bonus objectives.

## Structure
13 missions + ENDLESS (Night Siege) + a WATCH AUTOPILOT demo. Level-select cards with stars,
best score, mechanic chips, 3 stars + localStorage, `#all` unlocks. ESC pause, R restart, M mute.

## Rounds 1-10 (summary)
- **R1** flight model + chase camera, fires, rooftop collision, water jet, HUD.
  **R2** dusk art direction, real asphalt/facade/roof textures, instanced traffic.
  **R3** minimap, burning cars, winch rescues, gas cylinders, fire spread, hull damage.
  **R4** water jet rebuilt, results screen, bonus objectives, marker de-stacking, FIRE SURGES.
  **R5** balance + water economy, autopilot as a test harness. **R6** blaze billboards, camera
  reframe. **R7** lighting/fog pass, incandescent fire heart, PLUME card, road tile rewrite.
  **R8** building COLLAPSE + rubble, the WATER TENDER refill route, EMBER STORMS, 2 missions,
  mission cards with mechanic chips, wider jet. **R9** polish (tension beat, smoke, HUD).
  **R10** balance rebuilt (the game was UNWINNABLE — a neglected blaze killed its tower in
  23 s), fog/art pass, smoke border fix, hint+alerts moved off centre, markers capped, results
  card + city orbit camera, copy fix, colour-grade ShaderPass.

## Round 11 (this round) — focus: bugs, controls, camera, game feel
### The 10 worst problems found by playing it (shot.mjs, 20+ screenshots)
1. **THE WATER JET WAS AN OPAQUE WHITE PLASTIC CONE.** `jetGeo` was a 0.42 -> 1.85 m
   cylinder at up to 0.95 alpha with a fat additive core inside it. Spraying — the one verb
   the whole game is built on — looked like hanging an ice-cream cone (and later an icicle)
   off the belly. There was no droplet structure and no readable impact.
2. **EVERY FIRE WAS A GIANT OPAQUE ORANGE TRAFFIC CONE.** `fh = 11.5 + heat*13` = up to
   **24 m tall and 15 m wide on a 17 m block**, and on top of the flame card sat
   `core`, an actual `ConeGeometry` at `fh*0.52` and additive — a second solid cone
   stacked on the first. The blaze swallowed its whole tower and read as plastic.
3. **A 70 px WHITE BALL FLOATING IN THE SKY, EVERY TIME YOU SPRAYED.** The particle pools
   all shared a 70 px point-size clamp; a water droplet that got within ~10 m of the lens
   clamped to a hard 70 px white disc parked over the city. Found by bisecting the pools
   (hiding `splash` made it vanish).
4. **THE SOAK BAR AND THE HINT STRIP OVERLAPPED.** `#soak` at bottom:96px (30 px tall) and
   the two-line `#hint` at bottom:72px (44 px tall) occupied the same band — the collision
   happened exactly while you were spraying, i.e. the only time both are alive.
5. **THE CITY READ AS NIGHT, NOT DUSK.** Unlit window glass was painted `#141c2c` —
   near-black NAVY covering ~34% of every facade — so no matter how much light was aimed at
   a tower its shadow side went dark blue. The `fill` light was also a cool copy of the sky
   light. Flagged in R7/R8/R9/R10 and never actually fixed at the source.
6. **WATER ECONOMY WAS BRUTAL.** 13 %/s drain = a full tank in 7.7 s; one blaze cost
   40-65% of it. Measured 100% -> 31% in five seconds. The loop was "spray, fly to the
   tender, spray".
7. **THE HELI COULD HANG OFF THE FRAME EDGE.** The reframe loop only demanded the heli be
   inside NDC x -0.55..0.55, which still let the tail boom and rotor leave the screen at
   spawn — the very first frame a player sees.
8. **SCORE POPS WERE BARE TEXT OVER A BUSY SKYLINE.** "FIRE OUT! +150" was 19 px green with
   a text-shadow, over a brown city: half unreadable, and it landed dead centre.
9. **THE MINIMAP INVERTED ITS OWN HIERARCHY.** The city blocks were drawn *brighter* than
   the fires, so the map read as a grid of pale blue tiles with a few orange specks on it.
   The blazes — the only thing you need to find — were the least visible thing on it.
10. **"PAUSED" WAS BARE TEXT DEAD CENTRE** over the helicopter, the exact thing R10 fixed
    for the results panel but missed here.

### What I changed
- **WATER JET REWRITTEN (1).** The sheet is now a *hint* of a body: geometry narrowed to
  0.26 -> 0.92 m, alpha capped at 0.42 with a grain break-up term, additive core at 0.34.
  The read is carried by **droplets**: 9 streaked drops a frame leaving the nozzle at
  20-29 m/s in a narrow cone, a second mid-air break-up burst, and a 7-drop impact ring
  thrown along the surface. `jetFan` is now a low wide mist skirt instead of a white cone.
- **FIRES RESHAPED (2).** `fw` 15.2 -> 9.6 m, `fh` 24.5 -> 14.2 m; the additive core cone
  went from `fh*0.52` to `fh*0.30` (a squat base glow, not a stacked cone); the flame mask
  noise amplitude went 1.35 -> 2.05 with a crisper alpha ramp so it tears into separate
  tongues with real gaps; the smoke shell is wider and stronger so the read is
  "fire + smoke column" rather than "orange triangle". Menu hero blaze rescaled to match.
- **POOL CLAMP IS NOW PER-POOL (3).** `makePool(..., pmaxPx)`; water uses 26 px. The sky
  ball is gone (verified by screenshot before/after).
- **HUD COLLISION FIXED (4).** `#soak` moved to bottom:112px and the hint now fades out the
  moment the soak bar appears — you never see both.
- **DUSK LIGHT FIXED AT THE SOURCE (5).** Unlit glass is now a vertical sky reflection
  (warm near the horizon, cool at the roofline) instead of flat navy; the facade base
  gradient lift went -0.42 -> -0.26; the fill light is a warm `0xffd8b0` bounce at 1.35
  instead of a cool sky copy. The city finally reads as a sunset city with depth.
- **ECONOMY (6).** Drain 13 -> 8 %/s (measured 8.5 %/s in-page). A tank now covers ~3-5
  blazes with the tender as the fast route instead of a hard requirement.
- **CAMERA (7).** Reframe box tightened to x -0.40..0.40, y -0.26..0.34: the heli is always
  fully in frame, including the first frame of a mission.
- **POPS (8).** Every pop is now a dark pill with a coloured rim; `.big` bumped to 24 px.
- **MINIMAP (9).** Blocks darkened ~45% and desaturated, fire dots 18% bigger — the blazes
  are now the only thing that pops.
- **PAUSE (10).** On a card with a rim, and it carries the control list with it.

### Still weak (start the next round here)
- **The jet still reads a little "cone"** at cruise distance — the droplets are small
  enough that the sheet dominates again past ~25 m. It needs either a wider droplet spread
  or a subtle spray-cone decal at the target.
- **Fires are still too CLEAN.** I cut the size and added smoke, but a blaze at 90% heat
  should throw embers, blacken its roof and light the neighbouring facades much harder.
  The fire light pool is 4 lights and they are subtle; the towers next to a blaze barely
  change colour.
- **The ground outside the play area is a flat brown void** with sparse dark blocks. At the
  city edge (visible on every mission) the right half of the screen can be empty dirt. The
  suburbs ring needs roads and lit windows, or the play-area boundary needs a real edge.
- **Camera occlusion is still a fudge**: it lifts the camera above any roof box it lands
  in, which pops rather than slides, and at low altitude between towers it still clips.
- **Difficulty is still only measured with the autopilot on mission 1.** Missions 2-13 have
  never been played through end to end. With the new 8 %/s drain the early missions are
  probably now too EASY; 12-13 (storms + spread + tender routing) are untested.
- **No music**, no heat shimmer, no rain-on-glass, and the mission hints are still text.
- **No "night report" on the lose screen** — it lists numbers rather than showing the city
  you failed to save (the camera helps, the panel does not).
- **The tender is still only a refill** (no crew, no hose, nothing to defend) and ember
  storms are still a scripted timer that never reacts to how you are doing.
