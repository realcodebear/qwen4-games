# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + numbered HUD marker) -> fly it -> hover and soak it
-> manage the tank and bucket charges -> chain blazes for a combo -> beat the bonuses.

## Structure
**20 missions + ENDLESS (Night Siege)** + a WATCH AUTOPILOT demo. Level-select cards with
stars, best score, S/A/B/C rank, mechanic chips, 3 stars + localStorage, `#all` unlocks,
`#lvlN` jumps straight into mission N.
**4 unlockable HELI LIVERIES** bought with campaign stars (12 / 27 / 40).
ESC pause, R restart, M mute, **G bucket drop** (or right mouse), F spray, SPACE/SHIFT up/down,
**Q OVERDRIVE**.

## Rounds 1-18 (summary)
**R1-R4** flight model, chase cam, fires, water jet, HUD; dusk art direction + real textures;
minimap, burning cars, winch rescues, gas cylinders, fire spread; jet rebuilt, results screen,
bonus objectives, FIRE SURGES.
**R5-R8** balance + water economy, autopilot harness, blaze billboards, lighting/fog pass,
PLUME card, building COLLAPSE, WATER TENDER, EMBER STORMS, mission cards.
**R9-R12** polish + the balance rebuild (the game had been UNWINNABLE), colour grade, jet as
droplets, street skirt, real facades, lit smoke, sun dropped for raking shadows.
**R13-R15** HELI-TACK BUCKET DROP, SMOKE BANKS, missions 14-15, CLEAN SWEEP, sun-core bloom
fix, 4 LIVERIES, THE WASH FIX (fog palette, S-curve grade), water jet widened, bucket drop
rebuilt as particles, RAIN as LineSegments, mechanic chips in-mission.
**R16-R17** THE COUNTER-LIGHT (cold fill vs warm key), water impact read (`wetPatch`), camera
retuned; then THE FORM FIX — key light dominant, real sun disc + cirrus, **the tower itself
catches fire** (additive window-grid shell + soot shell), camera 25.5 m back, drifting ash,
one "tactical glass" HUD language.
**R18** NEW CONTENT: **HAZMAT PLANTS** (own countdown, +14 s from a bucket drop, detonation
costs hull + 2 new blazes), **IGNITER DRONES** (first moving enemy; F mist shreds them),
missions 16-18, endless plants both from wave 5/7, green/pink HUD vocabulary, `#lvlN` hash.

## Round 19 (this round) — focus: FUN AND DEPTH (juice, a new verb, real threat readability)

### The 10 problems I saw when I started (all from my own screenshots, not guesses)
1. **Drones are invisible.** Verified: at 12 s and at 16 s in mission 17 the HUD said
   `DRONE x1` and the AIRFRAME had already lost a pip — the enemy had come up behind the
   chase camera, hit us off-screen and been recycled. The player is damaged by something
   they cannot see. This was the single worst problem in the game.
2. **The mission-select title was clipped and unreachable.** `justify-content:center` on an
   overflowing flex column pushes content above the scroll origin, so "SELECT A MISSION" and
   the star total were cut off with no way to scroll to them.
3. **A grey golf ball hangs in the sky in almost every frame.** Two causes found: the R17 sun
   disc was a 3.3-degree-radius smoothstep that overexposed to white, and smoke puffs grew
   without a size ceiling, so an old puff that rose clear of the plume card became a 10 m
   opaque ball over the skyline.
4. **No reward loop beyond stars.** The core verb (hold F) had no build-up and no payoff
   moment; a good run and an average run felt identical.
5. **Two more missions were missing** and the curve stopped at 18; the start screen still
   claimed "15 missions".
6. **The overdrive-less HUD had no room for a new verb** — the bottom bar needed a second row.
7. **The drone had no audio identity** (it reused the spread swoop) and no searchlight, so it
   was a black 3 m box against a black city.
