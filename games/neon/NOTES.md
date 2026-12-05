# Neon Drift - iteration notes

## Round 28 - focus: NEW CONTENT (new mechanics, new sectors, new palette worlds).
   Everything old had to keep working; 22 sectors, 0 console errors.

### Older rounds, condensed
* **R1-R4** - built: 5-lane synthwave highway, curved road shader, sun, mountains,
  instanced city, hover car + trails, bloom + grade, Web Audio loop, sectors,
  stars, localStorage, `#all`. Then juice: sectors 1-6, HUD plates, camera,
  traffic, drone, phase wall, shield/overdrive, Time Attack, near misses.
* **R5-R9** - car rebuild, engine trails, sector palettes, combo, pickups,
  chain, lane threat strip, touch, three named badges per stage.
* **R10-R14** - proportions, wet asphalt, sweeper, tractor, interceptor, nitro
  pads, checkpoints, reactive music, tamer bloom, hover pods, HUD plates.
* **R15-R18** - hazard chevron bug, wreck cam, sun, ridges, city bands, grade,
  seeker mines, plasma sentries, three sectors, featured-threat system.
* **R19-R22** - heat economy, live objective chips, boost VFX, de-bloom,
  camera snap, hull value, monotonic speed curve, sparks, glass menu.
* **R23-R24** - spike rakes, phase core + PHASE, sectors 18/19, off-road levees
  cut to a crash barrier, spawning rewritten (hazard is the beat), menu compaction.
* **R25-R26** - measured playability: launch speed down, reaction-time spawn
  gaps, warm-up shortened, threat strip prints metres, car pull-back, tail
  rebuilt as one light bar, HUD chips de-duplicated.
* **R27** - art direction pass: dark-paint/hot-trim car, two-colour key/rim
  light rig, a real floor under the grid plane, beacon balls instead of pink
  squares, pin-core orbs, cockpit that exists, menu hero-car angle.

### NEW CONTENT THIS ROUND

**1. THE SCRAPE BAR - the first hazard answered by DOING NOTHING.**
   Nineteen sectors and every hazard was swerve-or-jump. This is a full-width
   gantry whose underside sits 1.55 m over the tarmac: on the deck you pass, in
   the air you are cut in half. It is spawned with a low orb line UNDER it (the
   reward is staying down, +140, or +220 for a low pass) and often follows a
   ramp or an orb arc, so the space bar becomes a decision instead of a reflex.
   Skimming it pays heat. It paints all five threat slots like a void does, and
   `teach()` names it: "SCRAPE BAR - STAY LOW - DO NOT JUMP". It carries a
   drawn-in-code DOWN-chevron and a "LOW" wordmark on the object.

**2. THE WARP GATE - the first thing that moves YOU instead of the road.**
   Two counter-rotating rings at the same distance, cyan where you are and
   magenta over on the far side, joined by a lit link on the tarmac and a "WARP"
   wordmark. Drive through either and you are thrown out of the other one:
   lane snaps, +260, combo up, heat +10, boost +42 %, a twin-ring particle
   burst, hit-stop and shake. The far side always carries a 5-orb line, so it
   is a shortcut worth taking. It is deliberately NOT in `HAZ_ENT`, so it never
   paints a threat lane and never flares the danger vignette.

**3. THREE NEW SECTORS (19 -> 22), each with its own palette world.**
   * **20 SCRAPELINE** 5000 m - featured `scrape`; ramps, gates and pods under
     low bars. Sodium-amber industrial haze palette.
   * **21 WARP LINE** 5400 m - featured `warp`; voids, traffic, drones and long
     orb lines that the rings hand you for free. Deep-space teal / hot pink.
   * **22 TERMINUS** 8600 m - the new finale: every mechanic in the game, a
     rival that never leaves, 74 orbs, and the two R28 hazards in the mix.
     Bone-white-on-black, red siren city, white sun.
   Menu grid, star totals (/66), `#all`, unlock chain and the win panel's
   "NEXT SECTOR" all pick the new sectors up untouched.

### The 10 worst problems SEEN THIS round (shot.mjs, 16 screenshots)

1. **THE POP PLATES WERE GREY/COLOURED SLABS** - "COMBO X4" rendered as an
   orange rectangle with no letters in it. Two 26 px currentColor glows plus a
   34 px currentColor box glow, all eaten by bloom. Nine rounds of this.
