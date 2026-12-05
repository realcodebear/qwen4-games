# Neon Drift - iteration notes

## Round 25 - focus: FULL PLAYTHROUGH POLISH. Speed, fairness, HUD legibility,
   the hero car, and the menu that has hidden it for 24 rounds.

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
  cut to a crash barrier, menu compaction, `DBG.st()` made honest.

### The 10 worst problems found this round (all measured, not guessed)

1. **THE SPEED WAS UNPLAYABLE.** Sector 18 opened at 269 km/h inside two
   seconds and Time Attack hit 310 km/h at 99 m. The launch nitro was a 1.3 s
   spike on top of a 35+ m/s cruise floor, so the first thing a player did was
   be thrown at 300 km/h with no ramp.
2. **THE SPAWN GAP WAS AUTHORED IN METRES, NOT SECONDS.** The old term capped
   speed scaling at 1.34x, so a boosted sector ran at 80 m/s and still dropped
   a hazard every 50 m - a decision every 0.6 s, forever. And the "double
   threat" offset was a flat 34-46 m: half a second at speed, unanswerable.
3. **WARM UP NEVER ENDED.** Its 0.22 threat roll and 205 m maxGap applied to
   the whole 900 m. A full autopilot run measured 150-230 m of blank tarmac
   in the second half - five seconds of nothing, twice.
4. **THE FIRST THING TO REACT TO WAS 240 m / 20 SECONDS AWAY** (R24 fixed the
   bug, not the design: the warm-up window was orbs-only to 340 m).
5. **THE THREAT STRIP COULD NOT ANSWER ITS OWN QUESTION.** Five dark
   trapezoids with a 26 %-opacity white bar. Clear lane, lane blocked at 110 m
   and lane blocked at 12 m all looked the same.
6. **THE HUD CHIPS WERE CRYPTOGRAMS.** "CHAIN x4  x0", "REDLINE 0%", "0 / 66".
   No player knows what REDLINE is or whether x0 is good.
7. **THE CAR WAS A GLOWING LUMP - AND THE CAUSE WAS FOUND.** The hull had
   `emissive 0x1c1466 @ 0.55`, i.e. the bodywork made its own light, so no
   facet could shade; and `backLight` at 1.15 lit the one face the camera sees
   for the whole run head-on and evenly. On top of that there were ~30 neon
   strips taped over the deck. Ten rounds of notes tried to fix a shape; the
   problem was lighting and trim density.
8. **THE BANNER WAS WHITE TEXT OVER THE SUN.** 32 px, no backing, printed
   straight across the horizon - unreadable and covering what you look at.
9. **THE HINT BAR WAS DARK ON DARK** at 12 px, 0.95 opacity, no plate contrast.
10. **THE MENU HID THE HERO CAR FOR THE 24th ROUND RUNNING.** The panel is
    centred, so the only free space is a 345 px gutter a 5.3 m car does not
    fit in at any usable camera distance. Every round nudged the alpha.

### What changed

**FAIRNESS (1, 2, 3, 4).** Launch speed 34 -> 15 m/s and the nitro spike
1.3 -> 0.8 s, so sector 1 now reads 70 -> 198 -> 175 km/h over the first five
seconds instead of starting at a motorway. The beat gap is now authored in
REACTION TIME: `lerp(1.85, 1.30, d) * speed` metres, floor 46 m, so nothing is
ever closer than ~1.3 s of road at any speed and heat can eat 22 % of it. The
double-threat offset and the filler-beat threat are `speed * 0.7-1.0` too.
Warm-up teaching is now the first 400 m only - after that the sector uses the
normal 0.46 -> 0.84 roll and 126 -> 74 m maxGap, which is why a full autopilot
run now measures a hazard every 60-90 m the whole way. There is a scripted
one-lane barrier gate at ~210 m in the warm-up so the first decision arrives at
6 seconds, not 20 - and that gate can never block the lane the player launches
in, because a first hazard you are already sitting on is a coin flip, not a
lesson (verified: a no-input run now reaches 379 m instead of dying at 246 m).

**THREAT STRIP (5).** Slots are 62x30, a blocked lane is a solid amber/red
plate with its lane number knocked out in black, and every blocked slot prints
the METRES to the hazard inside it. Verified live: `thr 00100/...` with "74"
in lane 1 on screen.

**HUD (6, 8, 9).** Badges renamed and given real progress: `ORBS 18 / 10`,
`CHAIN best 0 / 4`, `HEAT 10 / 100`; the end-panel chips say "goal ...".
The banner is 26 px on its own chamfered dark plate under the strip. The hint
bar is 13 px, near-white, on a 0.94-opacity plate.

**THE CAR (7).** `emissiveIntensity` 0.55 -> 0.18 and `backLight` 1.15 -> 0.38
with `topLight` 1.85 -> 2.5: bright deck, dark tail, hot light bar - the only
value structure a chase view can have. The tail panel is darker still. Deck
tape cut by more than half (spine stripe deleted, seams 0.5 -> 0.22, chevrons
0.85 -> 0.42, fender edges 0.75 -> 0.30, canopy frame 0.7 -> 0.34, cockpit
glow 0.55 -> 0.26). It is still not a beautiful car, but it is finally a car
with a top, a tail and a wing instead of a violet smear.

**MENU (10).** The panel is deliberately OFF CENTRE (`translateX(clamp(-186px,
-14.5vw, 0))`) and the attract lens pulls back to +3.4 m. The hero car now
sits whole and unobstructed in a 500 px stage on the right, with the skyline
and the levees behind it. This is the first round in which the menu shows the
thing it is selling.

**TESTING.** `DBG.auto(on, level)` now launches and selects the sector itself,
so `shot.mjs auto:60000,,12000` walks a whole level end to end. Used to verify
sector 1 (win at 900/900, 3 stars), sector 19 (bot dies at 173 m - it never
jumps), Time Attack and the menu.

### Verified
Zero console errors on: menu, launch, lane changes, jump, boost, pause/resume,
ESC to sectors, restart, a full autopilot win of sector 1, a forced sector-19
launch and a #all menu.

### Still weak - start here next round

* **THE CAR IS FIXED-ISH BUT NOT GOOD.** It reads now; it is still a blunt
  wedge. The next honest step is a real glasshouse (the canopy is 0.6 m wide on
  a 1.9 m car) and narrower front track.
* **SOMETHING FLOATS OFF THE RIGHT OF THE ROAD.** Around 300-400 m out there
  are 3-4 soft cyan blobs beyond the levee, off the carriageway, doing nothing.
  Never identified - check `updateArches` / `glowSprite` decorations against
  the road offset. They look like a bug in every review screenshot.
* **BALANCE IS STILL ONLY PROVEN BY A DUMB BOT.** It wins sector 1 and dies at
  173 m in sector 19. There is still no difficulty option and no practice mode.
* **SECTOR 19 AND THE SPIKE RAKE HAVE STILL NEVER BEEN PLAYED FOR REAL**, and
  touch has not been tested since R21.
* **THE DEAD `_oldSpawnTailRemoved` STUB** (~65 lines) is still in the file.
* **NO FPS MEASUREMENT.** The notes claim 60 fps; nobody has measured it on a
  sector-19 road with 130 live entities.
