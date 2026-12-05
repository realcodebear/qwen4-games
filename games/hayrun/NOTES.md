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
**R5-R7** score/star bug fixed, camera pulled back and re-framed twice, art direction pass.
**R8-R9** content: 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a
real air state, 12-card menu; checkpoint gates with a perfect line + streak multiplier,
low-poly canopies with camera dissolve, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower, game feel (handbrake became a real drift, steering
retuned, verge assist, road widened, skid marks, drift FX, gate HUD pill), art pass.
**R13** windfall bales, bulls, farm barriers, 4 new contracts (16 / 48 stars), 8 gates, fixed a
real `hide is not defined` crash, intro tips turned into a queue.
**R15** geometric gate fade, camera re-framed (boom 26.5 m), BACK ON THE LANE chevron, WINCH,
real pause, water shader fixed, sky haze/cirrus, ranks earned on the lane, tips re-stacked.

## Round 16 - focus: bugs, controls, camera, game feel

### The 10 worst problems, found by playing 20+ screenshots
1. **The camera was a strategy map.** A 26.5 m boom at 54-70 deg fov made the tractor a toy and the
   load unreadable, and it got *farther* the faster you went - exactly backwards for urgency.
2. **The checkpoint arch dissolved into a semi-transparent plank stretched across the bottom half
   of the screen** every single time you crossed a gate (R15 faded by distance-to-lens, so the
   worst part of the pass was the most opaque part).
3. **OFF ROAD fired while the rig was still on the dirt.** The test used 7.7 m from the centreline
   but the verge strip is drawn to 7.1 m and the trailer is 4.8 m wide, so a rig sitting neatly on
   the shoulder got a red banner and a combo break.
4. **Four HUD banners stacked dead centre over the road ahead** (OFF ROAD + BACK ON THE LANE +
   "perfect line!" + "checkpoint +2.5s"), i.e. exactly where you have to look.
5. **The first ten seconds were dead.** No countdown, the clock already running, a wall of toast
   over the first gate, and 0.9 s of throttle to reach 23 km/h with no launch feedback at all.
6. **There was no cue for where the lane ended.** Dirt road, dirt verge, no edge - players kept
   leaving the road and being told they had.
7. **Milestone posts rendered as floating squares.** The 1.24 m shaft sat exactly on `groundH()`,
   so on any local dip the terrain swallowed it and all you saw was a red square and a cream
   square hovering over the grass next to the camera.
8. **The fail card was the pale cream win card with a pink tint** and a nine-row stat dump.
9. **The debug warp cameras** (`w2`/`warp`/`near`) still used the old 26.5 m framing, so every
   scripted check of a level looked different from a real run.
10. **Nothing on screen told you the run had started.** No GO, no straw, no shake - the transition
    from menu to play was a cut plus a toast.

### What changed
- **Camera re-framed for the third time, and this time verified at rest / 20 / 47 km/h**: boom
  26.5 -> 21 m, eye 8.6 -> 7.2 m, aim point 34 m out and 0.9 m *below* axle height (was 1.2 m
  above). The lower, closer aim pitches the camera down over the near lane: the whole rig including
  the trailer rear is inside the frame with margin at every speed, and the lane owns the middle of
  the screen instead of the sky. FOV 54+16v -> 56+9v so the rig stops shrinking with speed.
- **3-2-1-GO** on every start (2.4 s, `cdT`): rig held still, clock held, a blip per tick, and on
  GO a straw burst, a 16-puff dust kick and 0.3 of camera shake. `canDrive` and the clock are both
  gated on `cdT <= 0`, so nothing ticks behind the countdown.
- **The arch dissolves as a whole and early.** Plank, bunting (now a per-gate material) and light
  bar all fade together, starting the moment the gate is level with the rig and fully gone 6 m
  later; the posts and lamps stay, so it still reads as something you drove through. The group is
  no longer hidden by `g.visible`, only the three faded parts.
- **OFF ROAD threshold** 7.7 -> 8.5 m from the centreline (the `back` chevron distance matches).
- **HUD decluttered**: the warn banner moved to bottom:100 and the toast to bottom:56, above the
  key chips. The centre of the screen is now only ever the progress bar and the countdown.
- **Lane readability**: two pale compacted-gravel edges (plus light chips) painted into `dirtTex`
  at u = 0.03 / 0.97, so the driveable surface finally has a boundary.
- **Milestone posts** are 2.0 m and sunk 0.5 m into the ground, with a bigger red cap and cream
  band. No more floating squares.
- **Fail card is a loss**: scorched-wood gradient, red stencil title, dimmed stars and bale icons,
  a red pulsing primary Retry, and the hook line is now "BEST HERE: n - PRESS R - YOU GOT x% OF
  THE RUN".
- Debug warp cameras updated to the new framing so scripted checks match real play.

### Verified this round
Menu -> 3-2-1-GO -> launch -> cruise -> handbrake -> gate passes -> fail card (out of time) ->
pause/resume -> warp to 90% -> delivery -> win card (RANK B, 2 stars, best score, contract 2
unlocked). **Zero console errors** on every run.

### Still weak (start the next round here)
- **Still ONE route and one mode.** Sixteen contracts on the same 866 m lane; nothing after 48
  stars. Still by far the biggest gap - a second track, or a lap/time-attack mode.
- **The meadow is one saturated green.** Half the frame is flat grass with a blotchy texture; the
  crop fields are a mustard blob with a hard edge. Needs tonal variety (dry stubble, ploughed
  brown, hedgerow lines) far from the lane.
- **The horizon is still a wash**: pale hills, one haze band, chunky cloud blobs. The cirrus from
  R15 is invisible from the chase camera.
- **The river reads as a dotted white ribbon** at a grazing angle and the terrain around it is a
  hard olive cliff; there are visible polygon colour seams in the ground mesh in places.
- **Steering is still binary** (A/D are on/off). A tap is a tap; there is no analog ramp and no
  counter-steer assist, so the load still slides off faster than most players can catch it.
- **The trailer is still not pulled back by the verge assist** (carried from R11).
- **The gate fade is still a dissolve**, just a better-timed one. A depth-tested "see-through near
  the lens" shader, or no arch at all, would be the real fix.
- **Bulls are still hard to see** at 40 m and charge in a straight line with no tell.
- **The near-field meadow is still printed** (no blade geometry beyond the verge bank).
- **Sound has never been heard by a human**; perf only verified in headless Chrome.
- **The countdown adds 2.4 s before every retry** - worth making it skip on a key press.