8. **The autopilot ignored the new verb**, so the demo could not show it.
9. **The keys card / pause text / flight brief** all needed the new control.
10. **The chem plant is still a small prop** (carry-over, still not fixed — see below).

### What I changed
- **OVERDRIVE — a new mechanic and the round's main addition.** Every success feeds a meter
  (fire +18, car fire +24, rescue +34, chem secured +30, drone downed +12). At 100% press **Q**
  for 8 seconds: the tank stops draining, soak rate x2.15, the mist/soak radius grows from
  5.6 m to 8.6 m, the drone kill cone from 12 m to 21 m, the jet throws 55% wider, FOV kicks
  +4, a cyan vignette fades in, a cold-mist corona runs off the belly, and it opens with a
  shockwave, screen flash, hit-stop and a rising pressure chord. The meter is a permanent HUD
  row (READY pulses; while active it drains and counts down in seconds), it is on the keys
  card, the pause card, the flight brief and the title hint, and the autopilot spends it over
  a live blaze so the demo shows it.
- **DRONES BECAME REAL ENEMIES.** They now spawn 6 s after launch (was 12) inside a **60-degree
  cone in front of the nose** instead of a random bearing, at 62-85 m instead of 117 m, scaled
  1.7x, with a **sweeping searchlight cone**, a hazard strobe, a bigger ember glow and a thin
  rotor whine. Most importantly they **creep in at a third speed and hold station ~28 m off
  the nose for 6 s** before committing to the dive — that is the window the water mist exists
  for, and it is long enough to actually see and shoot the thing.
- **THE GOLF BALL IS GONE.** The sun disc is now ~1.2 degrees, softer and warm instead of
  clipped white; every particle pool has a hard size ceiling (smoke 5.6 m, steam 4.6 m,
  flames 3.0 m) so a risen puff can no longer become a ball. The title screen is now the clean
  frame it never was.
- **Select screen fixed** (`#select` is top-aligned and scrolls from the top; cards tightened)
  so the title, the star total and the livery bar are all reachable.
- **2 NEW MISSIONS**: 19 *Meltdown* (12 fires, 5 cars, 3 rescues, 3 gas, 3 chem, 3 drones,
  rain, storm, bucket x2 — everything at once, and the tip teaches spending overdrive on the
  chem plants) and 20 *Hellfire* (13 fires, 4 drones, 4 smoke banks, the hardest curve point).
  Everything downstream (card, hash, NEXT MISSION button, star total) is derived from
  `LEVELS.length`, so it all updated itself.

### Verified
Title, select, mission 1 on autopilot (score 1380, combo x4, overdrive charged to 72%),
mission 16, mission 17 (drone now visible in frame with its marker at 47-61 m and holding
station), **zero console errors on every run**. I also caught and fixed two bugs I introduced
mid-round (`odOn` read from `updateHud` before it existed, and a `const` reassigned in the
drone standoff code).

### Still weak (start the next round here)
- **The drone is still hard to SEE at range.** It spawns in front and holds station, but at
  47 m it sat at the very left edge of the frame with only its HUD marker over it. It needs
  a dedicated off-screen/edge ARROW that points at it, and probably a brighter body
  (the airframe is still dark metal on a dark city). I never got a screenshot with the drone
  clearly filling a useful part of the frame.
- **Overdrive is untested by a human and unbalanced.** I never saw it fire in a screenshot —
  the autopilot charges it but I could not force a trigger. 8 s at 2.15x soak may trivialise
  the late missions; it probably wants a shorter push or a score multiplier instead.
- **The chem plant is STILL a 2.7 m prop** (R18 carry-over, third round in a row).
- **Missions 2-20 have never been flown by a human**; only the autopilot clears maps.
- **The water jet is still the weakest asset** (R17 carry-over): at distance it is a white
  column, not a cascade.
- No music, no heat shimmer, liveries are colour swaps only, the lose screen hides the city.
- Rooftops are still big flat planes; the burn shell can still look like an orange box on a
  short tower.
