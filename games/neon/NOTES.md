# Neon Drift - iteration notes

## Round 26 - focus: BUGS, CONTROLS, CAMERA, GAME FEEL.
   The first ten seconds had to stop being a catapult, and the HUD had to
   stop contradicting itself.

### Older rounds, condensed
* **R1-R4** - built: 5-lane synthwave highway, curved road shader, sun, mountains,
  instanced city, hover car + trails, bloom + grade, Web Audio loop, sectors,
  stars, localStorage, `#all`. Then juice: sectors 1-6, HUD plates, camera,
  traffic, drone, phase wall, shield/overdrive, Time Attack, near misses.
* **R5-R9** - car rebuild, engine trails, sector palettes, combo, pickups,
  chain, lane threat strip, touch, three named badges per stage.
* **R10-R14** - proportions, wet asphalt, sweeper, tractor, interceptor, nitro
  pads, checkpoints, reactive music, tamer bloom, hover pods, HUD plates.
* **R15-R17** - hazard chevron bug, wreck cam, sun, ridges, city bands, grade.
* **R18** - seeker mines, plasma sentries, three sectors, featured-threat system.
* **R19-R20** - the heat economy, live objective chips, boost VFX, de-bloom.
* **R21** - camera snap on launch, hull value, monotonic speed curve, `DBG`.
* **R22** - grade pass, sparks, grounded paint, glass menu, strip = road map.
* **R23** - spike rakes, phase core + PHASE, sectors 18/19, off-road levees.
* **R24** - spawning rewritten (hazard is the beat), threat strip fixed, levees
  cut to a crash barrier, menu compaction.
* **R25** - measured playability: launch speed down, reaction-time spawn gaps,
  warm-up shortened, threat strip prints metres, HUD chips renamed, car
  emissive/backlight cut, menu panel moved off centre so the car is visible.

### The 10 worst problems measured THIS round (all from shot.mjs + DBG.st())

1. **THE SPEED WAS A STEP FUNCTION.** Logged live: sector 1 "WARM UP" launched at
   70 km/h and read **222 km/h half a second later**, cruised 165-200 km/h, and
   hit **323 km/h with Shift held in the tutorial**. `base = 35 + S.base*16 +
   prog*12` means every sector opens at motorway speed and the only "ramp" was
   the 1-second launch transient. There was no acceleration to feel and no
   speed curve between the 19 sectors.
2. **THE LAUNCH NITRO WAS A CATAPULT ON TOP OF THAT CRUISE** (+22 m/s at a 3.4
   damp rate = +90 km/h in 0.3 s, then straight back down).
3. **TIME ATTACK OPENED AT ITS TOP SPEED.** `prog = min(1, travel/max(goal,1))`
   with `goal = 0` is pinned at 1.0 forever, so TA had no ramp at all.
4. **THE HUD PRINTED TWO DIFFERENT ORB GOALS AT THE SAME TIME.** The star row
   said `ORBS 7 / 10` and the dot chip directly beneath it said `7 / 8`.
5. **`CHAIN best 0 / 4` SAT UNDER A BIG `x9 CHAIN` COUNTER.** One is the live
   chain, one is the record; a player reads it as "the game is lying".
6. **THE FEEDBACK POPS WERE THE LEAST READABLE THING ON SCREEN.** Anchored at
   `right:23% / top:56%` - over the right levee, out of the eyeline - as a dark
   plate with a 1 px border at 17 px. "ORB GOAL MET" and "SWERVE - OR JUMP IT"
   were grey smudges over the tarmac.
7. **THE TAIL WAS A FACE - AGAIN.** Nine rounds of comments swearing to stop it
   while the code shipped two 0.44 m cyan bars at x = +-0.28 on a dark panel:
   two eyes, every frame, for the whole run.
8. **THE CAMERA SAT ON THE REAR BUMPER.** At CAM_Z 7.15 / height 1.94 the car
   filled a fifth of the frame and its flat rear panel was the biggest object
   on screen, so the road you actually play on was the small part.
9. **THE FIRST DECISION WAS 237 M / ~9 SECONDS AWAY** in the tutorial (measured:
   `haz 237` on the first frame), because the beat gap is authored in metres of
   *reaction time* and the cruise was too slow for the old 200 m warm-up gap.
