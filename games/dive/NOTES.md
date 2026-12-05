# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x), BURN the jet pack for 2x points, grab gold coins to refill
the jet, ride updrafts, dodge crows / storms / wind corridors / whirlwinds, pop the chute, read the
touchdown reticle and stick the bullseye on the beacon pad. 10 drops + endless SKY RUN, 1-3 stars +
S/A/B/C rank, 4 unlockable suits, endless top-3 leaderboard, `#all` unlocks all.

## Round 5 — the 10 worst things I saw (start screen / first drop / mid-fall / chute / win / lose)

1. **The 2★ / 3★ marks on the gate bar were invisible.** `#rbar{overflow:hidden}` clipped the
   `<u>` labels that sit above the bar, so the whole progression was a mystery bar.
2. **A crow that drifted between the camera and the player became a 300 px black monster** (seen on
   Vortex Alley). Storms did the same. The frame turned into a horror movie for a second.
3. **The speed streaks were still rain.** Long white dashes over green fields. Third round in a
   row "fixing" this and making it worse every time.
4. **The chute canopy blotted out the top third of the finale** and threw a dark stain-shaped
   shadow onto the grass, so the most important 8 seconds of the run were half-blind.
5. **The touchdown reticle was a 3 m donut on busy ground** — invisible unless you were already on
   the pad, and nothing told you the pad was the target.
6. **The gate line was unreadable**: a chain of identical orange hoops plus a 1 px GL line. There
   was no way to see which gate was next, let alone the one after.
7. **No warning before a miss** — the combo just died and a "COMBO LOST" float appeared after.
8. **The win/lose cinematic was a top-down map of grass.** The crash tumble accelerated at 2.2*y
   (650 m/s from 300 m), stranding the orbit camera far above; the win card sat on top of the pad.
9. **Levels 7-10 were unclearable** (7/28 on Vortex Alley for the autopilot) — the same complaint
   every round since round 3.
10. **The HUD stayed fully lit through the whole end cinematic**, and the SKY RUN "TIME LEFT" chip
    sat underneath the CRASHED banner.

## What I changed

- **Parallax landmarks (the big one for "does it feel like height")**: 22 hot-air balloons hung
  beside the ACTUAL gate line at every altitude (lathe envelope, striped canvas texture, per-instance
  colour, slow bob + yaw) and 11 wind turbines on the ground with spinning rotors and red bands.
  Both are rebuilt per level. This is the first thing in five rounds that makes 400 m read as height
  instead of a map.
- **Gate depth**: the gate you are on is hot, the next two are warm, everything further down the
  column cools (halo, emissive, membrane). The next gate carries a clean bullseye — painted ring +
  centre dot + four rim chevrons that pulse inward (nothing in the middle of a gate, you fly
  through it).
- **The line is now a chain of 30 soft dots** sampled along the polyline through the next nine
  gates, gold near you fading to cyan, pulsing. The 1 px line is kept but it was never the answer.
- **"LINE UP — YOU'LL MISS THE GATE"**: the crossing point is projected (p + v*t) 1.25 s ahead; if
  it is outside the rim the gate's rim strobes orange, a HUD chip appears and a soft tick plays.
- **Crow / storm lens guard**: anything within 30 m (crows) / 34 m (storms) of the CAMERA is hidden.
  Hazard hit radii trimmed 3.1→2.6 equivalent (storm 7→6).
- **Chute finale**: canopy 3.3 m → 2.35 m, no castShadow, camera pulled back 22→30 and up 14→20
  with a deeper look-down, so the pad and the reticle are both in frame the whole time.
- **Touchdown reticle** rebuilt: 4.6 m ring + four spokes + filled centre, it spins (faster when
  you are on the bullseye), a dashed leader line runs from the chute to the predicted touchdown,
  and the PAD answers back — deck ring goes gold and the bullseye marker goes green when your line
  is good.
- **Streaks are burn-only, 1.5-3.4 m long and 45% opacity, warm orange** (additive white over a
  blue sky is indistinguishable from rain). Speed now sells through the jet flame, the trail, the
  FOV kick and the vignette.
- **End cinematic**: camera climbs (h 27→34, r 58→72), the tumble speed is capped at 70 m/s, the
  camera lerps 2x faster, and the subject is slid to the right of frame while the result card moves
  to the LEFT (`#end{align-items:flex-start}`) — you now see the landing behind the panel.
  Gates stranded more than 55 m above the body are hidden so they stop reading as sky artifacts.
- **HUD hygiene**: a `.cine` class fades every gameplay chip (including the clock and the warn
  chip) during the cinematic; the 2★/3★ bar labels are visible again; the pad's clearing is a
  feathered canvas disc with mow rings instead of a hard pale circle.
- **Difficulty**: df floor .34→.46 with a gentler slope, assist floor .45→.58 (.66 endless).
  Autopilot on Vortex Alley went 7/28 → 10/28; First Fall is still 16/16.
- **SKY RUN thinned** (6→3 crows, 5→3 storms, 4→3 vortices, 4→3 gusts, radius 6.2→6.9) and
  END_TARGET 9000→7000, which was a guess that made 3 stars unreachable.
- **Coins are strung along the leg you are about to fly** (lateral scatter 16 m → 7 m) so the jet
  economy actually happens; the endless countdown ticks are wired (last 10 s, higher pitch ≤3).

## Still weak (start the next round here)

- **The ground is still a flat green sheet from 300-400 m.** Balloons and turbines help, but the
  fields themselves have no value structure at altitude — the ground texture needs bigger, darker
  patches and stronger hedgerow contrast, or the fog needs to bite harder.
- **The balloons are still muddy** — gold ones read olive because mid-distance fog washes them and
  ACES desaturates. Seen from directly above they still read a bit like eggs, so they are now small
  (2.9-5.0), hung 78-168 m off the line and never below 260 m. Barns had to be shrunk and pushed to
  280 m+ for the same reason (a red roof prism under the fall line read as a giant blob of fruit).
- **The player is small and easy to lose** in the frame (PSC 1.72, ~40 px at 300 m). A rim glow or
  a slightly bigger kid would fix it; I ran out of time.
- **Levels 7-10 are still hard** and I could not prove a human does better than the autopilot. The
  knob I turned is the assist; there is still no "practice this drop" or per-level attempt counter.
- **No music bed at all**, and no tension audio outside the endless countdown.
- **Touch steering is still untested**; `window.__dbg()` is still in the file — keep it.
- **The whirlwind mesh is still the weakest hazard** (cone + 10 orbiting cubes); the notes have said
  this for two rounds.
- **The path dots are faint over bright clouds** and the guide beam through the next gate is a big
  soft cyan shaft that some people will read as a bug.
- **No frame-time instrumentation**: I never proved 60 fps with 22 balloons + 11 turbines + bloom
  + 800 particles on a weak GPU.

Old rounds, still true: shockwaves are camera-facing rings; stars are ring-% only on normal drops;
gusts only bite inside their visible tube (good); fog scales with altitude; the camera rig is a
~33 deg look-down chase rig — do not steepen it, that was round 3's big fix; the menu backdrop is a
low orbit looking up the column (round 4's fix) and must not go back to looking down.
