# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank -> chain blazes for a combo -> beat your bonus objectives.

## Structure
13 missions + an ENDLESS mode (level-select cards with stars, best score, mechanic chips,
3 stars + localStorage, `#all` unlocks, the endless card is always open) + a **WATCH
AUTOPILOT** demo (menu button, or `#bot`; any key hands the stick back). Start -> select ->
play -> win/lose panel with rank. ESC pause, R restart, M mute.

## Rounds 1-7 (summary)
- **R1** flight model + chase camera rewritten; fires, rooftop collision, water jet + reticle,
  street furniture, HUD. **R2** art direction: dusk palette, real asphalt/facade/roof textures,
  instanced traffic, richer HUD.
- **R3** tactical minimap, burning cars, winch rescues, gas cylinders, fire spread, hull
  damage, 3 missions + ENDLESS. **R4** water jet rebuilt, results screen with rank/stars,
  bonus objectives, marker de-stacking, FIRE SURGES.
- **R5** balance pass, water economy, facade tints, autopilot as a test harness.
- **R6** blaze billboards, point-size clamp, camera reframe applied, city contrast, attract shot.
- **R7** art direction / lighting: road tile rewritten (no more grid), fog re-picked as real
  dusk aerial perspective, asphalt albedo lifted, blazes got an incandescent heart + a tall
  PLUME card, moving traffic, lamp light pools, minimap rewritten, start screen rewritten.

## Round 8 (this round) — focus: NEW CONTENT
### The 10 worst problems found by playing it
1. **A LOST BUILDING JUST DISAPPEARED.** `buildingBurns()` swapped in a charred material and
   hid the roof. The tower you had been fighting for stayed standing forever, so losing a
   building was a number going down, not an event. Nothing in the city ever changed.
2. **NO WATER ECONOMY, ONLY A WAIT.** The tank trickled back at 6.2%/s wherever you hovered.
   There was no reason to ever leave a blaze, no map to plan around, no decision.
3. **NO ESCALATION BEYOND ONE BLAZE.** A surge spawned a single fire near you and the mission
   settled into a routine. Nothing ever made you re-read the whole map.
4. **THE MISSION CARDS SAID "locked".** Fourteen missions and the select screen told you
   nothing about what any of them were or what you were unlocking (flagged in R7, still not done).
5. **CHARRED / RUBBLE ALBEDO WAS BLACK.** CHARTEX is ~0.02 linear; multiplied into anything at
   ground level it rendered as a hole in the tarmac.
6. **THE WATER JET WAS A HAIRLINE** (0.7 radius) — you could only see it if you were already
   looking for it. (Flagged in R7.)
7. **DUST READ AS PALE BALLS.** Collapse/douse puffs were few and big, so they hung over the
   roof as discrete white spheres instead of a mass.
8. **THE FIRST MISSIONS HAD NO STAKES.** Nothing could hurt you except fire; the airframe,
   the tank and the buildings were three unrelated bars.
9. **THE END SCREEN LISTED NUMBERS.** No sense of what the city looked like afterwards.
10. **THE TENDER/CITY EDGE WAS UNMARKED.** You could not see the map's landmarks from altitude.

### What I changed
- **NEW: BUILDINGS COLLAPSE.** Every lost tower now physically comes down: the whole slab
  (body, setback, crown, clutter — tracked per building in `B.parts`) sags on a smoothstep
  over 1.9 s, throws a low dark dust wall + debris + two shockwaves, and is replaced by an
  instanced field of broken concrete slabs on a blackened scar decal. It hurts: debris within
  the footprint shoves the heli and costs airframe. Rubble lowers `B.h` to 1.9 m so you can
  fly over the lot. New `RUBTEX` broken-concrete albedo (problem 5) and `scarGeo`/`scarMat`.
- **NEW: THE WATER TENDER.** A modelled fire engine (body, cab, glass, ladder, wheels,
  flashing red/blue light bar) parks at the intersection furthest from the fires, with a
  ground halo, a faint marker column, a pulsing ring, a **blue droplet on the minimap** and a
  screen marker that only appears when the tank drops under 55%. Hover low over it and the
  tank fills at 34%/s (5x the on-the-wing trickle); the water bar turns cyan and reads
  REFILLING. The autopilot flies home to it when dry. This turns every mission into a route.
- **NEW: EMBER STORMS.** Missions 12 and 13 (and only those) get two storm events: three
  spot fires ignite across the city at once, a wind-driven rain of embers falls for 6 s, and
  an EMBER STORM banner goes up. It punishes tunnel vision.
- **NEW: 2 MISSIONS** — 12 *Ember Storm* (7x6, 8 fires + 4 car fires, 4.8 m/s wind, storms)
  and 13 *Inferno* (8x7 = the biggest city, 10 fires, cars, 3 rescues, gas cylinders, rain,
  5 m/s wind, storms). 13 missions + endless.
- **Mission cards rewritten**: every card now shows up to three mechanic chips
  (STORM / SPREAD / GAS CYL / RESCUE / CAR FIRES / RAIN / HIGH WIND / SURGES / WAVES) and a
  locked card says *beat mission N to unlock*. The grid was re-fitted (6 per row, tighter
  cards, scrollable screens) so all 14 fit on one screen.
- **Water jet widened** (radius 0.7 -> 1.0-1.35, splash fan 0.8 -> 1.25-1.55) so the stream
  reads at working distance.
- **Dust re-tuned**: 130 small dark puffs instead of 70 big pale ones.
- **Autopilot** now targets the tender when the tank is under 22%.

### Still weak (start the next round here)
- **The city floor is still one flat brown field from cruise altitude.** Flagged in R7 and
  not fixed: no block-level tonal variety, no pavement contrast, the street grid is still
  illegible above ~120 m. This is the single biggest remaining art problem.
- **Collapse is not yet in the endless mode's rhythm** and there is no "last building"
  tension; losing 3 is still an abrupt fail with no warning beat.
- **The tender is only a refill.** It has no second life (no hose winch, no crew, no
  objective to defend it).
- **Ember storms are a scripted timer.** They never react to how well you are doing, and
  they do not touch the street fires or the gas cylinders.
- **No colour grade** (lift/gamma/gain), no heat shimmer over a blaze, no bloom on the fire
  beyond UnrealBloom's default. Flagged in R7, still open.
- **Smoke particles still do not collide or billow**; the plume card carries the read.
- **The results screen is still a list of numbers** over an orbiting camera that can end up
  inside a tower. No celebratory VFX beyond confetti, no replay of the night.
- **Difficulty is still measured with the perfect autopilot.** Mission 13 was tuned down from
  a brutal first pass on one bot run; that is one data point, not balance.
- **No music**, and the mission hints are still three lines of text at the bottom.
- **No camera occlusion** for setbacks at low altitude. Flagged in R6 and R7, still open.
