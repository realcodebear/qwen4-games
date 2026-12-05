# Neon Drift - iteration notes

## Round 10 - full playthrough polish, and the car is finally a car

Focus: menu -> play -> lose/win -> restart, zero console errors, steady 60 fps,
every rough edge. Biggest change: **the hero car was rebuilt from scratch.**

### The 10 worst problems seen (11 screenshots)

1. **THE CAR WAS STILL A BLOB** (open since R5). Nine rounds of light and
   material tuning could not fix a shape with no corners: a rounded 10-point
   loft gives a smooth gradient under any light, so it read as pink clay.
2. **~20 small box parts on the hull** (haunches, vents, a deck scoop, a centre
   spine, two fins). None read as detail from the chase camera; together they
   were the lumps.
3. **The fat rim shells.** `carRim` at scale 1.055/1.12 on a 0.5 m tall hull is
   a 6 cm dark halo all the way round - it dissolved the silhouette.
4. **BOOST WAS A COLOUR BUG.** The grade lift was `+vec3(.02,.26,.40)` from
   r 0.28 plus a 0.85-opacity cyan CSS vignette: the entire frame went flat
   teal. The single biggest juice moment looked broken.
5. **BOOST SHRANK THE CAR.** +22 deg FOV and +2.0 m of pull-back together made
   the hero asset a pebble exactly when you wanted to see it.
6. **SPEED STREAKS STILL CROSSED THE SKYLINE.** At lens height they drew long
   wires across the towers (the R9 "fix" only shortened them).
7. **THE TAIL BLOOMED INTO A WHITE SMEAR.** Flames + plume + tail bar were
   bright enough that bloom erased every bit of tail detail.
8. **THE CANOPY WAS INVISIBLE.** At emissive 0.55 on a dark deck the cockpit
   read as nothing; the top of the car was one flat shape.
9. **MENU CROPPED THE HERO CAR** (open since R7) - half of it below the bottom
   edge, bottom-right.
10. **SECTOR 1 STILL OPENS EMPTY.** 160 m in, nothing on screen but one gate
    200 m out and no orbs. First 10 seconds have nothing to steer for.

### What changed

**CAR REBUILD (1, 2, 3).** New angular 12-point cross-section: flat belly, a
hard chine at the widest point, a chamfer up to a genuinely flat deck - so
`flatShading` produces real facets. Sections are LONGER (6.0 m), WIDER (1.94 m)
and much FLATTER (deck top 0.41 vs the old 0.56), with a BLUNT tail (w 0.80,
was 0.58) so the rear plants in frame. All ~20 box parts deleted. Added what
actually reads from behind: a **rear wing** (blade + two struts + two
endplates with magenta top edges) and two low **canards** at the nose. Rim
shells tightened to 1.030/1.052. Result: the car reads as a low wedge with a
cockpit and a wing instead of a loaf.

**BOOST REBUILT (4, 5, 6, 7).** Grade lift down to `+vec3(.010,.13,.24)` from
r 0.46, uBoost 0.85 -> 0.42, CSS vignette 0.85 -> 0.50 with its hole widened
to 52%. FOV kick 22 -> 12 deg, camera pull-back 2.0 -> 0.85 m. Streaks moved
outboard (|x| 7-14) and DOWN to road level, boost length multiplier 2.1 -> 1.7.
Flame/plume/tail-bar opacity roughly halved. A boost now reads as speed beside
the car with the car still legible.

**CANOPY (8).** `emissive 0x35b4ee` at 0.80 and a brighter cockpit glow quad -
it is now the brightest thing on the hull, which is what makes the top of the
car read.

**MENU FRAMING (9).** Menu camera pulls back 6.4 m instead of 4.6 and rises
1.05 m, and the sideways slide is -3.3 instead of -4.2.

### Verified
Zero console errors on: menu, launch, lane change, jump, boost, sector 1 to
160 m, autopilot run, sector 10 (gate chain + orb line), pause, forced death,
game-over panel, Space-restart, forced win + "Sector Cleared" panel with
badges and New Record.

### Still weak - start here next round

* **SECTOR 1 OPENS EMPTY (10).** Still the biggest gameplay problem. The first
  150 m of every sector should already have something in it; verify with a
  screenshot at travel 60 m, not 300 m.
* **The car is better but not beautiful.** The deck is a large flat dark plane;
  it needs a value break (a lighter deck plate or a stronger top light) so the
  shoulder line reads without relying on the neon chine lines.
* **The rear wing is thin** - at speed it is a wire. It wants more chord.
* **Menu still crowds the car** into the bottom-right corner; a proper attract
  camera (car centred lower-left, panel nudged up) would be better.
* **The road is still a flat slab** and is not palette-driven (open since R9).
* **Threat strip tells you WHERE, not WHAT** (open since R9).
* **No screen-space warning** for head-on traffic or a drone lock (R9).
* **The test autopilot is weak** on sectors 7/10 - still the main verification
  bottleneck.
* **Difficulty 6-8 is still a blur** of "the same nine threats, faster" (R9).
* **Orbs are worth too little** relative to distance at high combo (R9).
