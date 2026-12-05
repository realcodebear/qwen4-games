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
**R22** art direction: sun is the key light again (shadow.intensity .80, hemi/fill/bounce down,
`SUN_OFF` recomputed per contract), contract 1 moved to late afternoon, targeted green
desaturation in the grade, palette one value darker, the lane became dirt, trunks culled with
the canopy, turf grain softened, bales made into drums, toast uppercased.

## Round 23 - focus: NEW CONTENT

### The 10 worst problems I saw (start screen, first seconds, every control, mid-game)
1. **One route.** 18 contracts and the rush all used the same 866 m lane with the same
   furniture. The single biggest gap in the game.
2. **Every hazard is a wall.** Mud drags, logs/cows/bulls/barriers stop you, fords slow you.
   Nothing in the game takes something AWAY from the player, and nothing has to be *timed*.
3. **Nothing on the lane can't be steered round.** There is no obstacle you have to read and
   wait for; the worst case is always "swerve".
4. **The ice/winter half of the campaign did not exist** - no frost, no low-grip surface, so
   the grip model (wetness, mud, ford) had only three values to work with.
5. **The load reads as four fat tubes** on the trailer, not as stacked bales (carried over).
6. **Off-lane is a free pass**: you can plough the fields for 30 s and only lose speed.
7. **The score is a float** the moment anything adds a fractional amount (the HUD prints
   `2255.26740`).
8. **Two new-hazard bugs of my own, found by shooting**: the ice sheet was never re-shown after
   `hide()` (the mechanic fired with nothing on screen), and ice/crossings could be placed on
   the bridge, where the deck is drawn over them.
9. **A crossing needs a valley**: two of them could be placed 21 m apart and read as one seam.
10. **The railway had to sit on the ground**, not on the road surface - 84 m of ballast laid flat
    at the crossing's height floats at one end and buries at the other.

### What changed (this round)
- **BLACK ICE** (new surface hazard, `HAZ.frost`, 5 pools). A cracked frost sheet laid ACROSS the
  lane (`iceTex()` - radial blob, hairline cracks, frost bloom). While you are on it: engine
  grip x0.4, the yaw clamp opens x1.4 (it keeps turning after you stop asking), bale friction
  MU_S/MU_K halved so the stack slides, ice-chip spray off both front wheels, a glassy crack
  blip, a small shake and load jolts. A **BLACK ICE** banner in the warn gutter, and coming off
  it clean pays **ICE LINE +n** (scales with how long you held it and the combo).
- **LEVEL CROSSING** (new timed obstacle, `HAZ.cross`, 3 built / up to 2 placed). Ballast bed,
  instanced sleepers, two rails, two lamp posts with the St Andrew's cross-buck, flashing red
  lamps and a bell, and two striped booms that come down across the lane. A **freight train** -
  steam loco with a cab, chimney, buffer beam, headlight and an additive beam cone, plus three
  loaded wagons - sweeps through every 5.5-9.5 s in a random direction, with chimney smoke and a
  proximity rumble + shake. Three outcomes: cross while the lamps are still up = **BEAT THE
  TRAIN +180 x combo**; be stopped by a lowered boom = bounced back, load jolted, combo lost;
  be on the tracks when it arrives = **HIT BY THE TRAIN**, a hay explosion, a bale torn off the
  stack, -300 and a 1.4 shake. Sounds: `trainHorn()` (three detuned saws) and `crossBell()`.
- **Four new contracts (22 total, 66 stars)**: 19 *Frost on the Lane* (5 ice sheets, clear cold
  dawn), 20 *The Level Crossing* (2 crossings, hazy morning, traffic), 21 *Ice and Iron* (night,
  4 ice + 2 crossings + fords), 22 *The Frozen Festival* (finale: 9 gates, ice, 2 crossings,
  storm, quota 8). `TIME_CURVE` extended to 22; the menu grid, stars and unlock chain follow
  automatically. The how-to-play line now teaches both new ideas.
- **Placement hardened**: ice and crossings are now placed BEFORE the crowded furniture (the
  finale was getting 1 ice sheet and 1 crossing out of 4/2, it now gets all of them), they keep
  46 samples clear of the river bridge, crossings
  reserve ~100 m of lane so two never sit near each other, and the track deck is laid to the
  ground height 36 m either side of the lane instead of the road surface.
- Fractional score accumulation removed.

### Verified
Menu with 22 contracts; contract 19 end-to-end on the in-page autopilot (5 ice sheets, ICE LINE
awards at 40% and 78%); contract 20 on autopilot (2 crossings, booms down, the train passing in
the distance, BEAT THE TRAIN); the finale (22) verified to place 4 ice sheets + 2 crossings.
**Zero console errors on every run**, including the default (no `#all`) first-load path.

### Still weak (start the next round here)
- **The ice sheet is too subtle at speed** - it reads as a pale puddle rather than frost, and
  there is no warning *before* you are on it (a frost-fog decal or ice markers on the verge would
  sell it). The train is the opposite: it is unmissable.
- **The crossing boom is the only thing that stops you**, but the arms leave a 0.8 m gap in the
  middle and the posts have no colliders, so you can still clip a post.
- **The train has no shadow** and its beam cone stays on in daylight; the wagons are hay boxes
  with no detail.
- **The load still reads as tubes** (R22 problem 5, untouched).
- **Off-lane is still a free pass** (problem 6): no timer, no cost, and the "BACK ON THE LANE"
  chevron is the only feedback.
- **One route.** Still 866 m for all 22 contracts and the rush. The ice and the crossing make the
  lane more interesting, not different.
- **Hay Rush has no tiers** and never uses frost or crossings.
- **Side jobs are untuned** (flat +400, no both-jobs bonus, none of them mention ice or trains).
- **Sound has never been heard by a human**; the train horn and bell are untested by ear.