10. **THE HEAT MULTIPLIER `x1.08` WAS AN UNLABELLED NUMBER** in a plate whose
    only word was "HEAT", and the third star row (`HEAT 10 / 100`) duplicated
    the heat bar three centimetres above it.

### What changed

**SPEED IS NOW A REAL CURVE (1, 2, 3).** The cruise ramps on two axes -
progress through the level AND the first 26 seconds of the run:
`s0 = 24 + base*12`, `s1 = s0 + 12 + base*14`, `base = lerp(s0, s1, prog*0.62 +
spin*0.38)`. Sector 1 now measures **63 -> 103 -> 106 -> 111 -> 116 km/h** over
the first five seconds and closes around 160; sector 6 opens at ~150 and the
top sectors open higher still. Boost is a flat **+26 m/s** (the biggest single
jump available), nitro pads +15 scaled by what is left of them, and the launch
nitro is a 0.45 s push instead of a 0.8 s catapult. Ramp-in damp 0.75, ramp-out
2.6, so you accelerate *into* a corner instead of being thrown out of one.
Time Attack's `prog` is fixed (goal 0 -> 0, not 1).
Every speed-scaled effect was re-based on the new range or it all went dead:
camera pull-back, FOV widening (+11 deg by 60 m/s), warp streaks, motion blur,
music tick, engine pitch, heat's "driving hard" threshold (62 -> 40 m/s).

**HUD TELLS THE TRUTH (4, 5, 10).** The duplicate orb chip is gone; the
objective column is now headed `STARS` with a star glyph per row that lights
gold when earned, and the rows read `ORBS 7 / 10`, `CHAIN 0 / 4`, `HEAT 11%`.
The heat multiplier plate is labelled `HEAT · SCORE BONUS`.

**POPS ARE FEEDBACK AGAIN (6).** Moved to dead centre under the threat strip,
20 px, 2 px current-colour border plus a coloured outer glow, stacking downwards
instead of into the banner. "SWERVE - OR JUMP IT" is now the second-most
readable object on the screen after the speed.

**THE TAIL IS A LIGHT BAR (7).** One continuous 0.94 m cyan bar with a thin
white hot core and dim magenta outer brake corners. No two dots, no face.

**CAMERA (8).** CAM_Z 7.15 -> 8.05 and height 1.94 -> 2.16 (both in the loop
and in `snapCam`). The car is now a shape in a scene; the carriageway, the
threat strip's targets and the horizon all got bigger.

**PACING (9).** Tutorial first hazard 237 m -> ~160 m (spawn frontier 140 -> 92,
scripted teaching gate window 200-250 -> 148-205), so the first decision lands
at about six seconds instead of nine.

### Verified
Zero console errors on: `#all` menu, launch, lane change, jump, boost, pause,
forced death, return to menu, and an autopilot run of sector 6 (`DBG.st()`:
`d 175 kmh 156 ... ents 106` then a clean death at 300 m). 12 screenshots read.

### Still weak - start here next round

* **THE CAR IS STILL A BLUE SLAB.** The tail bar and the pull-back helped, but
  from the chase camera it is one mid-blue value with no visible glasshouse
  (canopy is 0.6 m wide on a 1.9 m car) and no ground contact. The honest fix
  is a geometry pass: wider dark canopy, darker flanks than deck, and a soft
  contact shadow so it stops looking like it is painted on the road.
* **THE MENU HERO CAR IS CROPPED BY THE RIGHT EDGE** again at the new camera
  distance - the R25 gutter offset needs re-tuning for CAM_Z 8.05.
* **THE LANE-CHANGE LEAN IS TOO STRONG.** At 23/s camera tracking plus 0.016 of
  body roll the car visibly tips over during a dash; it reads as a rollover,
  not weight.
* **BALANCE IS STILL ONLY PROVEN BY A DUMB BOT.** No difficulty option, no
  practice mode, and the bot dies at 300 m in sector 6.
* **SECTORS 18/19 AND THE SPIKE RAKE HAVE NEVER BEEN PLAYED FOR REAL**; touch
  untested since R21. The slower cruise may also have made the late sectors too
  easy - nobody has measured a full clear since the speed rewrite.
* **THE DEAD `_oldSpawnTailRemoved` STUB** (~65 lines) is still in the file.
* **NO FPS MEASUREMENT** on a sector-19 road with 120+ live entities.
