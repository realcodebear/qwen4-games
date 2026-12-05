# golf — NOTES

## Iteration 15 (R11 — CAMERA + WORLD BRIGHTNESS REWRITE)

Focus this round: bugs, controls, camera, game feel. The first ten seconds must feel good.

### The 10 worst problems when I started this round
1. **The camera fitted the BALL and the PIN, so it dollied out to 10-12 m on every hole.**
   The ball was a 22 px speck, the course filled under half the frame, and the game read as a
   diorama you were watching instead of a course you were playing. Worst on holes 2/8/12 where
   the pin is 12-13 m out — those were the shots you had to line up and you could not see them.
2. **Two thirds of every frame was near-black indigo regolith.** Fog was `0x171433` at 30-152 m
   over a dark violet albedo: the "cratered grey moon surface" of the brief rendered as night.
3. **The crater texture tiled.** Repeat 9x9 (and a 38x38 normal map) put the same ring of craters
   in a visible grid across the whole plain.
4. **No cue for where the pin is** once the camera stopped fitting it — only a "TO THE PIN 8.8 M"
   text chip in the corner.
5. **The dotted aim line rendered as hollow rings.** The bead sprite's solid core was 30% of the
   sprite, so at any real size you saw a white outline with a dark middle: bubbles, not a line.
6. **The establishing pull lasted 2.4 s** — a quarter of the first ten seconds was a camera move.
7. **The aim look-ahead was a fraction of the ball-to-pin vector**, so orbiting with Q/E threw the
   ball off the top of the frame and the player lost it.
8. **The travel camera pulled back to 12.4 m**, so the shot you had just hit immediately became
   small again — the exact opposite of "the ball is the story".
9. **The horizon was a hard cliff**: bright regolith stopping dead against black sky with no haze.
10. **Hole 1 is still trivial** — one test putt swept 2 of 3 shards and left 3.6 m to the pin.

### What changed
- **CAMERA REWRITTEN AROUND THE BALL.** `framingDist()` no longer fits the pin. It is
  `5.4 + min(2.4, max(0, pinDist-3.5)*0.20)`, hard-clamped to **5.2-8.0 m** (aim) and 9.0 m
  (travel, was 12.4). The ball is 0.44 m across: **58 px at 5.4 m and 40 px at the longest hole**,
  up from 22 px. A short putt (<7.5 m) still takes the analytic ball+pin fit when it is only
  marginally wider, so close-range holes frame both ends exactly as before.
- **THE AIM VIEW LOOKS UP THE LANE.** The focus is now `ball + lookDir * min(2.3, (pinDist-1.5)*0.26)`
  with the ball held in the lower third, so the fairway ahead — the thing you aim down — fills the
  frame instead of empty regolith behind the tee.
- **NEW PIN MARKER.** A gold chevron + distance pill rides an inset border of the screen pointing at
  the cup whenever the pin is off frame (hidden when it is on screen, under 5.4 m, in a menu, or
  during the sink). Cached `offsetWidth` so it never forces a reflow.
- **WORLD LIT LIKE DAYLIGHT.** Fog `0x171433 @30-152` -> `0x2c2852 @48-250`; regolith base
  `#6a6779` -> `#8e8b9d`, material `0xa8a4bb` -> `0xd6d2e8`, env 0.42 -> 0.62. The plain is now a
  lit grey-lilac lunar landscape and the pastel course is unambiguously the bright object.
- **TILING BROKEN UP.** Crater map repeat 9 -> 5, normal map 38 -> 20, normalScale 1.15 -> 0.8,
  maria opacity 0.9 -> 0.55. No visible grid, craters read at scale.
- **AIM BEADS ARE SOLID.** Core now 50% of the sprite with a hairline dark contour: a dotted
  ribbon on turf, on hull, and on regolith.
- **FASTER OPENING.** Establishing pull 2.4 s quadratic -> 1.7 s cubic: you see the hole, then you
  are playing it inside two seconds.
