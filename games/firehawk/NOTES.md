# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank -> chain blazes for a combo -> beat your bonus objectives.

## Structure
11 missions + an ENDLESS mode (level-select cards with stars, best score, 3 stars +
localStorage, `#all` unlocks, the endless card is always open) + a **WATCH AUTOPILOT** demo
(menu button, or `#bot`; any key hands the stick back). Start -> select -> play -> win/lose
panel with rank. ESC pause, R restart, M mute.

## Rounds 1-5 (summary)
- **R1** flight model + chase camera rewritten; fires, rooftop collision, water jet + reticle,
  street furniture, HUD. **R2** art direction: nested flames, horizon-locked camera, dusk
  palette, real asphalt/facade/roof textures, instanced traffic, richer HUD.
- **R3** killed the black-frame bloom bug, shared window layout for albedo + emissive, outskirts,
  silhouette variety, tactical minimap, burning cars, winch rescues, gas cylinders, fire spread,
  hull damage, 3 missions + ENDLESS. **R4** water jet rebuilt (fresnel body + foam + bending
  hose), flames de-additived, results screen with rank/stars/stat table, bonus objectives,
  marker de-stacking, FIRE SURGES.
- **R5** balance pass (more fires, shorter clocks, stars need the city not just the clock),
  fires 25% bigger, wobble on the flame tube, water economy (13/s drain vs 6.2/s regen),
  facade tints, softer sun, autopilot as a test harness + HUD chip.

## Round 6 (this round) — focus: bugs, camera, game feel
### The 10 worst problems found by playing it (screenshots of every stage)
1. **THE BLAZE WAS AN ORANGE TRAFFIC CONE.** A 20 m wide, 20 m tall solid cone on a 14 m roof.
   It was the single biggest thing on screen and it read as a prop, not fire.
2. **GIANT WHITE BALLOONS OVER THE CITY.** Point sprites grow as 1/distance, so any steam or
   smoke puff that drifted near the lens became a 130 px opaque white ball. Present in every
   round since R3 and nobody had found the cause.
3. **THE CAMERA REFRAME DID NOTHING.** `heliNdc()` solved the shot into `tmpB`… and three lines
   later `tmpB` was overwritten by the real look-at target. The whole R5 "fix" was discarded
   every frame, so the helicopter still slid under the water bar and off the bottom edge.
4. **HINT BAR AND SOPRING METER ON THE SAME PIXELS** (bottom 118 / 112) — two lines of unreadable
   overlapping text. R5 claimed this was fixed; it was not.
5. **THE CITY WAS ONE FLAT GREY SLAB.** The asphalt had `emissiveIntensity 0.34+` of a blue-grey
   light over the whole map, so roads, kerbs and rooftops all rendered the same mid grey.
6. **THE MENU WAS A MUDDY TOP-DOWN GRID.** The camera orbited 100 m out at 46 m height looking
   down at an empty intersection; the helicopter was hidden behind the title and no fire was
   in shot. Three paragraphs of text over mud.
7. **THE ADDITIVE CORE CONE WAS A WHITE HEADLIGHT.** `coreGeo` was a 1.5 m / 4.4 m cone and the
   code then scaled it by metre values, giving a 7 m x 16 m additive cone that bloomed to white.
8. **THE WATER JET WAS A SOLID WHITE PLASTIC FUNNEL.** 3.1 m wide at the bottom and 45% mixed to
   white by the fresnel term.
9. **SCORE POP-UPS DREW ON TOP OF THE RESULTS PANEL** ("ALL CLEAR!", "COMBO x5 +240" sat on the
   stat table) — a regression from the lighter menu backdrop.
10. **The drop-line aim aid was a hard white streak** straight through every rooftop.

### What I changed
- **Blazes rebuilt as camera-facing billboards.** Two cards (a dark smoke silhouette behind, a
  torn flame in front) with a four-octave rising-noise mask and a teardrop profile, plus a
  small additive core. Sized **in metres** (7-13 m wide, 9-20 m tall at full heat) so a blaze
  can never be wider than the roof it burns on, and it reads the same from any angle. They lean
  downwind. This is the biggest visual change in the game.
- **Particle shader hardened**: `gl_PointSize` clamped to 96 px and alpha faded inside 15 m of
  the lens. Kills the white balloons for good, in every pool.
- **Camera reframe actually applied now** (`camLook`), 7 iterations, tighter safe box
  (±0.55 x, -0.34/+0.42 y) and a 34 m minimum standoff. FOV is updated **before** the reframe so
  it solves the lens it is about to render with. The helicopter now stays on screen.
- **City contrast**: ground emissive 0.34 -> 0.10 (and the base colour darkened), kerbs
  brightened to warm concrete, parks desaturated. Roads are dark, buildings are lit.
- **Menu is now an attract shot**: the camera slowly sways around one burning tower, framed off
  to the right so the title never sits on the flame, with the Firehawk hovering in the heat.
  The hero blaze is driven by hand (the menu does not run `update()`), emitting real flame and
  smoke particles. `.screen` is a radial gradient instead of a flat 72% blackout.
- **Water jet**: 33% thinner, deep-blue body, white cut from 45% to ~25%, smaller mist fan.
- **HUD**: hint bar to bottom 158 px, SOPRING meter to 96 px — no more collision.
- **Pop-ups cleared** on level end / restart; the results panel is clean.
- **Drop line** opacity 0.20/0.50 -> 0.055/0.26.

### Still weak (start the next round here)
- **The flame card still has a slightly conical base** when the heat is low. It reads as fire,
  but the roots could use a second, wider, darker card and more horizontal tear.
- **No moving traffic.** Every car in the city is parked. This was flagged in R4 and R5 and is
  still not done — the streets are the emptiest thing left.
- **Smoke columns are weak.** The dark cards read against the sky but a blaze 100 m away has
  almost no plume, so distant fires are hard to grade at a glance.
- **Marker stacking** on the left/right screen edge still piles up 4-5 tags at the same x on
  the big missions. They de-stack vertically but the column is ugly.
- **`#alert` (TANK LOW) sits at 50%/50%**, exactly where the pop-ups land.
- **Street level is still dead** otherwise: civilians only on roofs, wrecks static, no wet sheen
  or visibility loss in rain.
- **Difficulty is still only measured with the autopilot**, which is a perfect pilot. Mission 6-8
  and the endless wave ramp are guesses.
- **No music.** Beds and stingers only.
- **No camera occlusion handling** for setbacks: the camera rises over a roof but can still clip
  a setback box at low altitude.
