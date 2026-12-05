# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + numbered HUD marker) -> fly it -> hover and SOP it
-> manage the tank and your bucket charges -> chain blazes for a combo -> beat the bonuses.

## Structure
**15 missions + ENDLESS (Night Siege)** + a WATCH AUTOPILOT demo. Level-select cards with
stars, best score, S/A/B/C rank, mechanic chips, 3 stars + localStorage, `#all` unlocks.
**4 unlockable HELI LIVERIES** bought with campaign stars (12 / 27 / 40).
ESC pause, R restart, M mute, **G bucket drop** (or right mouse).

## Rounds 1-13 (summary)
**R1** flight model, chase cam, fires, water jet, HUD. **R2** dusk art direction, real textures,
instanced traffic. **R3** minimap, burning cars, winch rescues, gas cylinders, fire spread.
**R4** jet rebuilt, results screen, bonus objectives, FIRE SURGES. **R5** balance + water
economy, autopilot harness. **R6-R7** blaze billboards, lighting/fog pass, PLUME card.
**R8** building COLLAPSE, WATER TENDER, EMBER STORMS, mission cards. **R9-R10** polish, balance
rebuilt (the game had been UNWINNABLE), colour grade, results card. **R11** jet as droplets,
fires resized, soak bar / minimap contrast fixed. **R12** street skirt, real facades, ambient
cut, lit smoke, sun dropped for raking shadows. **R13** HELI-TACK BUCKET DROP, SMOKE BANKS,
missions 14-15, CLEAN SWEEP bonus, camera pulled back.

## Round 14 (this round) — focus: FUN, DEPTH, READABILITY

### The 10 worst problems, as seen on screen
1. **A blown-out WHITE GOLF BALL hung in the sky** of every dusk frame — the sky shader's sun
   core was `pow(sd,220)*1.15`, i.e. above the 0.85 bloom threshold, so bloom turned it into a
   featureless white sphere.
2. **The city floor was a black void at night** (and flat brown mud at dusk). Half of every
   night frame was nothing but lamp speckles, so the towers read as lit boxes over a hole.
3. **The rescue beacon was an opaque cyan slab.** A flat MeshBasicMaterial cylinder at a
   constant 0.16 over 26 m sliced the whole skyline in half in every rescue mission.
4. **The water jet — the core verb — was invisible past ~20 m.** 0.4 m droplets are 2 px at
   fighting distance and the sheet was clamped to 0.20 alpha, so all you saw was a thin white
   core line: a laser, not water.
5. **Fires made no smoke near the player.** The plume card faded IN over 42-105 m and switched
   off under 30 m (backwards), and the particle puffs died in 3.4 s without leaving the roof.
6. **The searchlight was a solid khaki wedge** stapled under the heli at night — a constant
   opacity cone, the ugliest object in the last four night missions.
7. **Pop-ups and the flight brief covered the fire.** BUCKET DROP! / SPLASH! / FIRE OUT! stacked
   in one dead-centre column over the heli, and the 3-5 line hint card sat exactly on the blaze.
8. **The combo multiplier was invisible.** The biggest score lever in the game was a line of
   11 px text; nothing showed the window closing, so chaining was not a decision.
9. **No unlockables, nothing to grind for.** Stars were the only reward and after 3-star you
   had no reason to replay a mission.
10. **Markers told you distance, not order.** On a 7x6 map with 11 blazes, three diamonds and
    "85m" gave no route — you flew aimlessly between them.

### What I changed
- **SUN FIX** — core dropped to `pow(sd,300)*0.40` and warmed toward orange, so the disc sits
  under the bloom threshold and the width comes from the halo. No more white ball.
- **NIGHT GROUND** — the asphalt now carries its own sodium bounce (emissive from the road
  texture, `0.05+night*0.34`), the far plane was lifted to match (no more "island" seam) and
  the lamp pools are wider and stronger. A night city finally reads as streets and blocks.
- **RESCUE BEACON** rebuilt as a soft vertical gradient shader at 0.62 width and half height;
  the pulse now drives the uniform, not an unused `.opacity`.
- **WATER JET** — 14 small drops became 9 big ones (0.95-1.5 m) plus a 5-drop mid-air break-up
  burst; the sheet clamp went 0.20 -> 0.34. The column now reads as a cascade from across the map.
- **SMOKE COLUMNS** — plume visible from 16 m and stronger at every range; particle puffs live
  6.4-9.6 s with more lift, so a blaze throws a real leaning column.
- **SEARCHLIGHT** is now a gradient cone (bright at the lamp, gone before the ground).
- **HUD** — pop-ups pushed out of the centre 340 px; the brief is a 4-line card top-left above
  the tac map with ONE mission line instead of up to five; the combo is a draining FUSE BAR
  under the score.
- **UNLOCKS** — 4 liveries (FIRE HAWK / NIGHTHAWK / GOLDEN HAWK / COASTGUARD) at 12/27/40
  stars, picked on the mission-select screen, applied live to the airframe, announced on the
  results card with a jingle.
- **ROUTE NUMBERS** — the three nearest blazes are labelled `1 · 85m`, `2 · 72m`, `3 · 107m`.
- **DIFFICULTY** — missions 1-5 clocks cut 10-13% (96/101/109/119/130 s). Measured with the
  autopilot: mission 3 used to be cleared with HALF the clock left and no losses.

### Still weak (start the next round here)
- **The jet is now a beaded rope of blobs up close.** It reads as water from a distance but at
  10-15 m the individual droplets are visible as separate balls. It wants size-by-speed
  (streaks near the nozzle, blobs lower down).
- **Missions 2-13 have still never been flown by a human.** Verified this round with the
  autopilot only: m3 wins with ~50% of the clock left, m13 with 32 s left and 1 life lost. The
  autopilot is a perfect player, so the real curve is probably still easy for the first half.
- **Smoke banks are still only a vision penalty** — no hidden blaze inside, no heat spike, no
  reward for working blind.
- **The bucket dump is still rings + droplets**, not a real load of water leaving the belly.
- **No heat shimmer, no rain-on-glass, no music.** The lose screen still lists numbers instead
  of showing the city you failed to save.
- **The city floor is readable now but still flat** — no kerb-level detail between the towers,
  so at low altitude the streets are a smooth plane.
- **Liveries are colour swaps only.** A tail number, a decal or a different rotor blur would
  make the unlock feel earned.
