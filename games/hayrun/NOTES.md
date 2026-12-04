# Hay Run - round notes

## Round 1 - focus: bugs, controls, camera, game feel

### The 10 worst problems found by playing (screenshots + a scripted driver)
1. **No start screen.** The game was already rolling on load and the run timer ran while idle.
2. **Camera was wrong.** back 21.5 / up 9.6 looked down on the trailer: the tractor was hidden
   behind the bale stack, the trailer got cut off, and you could not see into the corner you were
   turning into. No speed response, no roll, no tree clipping (camera ended up inside canopies).
3. **Hay loss was random noise, not driving.** ~5 of 8 bales fell off in 2.5 s of gentle cornering
   at 30 km/h. No warning, no skill, nothing to learn.
4. **Suspension spring was unstable** (`hopV -= (hop*90 - hopV*9)*dt` = negative damping). The
   hop value could explode (measured 3.2e8), which threw the load off for no reason.
5. **Nothing collided.** Trees, fences, cows, barn and silo were drive-through; leaving the road
   cost a little grip and nothing else.
6. **Steering was digital.** Bang-bang input: any press slammed the wheel to full lock, so every
   corner was a lurch and there was no way to "just follow the bend".
7. **No off-road / impact feedback.** No dust, no rumble sound, no shake difference, no warning.
8. **Thin HUD.** One number for bales, distance measured to the yard not the road, no route
   progress, no idea when the load was about to slip.
9. **Anticlimactic ending.** Touching an invisible 10 m circle popped the panel; bales stayed on
   the trailer, nothing was unloaded, no failure state, and the timer was wrong.
10. **Flat cardboard world.** Single-colour box canopies, uniform green plane, flat sky, grey fog
    band, empty verges; the tractor was a featureless red slab from behind.

### What changed
**Controls / feel**
- Analog steering: the wheel winds in while the key is held (6.5/s) and springs back faster on
  release, so a tap nudges and a hold turns hard. Yaw clamp retuned with speed.
- Rewrote the suspension integrator (proper damping, clamped) - stable at any dt.
- Body now pitches under accel/brake and rolls into corners; the trailer leans; wheels spin.
- Space = handbrake, R = instant restart, M = mute. Engine audio follows revs with a load filter,
  plus a rumble bed that comes up off-road.
- Retuned the load physics: static grip 0.78, sliding friction 0.95, so a bale only leaves the
  deck when the sideways force really exceeds grip (v * yaw > ~9 m/s^2). Bumps and crashes jolt
  deterministically (kick follows the steering direction) instead of adding random noise. Front
  headboard bounces, sides and tail let bales slip off. Top-layer bales move first.

**Camera**
- Chase cam 15-18 back / 7-8 up, FOV 58 -> 70 with speed, rolls with lateral g, lifts on hills,
  pulls back when the rig jackknifes, and pushes out of trees. The look point swings into the
  corner while the rig stays centred.
- Start screen gets a slow swinging orbit that keeps the tractor in the left third.

**Game structure**
- Start screen (title, one-line how to play, key legend, START ENGINE / Space), HUD and gauge
  hidden until you start; timer starts on start.
- Delivery sequence: auto-brake at the yard, then the bales fly one by one into the barn loft with
  a chime each, then the score card with animated stars, time and "n lost on the way".
- States: menu / play / deliver / over. Lost bales can be driven back over and hop back on.

**World / feedback**
- Solid colliders with a spatial hash: trees, bushes, fence posts, cows, windmill, barn, silo,
  straw bales. Head-on hits stop you, glancing hits let you scrape along (0.4 s re-hit cooldown so
  you never get stuck grinding on a tree), with shake, thud, load kick and a particle burst.
- Acceleration retuned: lighter coast-down and drag, so the tractor actually reaches ~55 km/h on a
  straight instead of crawling.
- Gradient sky dome with a sun disc and glow, fog matched to the horizon, richer ground colouring,
  210 trees in two shapes, grass tufts and flowers on the verges, milestone posts, roadside straw.
- Particle system (150): exhaust, wheel dust, impact bursts.
- Tractor detail: rear window, tail lights, fuel tank, drawbar and a straw-hat farmer in the cab.

**HUD**
- Hay-load icons that grey out and wiggle when a bale is near the edge, distance along the road,
  route progress bar with a tractor dot, canvas speedometer with a load ring and D/N/B/R gear,
  warning banner (BALES SLIDING / OFF ROAD / WRONG WAY), toasts and a red screen flash on loss.

### Still weak (start the next round here)
- **Bale slide is invisible until it is nearly gone.** The warning glow only appears in the last
  0.45 m. There is no anticipation: no creak sound, no load-tilt preview, no "grip meter".
- **The trailer rear is always cut off** by the bottom of the frame; a 3/4 or slightly higher
  camera would show the whole rig and make the sliding easier to read.
- **Off-road dust is weak** - from a chase camera the vehicle hides the wheels, so the effect only
  reads as faint smudges beside the cab. Needs bigger plumes or a screen-level effect.
- **No failure state.** You can deliver 0 bales and still "finish". A proper fail (or a mid-run
  "load lost" ending) would give the run stakes.
- **The road is the only thing to do.** No time trial, no deliveries along the way, no shortcuts.
- **Bales bunch up in the middle** of the deck after a spill because the separation solver pushes
  them together; they should settle back into rows.
- **World is still one long ribbon.** The fields, pastures and river are scenery you never interact
  with; the bridge has no bump or feel to it.
- Sound is untested by ear (headless) - the engine, thuds and chimes need a human listen.
- Headless Chrome throttles rAF, so real-machine speed/feel is faster than the screenshots suggest;
  re-check the top speed and the 0-40 km/h time on a real browser.
