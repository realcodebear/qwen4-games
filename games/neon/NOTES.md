# Neon Drift - iteration notes

## Round 9 - readability, rhythm, replay hooks

Focus: fun and depth. Everything old still runs; zero console errors.

### The 10 worst problems found (from 12 screenshots)

1. **EMPTY ROAD.** Between events there were 110-125 m of nothing (3 s of
   nothing at 40 m/s), and sector 1 opened with 235 m - five full seconds -
   of completely blank tarmac. Nothing to steer for, nothing to chase.
2. **HAZARDS WERE INVISIBLE AT DISTANCE.** A barrier 60 m out is a 20 px
   pink arch. There was no way to know which lane was closing until it
   filled the screen, so deaths felt arbitrary. (Open since R7.)
3. **THE CAR HAD A FACE.** One full-width white tail bar plus two ROUND
   exhaust sprites at +/-0.27 = two eyes in a mouth. R5's own notes say this
   was "the single worst thing this car has done for four rounds" and it was
   still there, now bigger because the camera moved.
4. **CAMERA STILL VERY WIDE** (open since R7). Car was ~9% of frame height in
   a sea of empty sky; the hero asset was a pebble.
5. **BOOST LOOKED LIKE A BUG.** Speed streaks lived at |x| 8-24 and z -150,
   so at speed they drew long straight wires ACROSS the skyline and through
   the towers. The single biggest juice moment read as a rendering fault.
6. **THE COMBO WAS A 60 px CHIP IN A CORNER.** A x9 chain - the main skill
   expression - produced one small chip and a blip. No escalation anywhere.
7. **NO REPLAY HOOK.** Stars told you how well you did once. Nothing to chase
   on a stage you had already cleared, no per-run goals, no stats.
8. **SILENCE.** No cue when a hazard entered reaction range, none for the
   ramp launch, none for head-on traffic, none for a combo tier, and the
   music kept hammering under the pause card.
9. **NO TOUCH CONTROLS, NO QUALITY GUARD** (open since R7/R8).
10. **SCORE COMPOSITION.** Distance and milestones dominated; a x9 combo felt
    identical to no combo.

### What changed

**Rhythm + density (1).** Pattern gap is now `lerp(94,66,diff)+rand12` (was
`lerp(112,74,diff)+rand14`), and the filler beats were rewritten: pickup every
7th beat, orb ribbon every 4th, **orb weave every 3rd**. Sector 1 now opens at
140 m instead of 235 m. Verified: the autopilot clears sector 1 in ~24 s at
900 m / score ~1360, with orbs and hazards on screen most of the time.

**New pattern: ORB WEAVE (1).** A 9-orb zig-zag ribbon across all five lanes
with no hazard attached - the first thing in the game whose whole job is
"drive this line". Added to every sector mix.

**LANE THREAT STRIP (2).** New HUD element under the goal bar: five lane
cells, read from the world every 50 ms. Amber = threat within 115 m, red
flashing = within 44 m, cyan caret = your lane. This is the single biggest
playability change in the round - you can now plan a lane change two seconds
before the hazard is legible.

**Car de-faced and darkened (3, 4).** Tail bar broken into three segments at
different heights, blades moved outboard and angled, exhausts moved to
+/-0.50 and made WIDE AND FLAT (aspect is now preserved through the pulse
animation - the old code set `scale(s,s,1)` and would have undone it).
Hull to near-black clearcoat (0x0a0722), rim shell pulled in and dimmed.

**Camera committed (4).** `CAM_Z 9.25 -> 7.55`, eye height 2.72 -> 2.34, base
FOV 68 -> 62, look-ahead 52 -> 58 m. Car is roughly 1.8x bigger on screen and
still shows ~90 m of road.

**Speed streaks rebuilt (5).** Tight tube: |x| 5.5-11.5, z -5..-46, length
2.5-6 (boost multiplier 1.1, was 1.7), opacity 0.72 (was 0.95). They now read
as speed beside the car instead of wires over the city.

**Big combo readout (6).** Left-of-centre `xN / CHAIN` plate with a pumping
scale on every tier, a hot state at x5+, and a draining bar. The corner chip
stays for the numeric readout.

**Three challenge badges per stage (7).** `badgeDefs(si)` returns ORB RUN /
CHAIN x4 / CLEAN (or the mode-specific equivalents) with saved bitmasks in
`SAVE.obj`. Shown as pips in the level-select cell and as a tick/untick row on
the result panel with a "NEW" flash and a power chime. 36 badges to chase.
CLEAN now requires an actual clear, not just "did not lose a shield on the way
to dying".

**Audio (8).** New cues: `tier` (combo climbs a triad), `warn` (a tick the
instant a hazard enters 56 m in your lane), `alarm` (two-tone horn for
head-on traffic), `launch` (swept chord + noise whoosh on the ramp). Pause now
ducks the music to 0.12.

**Touch + quality guard (9).** Swipe left/right to lane, swipe up or tap to
jump, second finger to boost. An fps accumulator drops pixel ratio then bloom
if the frame rate sits under 45.

### Verified
Zero console errors on: menu, launch, weave/gate/pod spawns, boost, threat
strip states, sector 1 full autopilot clear to the win panel, sector 7 and 10
losses, result panel with badges, pause.

### Still weak - start here next round

* **The car still does not read as "sleek".** It is dark and faceless now, but
  the silhouette is a rounded loaf with a bright cyan rim shell around it. It
  needs a real wedge: sharp nose, visible shoulder, a canopy that reads as
  glass. That is still the biggest single visual win available.
* **The road is still a flat slab** and is NOT palette-driven - only sky/fog/
  grid/bloom are. Twelve sectors, one tarmac. The near field is the least
  differentiated part of the game.
* **The threat strip tells you WHERE, not WHAT.** Adding a per-lane glyph
  (gate / pod / drone / void / ramp) would close the loop completely.
* **No screen-space warning for a head-on car or a drone lock** yet - the
  strip covers it indirectly but a fast-closing threat deserves an edge arrow.
* **The launch ramp is still barely seen in real play.** It renders and the
  launch code fires, but no clean in-run launch has been screenshotted; the
  test autopilot dies long before Skybridge's ramps. Play-test it manually.
* **The test autopilot is weak** (dies at 110-260 m in sectors 7/10 on phase
  walls and drones). It is the only way to walk a level, so improving it makes
  every future round easier to verify.
* **Menu still hides the hero car** behind the panel bottom edge.
* **Score composition** still leans on distance + milestones; orbs need to be
  worth more at high combo.
* **Difficulty curve between sectors 6-8 is a blur** - all three are "the same
  nine threats, faster".
