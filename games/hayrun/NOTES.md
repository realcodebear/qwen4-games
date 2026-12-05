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
**R20** camera boom 23.4 / eye 8.15, dial hub plate, night foliage + timber tinting, ford water
fixed at night, fail card names its cause, side-job panel beats instead of double-toasting,
menu cards show bales + clock.

## Round 21 - focus: bugs, controls, camera and game feel

### The 10 worst problems I saw after 20 screenshots
1. **The first 10 seconds were the dullest part of the game.** 2.4 s of countdown where the only
   legal input did nothing, then a polite 8 m/s^2 roll away. Nothing happened until second four.
2. **The steering rack answered late.** 11 rad/s in, 15 rad/s out: a flick took ~120 ms to arrive
   and a correction ~180 ms to undo - a metre of lane travelled blind at 45 km/h.
3. **The camera aimed with the trailer, not the road.** Its only bend signal was the jackknife
   angle, so on a long curve it stared straight down the middle while the lane ran off one side of
   the frame; the bend you had to read was off-screen and the other half was empty grass.
4. **The trailer was a ghost.** The tractor stopped dead on a trunk while the loaded bed sailed
   straight through it (and through haystacks) - the most broken-looking thing in the game.
5. **A stray float text landed clipped in the top-left corner** (reproduced in 3 of 6 runs): the
   clamp margins were sized for bare text, not for a 290 px "+320  +5s  PERFECT LINE".
6. **Score pops were unreadable.** Cream `#fff6cd` on sunlit grass with only a text-shadow
   outline; three stacked "-100"s on a hay explosion were nearly invisible.
7. **The result card landed on top of a still-bright HUD.** Clock, dial and progress bar at full
   contrast behind it, and the progress bar poked out from under the card's top edge.
8. **The card contradicted itself**: "Bales delivered 0 / 6" over a footer reading "0 of 5 bales".
9. **An intermittent hard crash on start**: `startContract` died on an `undefined` lookup, killing
   the run before it began (reproduced once in six starts).
10. **Toasts wrapped to a lonely second word** ("gates pay +time - drive between the gold /
    pylons"), and near hedgerow blobs still filled a frame corner as a flat dark slab.

### What changed (this round)
- **THE FIRST TEN SECONDS ARE NOW AN INPUT (1).** The countdown is 1.8 s (3-2-1 at 0.6 s a tick)
  and holding **W** through it winds the engine: revs, exhaust smoke, spinning wheels, straw off
  the drive wheels and a `HOLD W TO LAUNCH` bar under the countdown. At GO the bar is paid out -
  `v = 1.5 + pow * 5.6`, a hop, a shake scaled by pow, hit-stop, a straw burst scaled by pow, and
  a `GOOD LAUNCH` / `PERFECT LAUNCH` pop with a chime. Do nothing and you still roll away, but
  slower. Measured: 23 km/h one second after GO instead of ~9.
- **STEERING SNAPPED (2).** Rack rate 11/15 -> 20 in / 26 out (13 when reversing direction).
  The yaw clamp is untouched, so this is response, not twitchiness.
- **CAMERA LEADS THE ROAD (3).** New global `roadTanA`; the aim point now leans into the road's
  upcoming heading (`dRoad * 15`, clamped +-8.5 m) as well as the jackknife. Verified on the
  long right-hander at 78% and on the bridge approach - the bend is in frame before you need it.
- **REAL TRAILER COLLISION (4).** Two sample points along the bed (2.2 m and 6.4 m behind the
  hitch) test the collider hash each frame; a hit shoves the rig out, yaws the trailer, bleeds
  speed, and past 6 m/s throws straw, a thud, shake, a bale jolt and a `TRAILER CLIPPED` pop.
- **FLOATS FIXED (5, 6).** The on-screen clamp is now computed from the string length, and every
  float carries a solid dark plate (`rgba(38,20,4,.62)`, red for `.bad`) instead of leaning on a
  text-shadow outline. Readable over grass, road and night.
- **THE DASHBOARD STANDS DOWN (7).** `body.result` fades `#hud/#prog/#rcol/#topc/#back/#warn/
  #toast` to 0.1 while a card is up; removed on retry, contracts and menu.
- **CARD COPY (8).** `Bales delivered 0 / 5 needed (6 loaded)`.
- **CRASH (9).** `elPause` is cached once; no DOM lookup on the start path.
- **NEAR PROPS (10).** Canopy cull widened 13.2 m -> 15.5 m and the vertical window opened to
  -18..16 m, so crowns hanging below the eye go too. Toasts widened to 392 px.

### Verified
Menu -> Space -> launch-charged GO -> 80 s autopilot run (contract 1: gates, bridge, 78%) ->
out-of-time fail card -> retry, plus a `#all` run. **Zero console errors on every run.**

### Still weak (start the next round here)
- **One route.** 18 contracts and the rush all still use the same 866 m lane. Biggest gap left.
- **Near props still loom.** The cull widening is only a partial fix; gate pylons, milestone
  posts, trunks and hedge blobs within ~8 m of the eye are still big flat slabs at the frame
  edge. A real distance fade (or per-instance scale-down) on *all* roadside props is the fix.
- **The frame is still half empty grass.** The camera lead helps on bends but a straight has
  nothing but pasture either side; the lane needs more near-field content or a tighter boom.
- **The load reads as three fat tubes**, not round bales, and it overlaps the trailer rails.
- **Hay Rush still has one difficulty** - no tiers, no ghost, no per-gate splits.
- **Side jobs are untuned**: flat +400, two of the ten are nearly free, no both-jobs bonus.
- **Sheep (R20 #8) and dropped-bale reload markers (R20 #10)** are still untouched.
- **The launch mechanic is undiscoverable**: the bar appears but nothing tells a new player it
  is worth doing. The first-run tip queue should say so.
- **Sound has never been heard by a human**; perf only verified in headless Chrome.