2. **THE TARMAC WAS STILL PURE BLACK** (R27 carry-over, 17 rounds old).
3. **THE THREAT STRIP PRINTED NEGATIVE METRES** - "-1" in a slot.
4. **THE FIRST VERSION OF THE SCRAPE BAR WAS A WALL OF LIGHT** - a full-width
   additive cyan slab that wiped the entire frame as it passed the lens.
5. **THE SKY/CITY/ROAD SEAM WAS STILL A HARD BLACK BAND** (R27 carry-over).
6. **THE CAR IS STILL A BLUE SLAB** - no wheels, no nose, no wheel arch; from
   the chase camera it is a wedge with a light bar on it.
7. **HUNTER DRONES KILLED THE TEST BOT AT 85 M IN A NEW SECTOR** - the lock is
   1.05 s and the bot cannot answer it, so every "is this sector survivable"
   measurement in this game is really a measurement of a dumb bot.
8. **NO DIFFICULTY OPTION, NO PRACTICE MODE** (R27 carry-over).
9. **THE RIGHT-HAND SIDE OF THE FRAME IS STILL A VOID** (R27 carry-over).
10. **THE MENU HERO CAR STILL SITS OVER THE RIGHT LEVEE** and the panel covers
    60 % of the frame (R27 carry-over).

### What changed

* **POPS ARE LEGIBLE NOW (1).** `.pop` glow radii cut by more than half
  (10/26 px -> 5 px), box glow 34 -> 12 px, fill down to near-black
  (rgba(14,2,34,.88)) so the glyphs sit on something, plus a hard black drop
  shadow. "SHIELD UP", "WARP +263", "STAY LOW - DO NOT JUMP" and "UNDER +140"
  all read as words in every screenshot after the change.
* **THE ROAD HAS A SURFACE (2).** Tarmac base 0.050/0.030/0.130 ->
  0.078/0.052/0.185 and the wet sheen term 0.30 -> 0.36. Still far below the
  lane lines, but the bottom half of the frame is now tarmac instead of a hole
  (most obvious on TERMINUS, where the red energy pulse has something to run
  across).
* **THE STRIP CLAMPS (3).** Anything at or behind the car reads as empty
  instead of "-1"; the printed value is floored at 1 m.
* **THE SCRAPE BAR WAS REBUILT DARK (4).** Beam 1.15 -> 1.55 m of near-black
  metal, the additive field cut to 0.86 m at 0.38-0.54 opacity in a cooler
  cyan, the underside lip 0.95 -> 0.40-0.62, the two light curtains deleted.
  The hot parts are now the underside lip and the clearance slot on the road,
  which is what actually tells you there is a gap.
* **THE HORIZON GLOW IS WIDER (5).** Sky band exponent 13/34 -> 8.5/20 and
  amplitude 0.62/0.18 -> 0.78/0.30. Measurable on TERMINUS and WARP LINE; on
  the violet sector it is still subtle.

### Verified
Zero console errors on: `#all` menu (22 tiles), launch, lane change L/R, jump,
boost, pause panel, forced death, forced win + "NEXT SECTOR", autopilot runs of
Scrapeline / Warp Line / Terminus, and both new objects spawned in isolation
and driven through. 16 new screenshots read.

### Still weak - start here next round

* **THE CAR IS STILL THE WEAKEST ASSET IN THE GAME.** It has not had a geometry
  pass since R27's material pass. It needs a nose, wheel-arch pods and a
  silhouette that reads at 8 m - not another lighting tweak.
* **THE HORIZON FIX IS MARGINAL ON THE VIOLET SECTORS.** The band is behind the
  skyline; what is missing is a lit seam *between* the city and the road.
* **THE RIGHT SHOULDER IS STILL A VOID** whenever the road curves left.
* **NO DIFFICULTY TIERS.** Everything is tuned for one player; the notes have
  asked for three times.
* **THE DUMB BOT CANNOT ANSWER DRONES, PHASE WALLS OR WARP TIMING**, so no
  measurement in this file proves a late sector is fair. A human pass is still
  owed on sectors 18-22.
* **THE MENU PANEL STILL COVERS 60 % OF THE FRAME** and the hero car is still
  half off the right edge over the levee.
* **NO FPS MEASUREMENT** on a TERMINUS road with 100+ live entities.
* **THE SCRAPE BAR IS STILL NOT OBVIOUS AT 90 M.** It reads as "a bright line
  across the road" until it is about 25 m away; the wordmark helps but the
  clearance under it is only legible close up.
