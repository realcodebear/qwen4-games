# Neon Drift - iteration notes

## Round 24 - focus: FUN AND DEPTH. The road was empty, and three old bugs
   were lying about it for fifteen rounds.

### Older rounds, condensed
* **R5-R9** - hero car rebuild, engine trails, sector palettes, combo, shield /
  overdrive / magnet pickups, near-miss chains, the lane threat strip, touch.
* **R10-R14** - car proportions, wet asphalt, sweeper, tractor beam,
  interceptor, nitro pads, checkpoints, reactive music, tamer bloom.
* **R15-R17** - hazard chevron bug, wreck camera, the sun, ridge + city bands,
  hover pods, HUD plates.
* **R18** - seeker mines, plasma sentries + lances, three sectors, the
  featured-threat system, threat-strip range bars.
* **R19-R20** - the heat economy, live objective chips, boost VFX as screen
  spokes, hazards de-bloomed, objective ticking.
* **R21** - camera snap on launch, hull value, monotonic speed curve, `DBG`.
* **R22** - grade pass, sparks not bokeh, grounded car paint, glass menu,
  the threat strip became a map of the road.
* **R23** - spike rakes, the phase core + PHASE mechanic, sectors 18/19,
  the off-road levees.

### The 10 worst problems at the start of this round

1. **THE ROAD WAS EMPTY - MEASURABLY.** `DBG.st()`'s "haz" field counted ORBS
   as hazards, so fifteen rounds of notes believed the road was full. It was
   not: the beat router claimed nine beats in twelve for filler, and the
   warm-up teaching gate tested `G.travel` while spawning writes to
   `travel + 330`. The first real hazard in sector 1 was at **632 m of a
   900 m run** - sixteen seconds of nothing.
2. **THE LANE THREAT STRIP WAS DEAD FOR FIVE OF ITS FIVE LANES.** `TH_EL` was
   built from `children`, which includes the "LANE THREAT" label: the loop
   painted lane 1 onto the label, wiped the label's class, and lane 5 never
   updated at all.
3. **THE STRIP COULD NOT SEE HALF THE HAZARDS.** `HAZ_KIND` is a table of
   PATTERN names (`pods`, `void`, `mines`, `sweep`) but the strip tested it
   against ENTITY kinds (`pod`, `gapmark`, `mine`, `sweeper`, `phase`). Pods,
   road holes, mines and phase walls were invisible to the one HUD element
   whose whole job is "which lane is blocked".
4. **THE LEVEES WERE A TUNNEL.** R23's 3.1 m wall sits 4.4 m outboard of the
   outer lane and the camera is at 3.2 m, so the near wall filled the side of
   the frame, cut across the sun and buried the skyline.
5. **THE MENU HID THE HERO IMAGE** (open since R22, third round running).
   Nudging the alpha down every round never works - a flat translucent violet
   over a dark scene is still a flat violet slab.
6. **THE MENU DID NOT FIT.** 21 sector cells each carried a two-line tag, the
   grid grew, and LAUNCH ran off the bottom of the screen.
7. **THE SPAWN LOGIC HAD NO RISK SHAPE.** Filler beats never sat next to a
   threat, so a hard sector was never a *sequence* of decisions - it was
   single hazards in a void.
8. **A ROAD HOLE PAINTED NOTHING.** A void is the one hazard you cannot steer
   around; it should own the whole strip.
9. **THE DEV READOUT LYED**, which is how 1-3 survived this long.
10. **THE DEAD BEAT ROUTER** left 60 lines of unreachable code behind.

### What changed

**SPAWNING REWRITTEN (1, 7).** `spawnPattern` is now ~35 lines: the HAZARD is
the beat and the filler is the garnish. Every beat rolls `hazRoll`
(0.46 -> 0.84 with difficulty) and is force-placed once more than `maxGap`
metres (126 -> 74, 205 in the warm-up) have been written without one. The
teaching gate tests the road position being WRITTEN, not the car. A threat
beat can add a second, smaller threat 34-46 m further on once `diff > 0.45`,
so a hot sector asks for two decisions in a row. `placeHazard()` now owns
pattern dispatch + the reward orb line in one place. Measured after: threats
every 50-120 m for the whole run instead of one at 632 m.

**THREAT STRIP FIXED (2, 3, 8).** `querySelectorAll('i')`, a new `HAZ_ENT`
table of real entity kinds used by the strip AND the spawner AND `DBG.st()`,
and a road hole paints all five lanes. Verified live: `thr 00122/...,18,18`.

**LEVEES (4).** `WALL_H` 3.1 -> 1.45 and a brighter, wider coping line. It is
now a crash barrier: the road still has hard edges and you see clean over it
to the sun and the city. This is the biggest single frame improvement since
R22 - the whole skyline came back.

**MENU (5, 6).** Heavier backdrop blur (9 px, brightness .62) with the panel
alpha dropped to .40-.46, cells given their own dark backing so the text
still reads, panel 700 -> 596 px, and the per-cell tag line replaced by one
summary line under the grid (`#gridInfo`) that names the selected sector.
Everything now fits and the hero car and both city banks are visible.

**DEV (9, 10).** `DBG.st()` measures real hazards; the old router is gone.

### Verified
Zero console errors on the menu, launch, lane changes, jump, boost, pause,
four autopilot runs of sector 1, and a forced sector-18 launch. Sector 1 now
puts a threat on screen from ~300 m and the autopilot reaches 655/900 m.

### Still weak - start here next round

* **THE FIRST 300 m OF EVERY SECTOR IS STILL ORBS ONLY.** Better than 632 m but
  the first ten seconds have nothing to dodge. Consider one scripted gate at
  180 m in every sector.
* **THE CAR STILL READS AS A DARK LUMP WITH CYAN TAPE.** Nine rounds of notes
  have failed on this; the answer is probably a rim light from below and a
  brighter top deck, not more trim.
* **THE THREAT SLOTS ARE STILL VERY DARK.** They work now but a clear lane and
  a far lane look almost the same at 1280 px.
* **THE BALANCE IS UNPROVEN.** The autopilot dies at 655/900 in the tutorial.
  A human may find the new density fair or brutal; no difficulty slider or
  practice mode exists.
* **THE DEAD `_oldSpawnTailRemoved` STUB** is still in the file (harmless).
* Never played end to end: Time Attack, Endless, Zero Hour. Touch untested
  since R21. The spike rake is still small at 120 m. Phase has still never
  been played for real.
