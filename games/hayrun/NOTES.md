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
**R5-R7** score/star bug fixed, camera pulled back and re-framed twice, art direction pass
(lit grass, contrast, contact shadows, wider tree palette, unified wooden HUD).
**R8-R9** content: 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a
real air state, 12-card menu; then checkpoint gates with a perfect line + streak multiplier,
low-poly canopies with camera dissolve, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower, game feel (handbrake became a real drift, steering
retuned, verge assist, road widened, skid marks, drift FX, gate HUD pill, outlined score pops),
art pass (ground drift, real water shader, light shaping, oak gate banner, night lifted).
**R13** windfall bales (a collectible), bulls (the first hazard that attacks - horn turns it),
farm barriers (the first timed obstacle), 4 new contracts (16 total / 48 stars), 8 gates,
fixed a real `hide is not defined` crash, intro tips turned into a queue.

## Round 15 - focus: full playthrough polish

### The 10 worst problems, found by playing 30+ screenshots
1. **The CHECKPOINT banner sat on top of the rig every single time you crossed a gate.**
   R12 faded it on the rig's own progress, which is ~20 m too late - the plank was still solid
   while it sat between lens and trailer, cutting the load in half eight times per run.
2. **The trailer was clipped off the bottom of the frame whenever the rig was stationary.**
   The back of the trailer projected 24 degrees below the aim axis in a 27 degree half-fov.
3. **Going off the lane was a dead end.** The verge assist only reaches 7 m; beyond that the
   road was often out of frame and the only feedback was a red "OFF ROAD" sticker. Two runs
   ended with the tractor beached in a field, engine revving, nothing to do but press R.
4. **No pause.** ESC only worked on the result card, so a run could not be interrupted.
5. **The river read as a strip of brushed aluminium** (carried from R12, still broken): at a
   grazing angle the Fresnel term hit 1.0 everywhere, so the surface was 80 % sky colour, and
   the glitter term `sin(x)*sin(y)` drew a regular grid of white dots that read as a tile.
6. **Ranks were meaningless.** 3 stars - and RANK S - fell out of "full load, no losses, any
   time left". Every finished contract was an S; the gates, the whole scoring system, meant nothing.
7. **The start "crane in" never happened.** `reset()` set the crane camera, then a second block
   eight lines later overwrote it with the settled chase view. Every run opened with a hard cut.
8. **Three HUD banners stacked over the middle of the screen** (off-road warning at y150, tip
   toast at y206, gate toast) exactly where the road ahead is.
9. **The sky was a flat pale wash** (carried since R12) - one colour from horizon to zenith with
   only the chunky instanced blobs for texture.
10. **The wind/lose loop was untested.** The win card, fail card and Retry had not been exercised
    in several rounds; the fail card also gave no reason to try again.

### What changed
- **Gate arch rebuilt around the camera.** The arch is now 6.9 m posts with the plank at 6.1 m
  (was 5.4 / 4.75), so it clears the top of the bales on screen; and the fade is geometric -
  it dissolves the gate only while it is genuinely *between the camera and the rig*
  (`t = (gate-cam).(rig-cam)/|rig-cam|^2`), fading by distance to the lens (11 m -> 3 m) with a
  fast lerp. Posts and pylons go with it. Verified by crossing gates on contracts 1, 14, 15, 16.
- **Camera re-framed**: boom 22.5 -> 26.5 m, eye 9.0 -> 8.6 m, aim point moved from
  `car.y + 1.2` to `car.y - 0.9` and 27 -> 34 m down the lane. The whole rig now sits in the
  lower third at rest AND at speed, with the lane owning the frame.
- **BACK ON THE LANE indicator.** A pulsing chevron strip under the progress bar appears the
  moment the rig is more than 1.6 m off the shoulder: distance, and which way to steer
  (the road normal `-tz,+tx` *is* the camera-right vector, so `lat > 0` = steer left - the first
  version had this backwards and was caught in a screenshot).
- **WINCH.** Off the lane by more than 7 m and stuck under 1.6 m/s for 3.5 s, the tractor is
  pulled back onto the dirt for -4 s, with a straw burst, a thud and a toast. No more dead ends.
- **Real pause** (ESC or P, and automatically on window blur): wood card with Resume / Restart /
  Contracts, world AND countdown frozen, engine muted. Added to the key chip row.
- **Water shader fixed**: reflection capped at 0.42 (was 0.8 of pure sky), ripple normals roughly
  doubled, glitter phase broken by two extra waves and gated by `smoothstep` so it is sparkles
  and not a dot grid, deeper/shallower palette in both the material and `applyLevelLook`
  (which was overwriting it - the first fix did nothing until this was found), glit 1.0 -> 0.5.
- **Sky**: haze band narrowed (11 -> 16) and weakened (0.62 -> 0.42) so the blue comes back, plus
  two bands of wispy high cirrus in the dome shader (sin noise, no geometry, night-aware).
- **Ranks earned on the lane**: 3 stars now needs the full load, no losses, time in hand AND 75 %
  of the gates; RANK S additionally needs 60 % of them *perfect*.
- **Crane-in start restored** (the duplicate camera block deleted), tips/warn re-stacked
  (back 146 / warn 196 / toast 246, toast smaller), and all three hidden in the menu.
- HUD/debug: `window.__hr` gained nothing new this round, but the existing `warp/f/go/auto`
  hooks made a scripted full playthrough possible - keep them.

### Verified this round
Menu -> contract 1 -> gates -> win card (RANK/stars/best score) -> Retry -> fresh run;
out-of-time fail card; pause/resume/restart/contracts; contracts 1, 5, 11, 14, 15, 16 driven
end to end with the in-page autopilot. **Zero console errors** on every run, **60.0 fps**
measured with `__hr.fps()` on the heaviest contract.

### Still weak (start the next round here)
- **Still ONE route and one mode.** Sixteen contracts on the same 866 m lane; nothing after 48
  stars. This is still the biggest gap by far - a second track, or a lap/time-attack mode.
- **The cirrus is barely visible in play.** The chase camera only sees dome elevation 0-25 degrees
  and the distant hills cover the rest, so the sky is still mostly a flat wash. It needs to be
  fixed in the *horizon* layers (hill colour, cloud blobs, fog band), not the dome.
- **The gate fade is still a dissolve.** It reads better than before but a plank evaporating
  10 m from the lens is still a trick; a real fix is drawing the arch with a depth-tested
  "see-through near the camera" shader, or dropping the arch and using two lamp posts only.
- **Bulls are still hard to see** at 40 m (a brown blob on green) and charge in a straight line
  with no tell.
- **Windfall bales** are still small on a wide lane; the ring helps, a lane-wide band would read.
- **The near-field meadow is still printed** (no blade geometry beyond the verge bank), and the
  crop fields are a grid of blobs.
- **The fail card is a pale pink win card** - it should feel like a loss, and the "one more try"
  hook is still just a number.
- **Sound has never been heard by a human**; perf is only verified in headless Chrome.
- The trailer is still not pulled back by the verge assist (carried from R11).
