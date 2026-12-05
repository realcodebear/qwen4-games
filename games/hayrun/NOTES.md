# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** campaign: 8 contracts (quota + clock + load), score/combo, stars + best score in
localStorage, level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving
combo, hit-stop, floating score, rain/fog/night looks, river valley + bridge, landmarks.
**R5** fixed the runaway score / invisible stars bug, rebuilt the night contract and the river,
pulled the camera back, re-textured bales/road/grass, wooden toast pill, menu fixes.

## Round 6 - focus: bugs, controls, camera and game feel

### The 10 worst problems (from playing every screen with shot.mjs)
1. **The hay bales read as cut timber logs.** Olive-brown straw, dark bark-toned caps with hard
   concentric rings. In every gameplay frame the "cargo" looked like lumber - the single most
   confusing thing in the game.
2. **The camera hid the road.** 21 m back / 9 m up but aiming at the middle of the rig, so the hay
   stack filled the bottom half and you could never read the next bend.
3. **Grass tufts were bright unlit green scribbles** littered over a flat green ground - they read
   as debris, not meadow (they were *brighter* than the lit ground).
4. **The score box sat at 0 for the first 20+ seconds.** Nothing scored until a 6 s clean streak or
   a delivery, so the first - and most important - stretch felt dead.
5. **The HUD contradicted itself**: a big "6/6" right above "NEED 5" at the start of every run.
6. **No arrival shot.** Driving into the barn kept the chase camera, so the delivery (the reward
   moment) happened half off-screen with the barn wall in the way.
7. **The fail card showed "Time 0:00 of 1:55"** - `elapsed` was only set on delivery, so a failed
   run always reported zero time and the label read like a bug.
8. **Contract 1 was too tight** (115 s for an 866 m run) - a new player failed it repeatedly, which
   is the opposite of "one more try".
9. **The start screen cropped the rig**: the tractor's nose sat under the menu panel.
10. **Nothing reacted to the load.** Sliding bales only moved a HUD bar; no straw, no sound, no
    visible consequence until a bale actually left the trailer. The first second of a run was a hard
    cut with no camera move.

### What changed
- **Bales are golden now**: `haySideTex` / `hayCapTex` rebuilt around a #e8c25c / #f0cd66 straw with
  pale fibres and pale twine. They read as hay rolls at every distance, in daylight and at night.
- **Camera re-framed**: 24 m back / 9.3 m up, aim point 17 m down the road, rig-centring weight cut
  from 0.34 to 0.12 (rising to 0.46 only when the trailer swings). The road, the bends and the
  hazards are readable while the whole rig stays in frame.
- **Grass** re-tinted to a sunlit meadow green (0xb0cb78 material, warm instance tints) and made
  slightly larger, so tufts blend into the ground instead of scribbling on it.
- **Distance score**: +5 per 20 m driven, so the score ticks from the first metre.
- **HUD**: the quota box now says the number's meaning - "6 ON BOARD - NEED 5" while driving,
  "6 / 6 DELIVERED - NEED 5" at the barn.
- **New delivery camera**: a slow crane on the side the rig came in from (37 m out, 16 m up, drifting
  in) that keeps the barn, the trailer and the flying bales in one frame; straw bursts at the loft
  as each bale lands. The old angle put the barn wall across the frame.
- **Fail card** now records `elapsed` and reads "Time used 0:23 (limit 2:15)".
- **Clocks loosened ~18%** (135/128/128/126/126/122/118/115) so contract 1 is winnable while the
  later contracts stay hard.
- **Start swoop**: every run opens with the camera craning down from 46 m / 30 m up into the chase
  rig, plus a "GO!" pop and a dirt burst - the first second is now an event.
- **Load feedback**: straw wisps scrape off a bale while it grinds across the deck (pooled particles,
  throttled), on-road dust raised so the tractor kicks dirt at speed.
- **Floating text** raised (6.4 m / 5.6 m) so "+200 CLEAN" and "CRASH" no longer sit on the cab.

### Still weak (start the next round here)
- **One route for all 8 contracts.** Only weather and the hazard list change. Two or three real road
  shapes would still be the biggest jump in depth.
- **Steering is still the only skill** - no gears, no reason to lift off except the load.
- **Perf is unverified outside headless** (10k grass instances + composer + speed shader).
- **The rain still reads as fat white snow blobs** in the night contract; it needs thinner, faster,
  more vertical streaks and a wet-road sheen.
- **Mud still has no "you are in it" moment** beyond spray and a jolt (no ruts, no drag, no sound
  change), and a flat mud decal on a slope can still show a hard edge.
- **Sound has never been heard** (headless); the engine note is still one saw + sub.
- **Balance is still untested by a human** - the autopilot finishes contract 1 comfortably, but a
  real player's first three attempts have never been observed.
- Hazards have no visibility aid at night or in fog beyond the headlight pool.
