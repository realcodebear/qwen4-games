# Hay Run - round notes

## Earlier rounds (summary)
**R1-R3** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery + stars, engine audio, particles, milestone posts; ACES + bloom + grade,
PMREM env, sky shader, patchwork ground, textured road, `groundH()`, wind-swayed grass, round
bales, detailed tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R4-R7** campaign: contracts (quota + clock + load), score/combo, stars + best in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge; camera re-framed twice.
**R8-R9** 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a real air
state, 12-card menu; checkpoint gates with a perfect line + streak multiplier, camera dissolve
under canopies, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower; game feel (handbrake became a real drift, steering
retuned, verge assist, road widened, skid marks, drift FX, gate HUD pill); art pass.
**R13** windfall bales, bulls, farm barriers, 4 more contracts (16 / 48 stars), 8 gates, fixed a
real `hide is not defined` crash, intro tips turned into a queue.
**R15-R17** geometric gate fade, camera re-framed, BACK ON THE LANE chevron, WINCH, real pause,
water shader fixed, 2048 px macro map, ground palette rebuilt, right edge became one instrument
column, messages to the left gutter, timber gate arch, 3-2-1-GO countdown.
**R18-R19** HAY RUSH mode, flooded fords, 18 contracts / 54 stars; side jobs, seeded learnable
layouts, track records, `spot()` relaxed, `TIME_CURVE`.
**R20-R21** camera boom, dial hub plate, night foliage tinting, fail card names its cause,
side-job panel beats; launch-on-W during the countdown, steering rack 20/26 rad/s, real trailer
collision, floats carry a dark plate, canopy cull widened.
**R22** art direction: sun is the key light again, contract 1 late afternoon, green desaturation,
the lane became dirt, bales made into drums, toast uppercased.
**R23** BLACK ICE surface hazard + LEVEL CROSSING with a freight train (4 new contracts, 22 / 66
stars); placement hardened; fractional score removed.

## Round 24 - focus: fun and depth

### The 10 worst problems I saw (menu, first seconds, autopilot play, delivery, night contract)
1. **The load still read as four fat tubes.** `baleGeo` had its cylinder axis along Z, i.e.
   fore-and-aft on the trailer, so the chase camera looked straight down the barrel of every bale.
   Three rounds of notes had asked for this and nobody had checked the geometry.
2. **The carried bales were dark olive, not gold.** They sit inside a box of shadow-casting stakes
   under a low sun; with `flatShading` Lambert and `receiveShadow` on, the hero object of the game
   rendered as a crate of moss on contract 1 (and every low-sun contract).
3. **The checkpoint pylons were the ugliest thing on screen.** Two 24 cm untextured yellow boxes
   with a cube on top - the one thing the player is asked to hit exactly looked like cardboard.
4. **Off the lane was still free** (R23 #6, third round running). Verge assist + a chevron were the
   only cost; you could plough a field for 30 s and lose nothing.
5. **Contract 1's sun was so low the trailer was in shadow for the whole run** - the first four
   minutes of the game were spent looking at a dark rectangle.
6. **The stars arrived as one silent chord** and a 2-star run was never told what the third star
   needed. No "one more try" hook on the card.
7. **The gate curtain had to fade out up close** - an additive plane at full opacity read as a
   solid pale plank hanging over the lane when you arrived at the arch.
8. **The halo rings were billboarded in local space**, so with the gate's yaw on the parent they
   lay flat on the dirt instead of facing the camera.
9. **Side jobs are still flat** (untouched from R23): flat +400, no both-jobs bonus, and
   "STAY ON THE LANE" ticks OK at t=0 which makes the panel look broken.
10. **Hay Rush still has no tiers, no frost and no crossings**, and the route is still the same
    866 m lane for all 22 contracts (R23 #1 and #7, untouched - I ran out of round).

### What changed (this round)
- **THE LOAD IS HAY AGAIN.** `baleGeo` is now a 16-sided drum with its axis across the trailer
  (`rotateZ`), BALE is 1.5 long x 1.4 diameter, the twine wraps are rings in the YZ plane at
  x = +-0.45, and every bale carries a pressed straw seam along the top. The prize bale's wraps
  follow. The load now reads as a stacked wall of bales instead of four pipes.
- **A new `MAT.hayLoad`** for the CARRIED bales only: smooth shaded (so the drum reads round, not
  faceted) with a warm emissive so it can never fall into the shadows of the stake sides, and
  `receiveShadow = false` on them. Contract 1's sun was raised from el 0.27 / az -1.95 to
  el 0.52 / az -1.35 so the load is raked from the side.
- **THE CHECKPOINT TARGET IS A GLOWING GATEWAY.** The two flat pylons are now gold bales turning
  on short timber posts, each with an additive halo, and an additive **light curtain**
  (`gateCurtainTex()` - vertical light bars over a warm haze, faded at both ends) strung between
  them. The curtain breathes, spins with the bales, and fades out within 16 m of the camera so it
  never blocks the view on arrival.
- **OFF THE LANE NOW COSTS THE CLOCK.** After a 1.6 s grace, every second off the lane takes a
  second off the clock, kills the clean combo, throws dirt, ticks a `-1s` float, thuds and shakes
  the camera. A breathing red-brown **vignette** (`#offvig`) covers the screen while you are out
  there, and drops away the moment the wheels are back on the dirt.
- **The result card celebrates and then tells you how to beat it.** Stars pop in one at a time with
  their own rising chime, and a run that missed three stars gets a `NEXT STAR: ...` clause naming
  the first two conditions it failed (full load / lose no bales / take 75% of the gates / arrive
  with time to spare).

### Verified
Menu, contract 1 from the green light through three checkpoints, contract 21 *Ice and Iron* at
night on the in-page autopilot (load, gate curtains, ice, windfalls all correct), the delivery
card, and the default (no `#all`) first-load path. **Zero console errors on every run.**

### Still weak (start the next round here)
- **One route.** 22 contracts and the rush all drive the same 866 m lane. This is still the single
  biggest gap in the game and it is now the top priority: either several waypoint sets with the
  world rebuilt per contract, or a second, genuinely different mode.
- **Hay Rush has no tiers**, never uses frost or crossings, and has no local top-score board.
- **Side jobs are untuned** (problem 9 above): flat pay, no both-jobs bonus, and a keep-job that
  starts satisfied.
- **The ice sheet is still too subtle at speed** and there is no warning before you are on it
  (carried from R23).
- **The train has no shadow** and its headlight beam stays on in daylight (carried from R23).
- **The crossing boom still leaves a 0.8 m gap** and the posts have no colliders (carried).
- **The gate halos lie flat** (problem 8) - billboard them in world space.
- **There is a stray flat brown quad on the lane** around the 45% mark on contract 1 (a gate patch
  decal that is not being hidden once passed).
- **Sound has never been heard by a human.**