- **ORBIT-SAFE LOOK-AHEAD.** If the pin falls behind the camera the look direction falls back to the
  camera's own forward vector, so the ball never leaves the frame when you spin with Q/E.

### Verified
Zero console errors on the menu, `#all`, `?rush`, `#hole1..12`, `?aim`, `?sink`, `#win`,
`#levels`, and a real tee-off + drag + putt on holes 1, 2, 8 and 12. Pin marker appears at the
screen edge when the pin is off frame and disappears when it is on screen. 60 fps.

### Still weak (honest — the next round starts here)
1. **The travel camera is now VERY close** (5.5-8 m) and on hole 1 the 2 m shard crystals and the
   pickup ring FX completely swallow the ball mid-roll. The pickup FX should shrink with the new
   camera, and the shard crystals should probably be ~30% shorter.
2. **Hole 1 is still far too easy** — a single 43% putt takes 1-2 shards and stops 3.6 m out.
   Pars for holes 6-12 are still unvalidated guesses; no "can this hole be made in par" trace has
   ever been run.
3. **The horizon is still a hard line** (bright regolith -> black sky). It is physically right for
   the moon but it needs a soft haze band or a rim of distant peaks to stop reading as a cut-out.
4. **Hole 12's rift is now nearly invisible** — the brighter plain and the closer camera turned it
   into a small dark smudge in the middle distance. It needs to be a real gap again.
5. **The onboarding "DRAG BACK & RELEASE" pill lands on the green** now that the ball is nearer the
   camera; it should sit in the void below the platform or fade sooner.
6. **The top-left HUD card is still large** (262 px wide, 6 rows) and the bottom control strip is a
   heavy dark bar. Neither overlaps the action any more, but together they eat ~20% of the frame.
7. **No ground decals / shock rings** on wall hits; the impact is sparks + dust + shake only.
8. **Sound does not react to the score** (no rising pitch on a shard sweep, no sting on a record).
9. **Every hole is a single-level corridor** apart from holes 2 and 8; no multi-island hole.
10. **The camera can still be orbited to a view where the course is a sliver** at the top of the
    frame — Q/E are unrestricted, and there is no "snap back to the lane" prompt.

## History (earlier rounds, summarised)

### Iteration 14 (R10) — full playthrough polish
Ghost dot rebuilt as a comet, regolith first brightening, Earth always lit, aim line contrast,
end-card loop closed, scorecard par fixed, rift legibility, level select fits, camera cap 9.9 m.

### Iteration 13 (R09) — camera, hazard legibility, rush depth
Authored pitch honoured, lane angle x1.55, Earth anchored in screen space, the rift became real
geometry, vents became ground wind, rush clock economy + ranks + a top-5 board.

### Iteration 12 (R08) — new content
SHARD RUSH mode; JET VENT, ROGUE POD drifter and RIFT obstacles; holes 10-12 (par 43); moving-solid
collision; two-digit `#holeN`.

### Iteration 11 (R07) — art direction
Grade pass (chromatic aberration, S-curve, grain, vignette); shards as faceted crystals; arc-length
aim beads; light masts; regolith crater relief; mow bands.

### Iteration 10 (R06) — controls and the first ten seconds
Honest REACHES readout, camera distance/pitch ceilings, contrasty aim beads, ball Fresnel rim.

### Iteration 9 (R05) — full playthrough polish
Compact HUD, bloom retune, regolith fog, camera floor, ball contact disc, shards became a -1
stroke mulligan, gear perks, round totals, adaptive quality.

### Iteration 8 (R04) — collectible goal + unlockable gear
Moon shards placed by platform search, pickup FX and persistence, sweep celebration, six ball
skins, basalt horizon rocks, sink beam.

### Iterations 7 and earlier (R01-R03) — first build
Frost, bounce pad, gravity well, sweeper, wormholes; nine holes; level select with stars/locks;
moon theme, windmill/loop/mover, audio and particles; lighting rig + bloom, analytic camera fit,
real shot preview; hit-stop / fov punch / squash; IBL, pastel turf, recessed cup, confetti.
