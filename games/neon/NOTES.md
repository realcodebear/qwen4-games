# Neon Drift - iteration notes

## Round 20 - focus: full playthrough polish (start -> win/lose -> restart)

### Older rounds, condensed
* **R5-R9** - hero car rebuild, engine trails, sector palettes, combo, shield /
  overdrive / magnet pickups, near-miss chains, the lane threat strip, touch.
* **R10-R12** - car proportions, art direction (killed the pink horizon, raised
  the lens, two-tone deck, tail light bar, wet asphalt).
* **R13-R14** - the sweeper, tractor beam, interceptor, nitro pads, checkpoints,
  reactive music, tamer bloom.
* **R15-R16** - hazard chevron bug, wreck camera, car readability, filled first 10 s.
* **R17** - the sun, the ridge + two city bands, hover pods, HUD plates.
* **R18** - seeker mines, plasma sentries + lances, three new sectors, the
  featured-threat system, speedometer fix, threat-strip range bars.
* **R19** - the heat economy, live objective chips, the boost VFX rebuilt as
  screen-space spokes, the car's back light, hazards de-bloomed, HUD layout.

### The 10 worst problems found this round (all measured, not guessed)

1. **THE R19 HEADLINE FEATURE WAS DEAD.** `objT` was never decremented, so
   `refreshObjs()` ran exactly once on the first frame of a run. The three live
   objective chips printed `ORB RUN 0/10`, `CHAIN x4 x0`, `REDLINE 0%` forever
   and no objective was ever awarded. Verified in four screenshots.
2. **THE NEAREST HAZARD WAS 140 M AWAY.** Instrumented the spawner: at launch
   the road held 31 orbs and 2 gates, the closest 140 m out - 3.5 s of blank
   tarmac, every time. That is why every review screenshot looked empty; the
   sector was not sparse, it was *distant*.
3. **HEAT WAS FREE.** Holding a combo paid +1.6/s with no input, so a passive
   player hit HEAT II in five seconds. The risk economy R19 built was a lie.
4. **A ONE LANE HURDLE IN A FIVE LANE ROAD IS NOT A DECISION.** Sector 1 could
   never spawn a two lane gate, so the tutorial sector had nothing to steer for.
5. **THE CAR WAS 15 % OF THE FRAME.** At CAM_Z 8.35 / camY 2.28 the bottom
   third of the screen was empty tarmac and the hero was a pebble.
6. **THE BOOST VFX WAS INVISIBLE.** The R19 spokes were 0.2 deg wide - about
   2 px of 8 % grey - and animated by an 8 degree rotation, which reads as
   nothing at all. Holding Shift produced no feedback whatsoever.
7. **THE CHAIN WAS PRINTED TWICE** - a chip in the top-left stack and a 52 px
   counter over the road - and the objective column was 9 px dim purple.
8. **HEAT STILL HAD NO WORLD PRESENCE** (open since R19): a number in a plate.
9. **THE CONTROL HINT WAS UNREADABLE** (10 px at 0.8 opacity) and **LAUNCH** was
   13 px pink on pink - the most important button in the game was the least
   readable thing on the start screen.
10. **NO WAY TO REVIEW THE GAME WITHOUT A HUMAN.** No autopilot flag, no state
    probe; every check was a blind screenshot.

### What changed

**THE OBJECTIVES WORK (1).** `objT -= dt` in the frame loop. They now tick live
(ORB RUN 7/10, REDLINE 16 %), gold out and pay 800 pts the instant one lands.

**HAZARD DENSITY IS NOW A GUARANTEE (2, 4).** `spawnPattern` tracks
`G.lastHazS`; if the last hazard is more than 62 m behind the incoming beat it
*forces* a hazard, using the sector's featured threat when it has one. Beats
are 25 % closer (58-47 m instead of 76-63). Two lane gates spawn from sector 1
(30 % there). Measured after: a barrier every 60-130 m, i.e. inside two seconds.

**HAZARDS ARE READABLE FROM A THIRD OF THE HIGHWAY (2).** Each gate now paints
a 22 m striped lane of hot light on the approach (`userData.warn`, animated)
and its two beacon columns went 3.9 m -> 8.6 m. Up close the barrier is a huge
orange striped wall; from 150 m it is an unmistakable orange band.

**HEAT IS EARNED (3).** It only builds while boosting or on nitro (+9/s), in
the interceptor's slipstream or above 62 m/s (+3.2/s), and it bleeds at 4.2/s
otherwise. Coasting no longer pays.

**HEAT HAS A WORLD PRESENCE (8).** The two engine ribbons - the biggest thing
the player sees - lerp from the livery colour to white-hot orange and widen
with the gauge. At REDLINE the car trails fire.

**THE CAMERA MOVED IN (5).** CAM_Z 8.35 -> 7.75, camY 2.28 -> 2.06. The car is
now ~22 % of the frame, reads as a car, and the dead tarmac is gone.

**THE BOOST IS UNMISSABLE (6).** The spokes are 4x wider, doubled with a
magenta layer, masked closer to the centre, and the animation is a 1.1 s
zoom-out instead of a rotation, so they stream past the lens.

**HUD DECLUTTERED (7, 9).** The duplicate combo chip is gone (the big counter
owns it), the objective column is 11 px and brighter, the hint is 12 px at 0.95,
and LAUNCH is a 17 px high-contrast plate.

**REVIEW TOOLS (10).** `#auto` drives the built-in test autopilot from launch,
`#gates` forces every beat to a barrier, `#boost` holds the throttle open and
`#heat<n>` pins the gauge. These found problems 2 and 6.

### Verified
Zero console errors on: the menu (locked and `#all`), launch, a full autopilot
run to a crash at 262 m, the wreck camera, the death panel, the pause panel and
the retry path.

### Still weak - start here next round

* **THE CAR IS STILL A DARK WEDGE.** Bigger and better lit, but the tail deck
  is near-black and the canopy is a hump. It needs an emissive livery wash.
* **HAZARD READABILITY AT 200 M+ IS STILL WEAK.** The beacons help, but the
  city towers and the sun sit right behind the vanishing point, so a distant
  barrier is an orange speck. A horizon-line glow band behind the road, or
  silhouetting the hazards against a darker sky, would fix it properly.
* **THE OFF-ROAD IS STILL A VOID.** The bottom-left of the frame is a flat
  purple grid that ends at the guard rail (open since R17).
* **THE ROAD STILL REFLECTS NOTHING** (open since R17).
* **THE CITY WINDOWS ARE STILL CONFETTI** - large multicoloured squares
  (yellow / pink / cyan) that compete with the gameplay objects.
* **CHECKPOINTS STILL HAVE NO STAKES** (open since R14).
* **Sector 1 may now be too hard**: the test autopilot dies at ~260 m. It is a
  crude bot, but the first-run difficulty should be playtested by hand.
* **Zero Hour (7.2 km) and Time Attack have still never been played end to end.**
* **Touch controls were not re-tested** after this round's HUD changes.
