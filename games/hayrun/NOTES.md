# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** campaign: contracts (quota + clock + load), score/combo, stars + best score in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge, landmarks.
**R5** fixed the runaway score / invisible stars bug, rebuilt the night contract and the river,
pulled the camera back, re-textured bales/road/grass, wooden toast pill, menu fixes.
**R6** golden bales, camera re-framed, lit-tinted grass, distance score, new delivery crane camera,
fail-card time, clocks loosened, start swoop, load feedback.
**R7** art direction: lit grass, higher-contrast lighting, contact shadows, de-neonised ground,
wider tree palette, 3-depth horizon, unified HUD panel, soft night beam (no more headlight blob).
**R8** content: 4 new contracts (12 total / 36 stars), sheep flocks, oncoming lorries, jump
kickers with a real air state, ramp readability, bounce light + softer grade, 12-card menu.
**R9** FUN: checkpoint gates with a perfect line + streak multiplier (the big one), trees rebuilt
as low-poly canopies, canopy dissolve around the camera, S/A/B/C ranks, gates in the result card,
night headlight readability, speed lines + tyre screech.
**R10** camera pulled closer/lower, brighter night sun, softer grade, ramp + air polish.

## Round 11 - focus: BUGS, CONTROLS, CAMERA AND GAME FEEL

### The 10 worst problems, found by playing 17 screenshots
1. **The handbrake was an emergency stop.** SPACE took you from 47 km/h to 0 in 0.4 s. The one
   button meant for fun did nothing but ruin the run.
2. **Steering threw you off the lane instantly.** 0.66 rad of lock at low speed = a 3.7 m turning
   radius on a 10.4 m road with a 4.8 m wide trailer. Tap A for half a second and you were in the
   hedge, and then the OFF ROAD penalty made it worse. The most common state in the first 20 s was
   "OFF ROAD - slow and rough".
3. **Coast-down drag was brutal** (`car.v -= v*0.6*dt` = -7 m/s per second off throttle). The rig
   felt dead the moment you lifted off W, and it made #1 look even worse.
4. **The camera cropped the rig.** 20 m boom at 7.2 m up with the aim point at head height put the
   trailer hard against the bottom edge and cut the load off, so you could never see the trailer
   swing - the thing the whole brief is about.
5. **The first 15 seconds were empty.** The first checkpoint sat at 17% of the route: 150 m, about
   fifteen seconds of nothing before there was any goal on screen.
6. **170 green cubes lying in the meadow.** The landmark hedgerows were still `inst(boxGeo, ...)`
   - plain axis-aligned bricks. R9 fixed the trees and left these, and up close they are the ugliest
   thing in the world.
7. **No drift feedback at all.** No skid marks, no dust from the locked wheels, no straw torn off
   the load, no camera change. Sliding was invisible.
8. **Score pops were unreadable** over bright grass (thin cream text, one soft shadow).
9. **The next checkpoint was nowhere in the HUD.** You had to spot the arch yourself, and the
   perfect-line offset was only discoverable by trial and error.
10. **A dropped bale was a silent death sentence.** Recovery exists in the code but nothing told
    the player, and the glow pulse was at 0.16 opacity in the grass. A run could become unwinnable
    with no warning and no idea why.

### What changed
- **Handbrake is now a drift.** Below 3.2 m/s it still brakes hard; above that it locks the tail
  only (-1.9 m/s^2), multiplies the yaw clamp by 1.45, adds 18% more steering lock and a `car.drift`
  value that the camera, the FOV and the audio all read.
- **Steering retuned.** Lock is now `lerp(0.44, 0.205, speed)`, the yaw clamp `lerp(1.0, 0.6, speed)`,
  and the wheel winds in faster when you reverse direction (11/s) and springs back at 15/s.
- **Verge assist.** Off the lane, the rig is pulled gently back towards the centre line
  (up to 3.4 m/s, weaker at speed) instead of bogging down in the hedge. A mistake now costs
  seconds, not the run.
- **Road widened** 5.2 -> 6.0 half width, so a 4.8 m trailer has real room to correct in.
- **Physics retune**: ENGINE 6.4 -> 8.0, coast-down 0.6 -> 0.26, surface drag eased. 0-50 km/h in
  about three seconds now, and the rig rolls.
- **Camera re-framed**: 22.5 m boom, 9.0 m up, aim point 27-36 m ahead and 1.2 m high. The whole rig
  sits in the lower third with the lane owning the frame; FOV 54 -> 70 with speed and drift.
- **First gate at 40 m** (was 150 m). Gates are now spread `0.05 + k*0.83/(n-1)` so the last one
  still lands at 88%.
- **Skid marks**: a pooled 200-instance InstancedMesh of ground quads, laid down by the rear wheels
  while drifting / sliding / off road, shrink-faded out over 1.6 s. No per-frame allocation.
- **Drift FX**: dust plumes off the locked wheels and straw torn off the sliding stack.
- **HUD**: new `#gnxt` pill in the progress bar - `> GATE 43 m - LINE LEFT`, scaling up inside
  60 m, turning green on ALL GATES CLEARED. Progress bar thickened and the panel widened.
- **Floating score text** got a hard 4-way dark outline, so it reads over grass, sky and night.
- **Landmark hedgerows** now use the lumpy shrub blob (`bushGeo` + vertex colours) instead of boxes.
- **Dropped bales** are announced (`BALE ON THE ROAD - drive over it to reload`) and the recovery
  glow was raised from 0.16 to a pulsing 0.42-0.70 with a scale throb.
- Toast/menu text no longer promises a "gold patch" that never renders; it names the pylons.
- Verified: 60 fps in headless, zero console errors on contract 1 and 8, a full autopilot run to a
  win card, the fail card, and the night contract.

### Still weak (start the next round here)
- **Still one route.** Twelve contracts share the same 866 m. A second track or a return leg is
  still the single biggest gap, and now that the driving feels good it is the most obvious one.
- **No new mode.** Still one delivery per contract. A gauntlet/endless lap with escalating hazards
  and the gates re-armed each lap would give the "one more try" hook.
- **The painted perfect-line patch DOES render now** (white chevrons on the dirt between the
  pylons - visible after the road was widened), but it is low contrast against the dirt and easy
  to miss at 60 m. Make it brighter / add a glow ring.
- **The trailer is not pulled back by the verge assist** - the tractor gets nudged onto the lane and
  the trailer can be left sitting in the grass on a jackknife.
- **Night is still muddy**: black sky with lens-scratch rain streaks, a daylight-bright green tree
  against a navy field, and a blown-out white box (a lit prop) near the road edge.
- **The road now reads a little wide and empty** at 12 m - it needs more ruts, patches, puddles or
  stones down the middle so the extra width is not dead space.
- **Trucks are dumb**: they always swerve the same way and never meet each other.
- **Air physics is per-ramp only**; bumps still just clamp `car.hop`.
- **Sound has never been heard by a human**; the screech, gate cues and new drift cues are untested.
- **Perf is only verified in headless** (~60 fps there); the skid-mesh rewrite, 10k grass
  instances and the composer are unmeasured on real hardware.
- **No touch/mouse controls**; keyboard only, so it is unplayable on a tablet.
