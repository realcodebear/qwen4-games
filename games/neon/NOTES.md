# Neon Drift - iteration notes

## Round 17 - focus: VISUAL QUALITY / ART DIRECTION (sun, horizon depth, the car, HUD)

### Older rounds, condensed
* **R5-R9** - nine rounds on the hero car (finally an angular 12-point wedge).
  Engine trails as ribbons, 3-point light rig, sector palettes, badges, combo,
  shield/overdrive pickups, phase walls, ramps, head-on traffic, drones, the
  lane threat strip, touch controls, near-miss chains, an FPS guard.
* **R10** - rebuilt the car as an angular wedge, deleted ~20 box parts, added a
  rear wing and canards, fixed the boost grade wash and the FOV kick.
* **R12** - art direction: killed the hot-pink env-map horizon, raised the chase
  camera, two-tone deck, one-piece tail light bar, wet-asphalt road, canopy.
* **R13** - the sweeper, the tractor beam, the interceptor (state machine,
  slipstream, pursuit rail), guard rails, two new sectors.
* **R14** - pacing, NITRO PADS, CHECKPOINTS, reactive music, tamer bloom.
* **R15** - the hazard "giant chevrons over the skyline" bug fixed, tail pinch,
  a wreck camera, a pause exit.
* **R16** - car readability (neon rim shell, deck spine + haunches, integrated
  duck-tail wing, a heavy tail graphic), camera lowered to canopy height,
  lane-dash payload, a filled first 10 s, the wreck stays on screen.

### The 10 worst problems at the start of R17

1. **THE SUN WAS CLIP ART.** A flat yellow-to-orange gradient disc with dark
   hairlines on it, a hard red halo circle and no core. The single biggest
   object in the frame and the least finished thing in the game.
2. **A BLACK PYRAMID SAT ON THE SUN.** Two of the four ridge ranges are 2-4 km
   wide and centred, so a near-black triangle covered the middle of the disc.
   Nine rounds of notes called this "a glitch".
3. **THE HORIZON HAD NO BACK WALL.** Beyond ~200 m the frame was empty sky, so
   the modelled towers stood like cardboard cut-outs next to the road.
4. **THE CAR HAD NO WHEELS.** Nine rounds of hull tuning could not fix a shape
   with four smooth corners and no stance: from behind it was a loaf.
5. **THE CAR WAS A GLOWING BATHTUB.** The 5 cm cyan rim at 0.80 opacity plus
   bloom smeared into a halo that swallowed every panel of bodywork.
6. **THE TAIL WAS ONE BRIGHT RECTANGLE.** An 11 cm full-width cyan bar was the
   brightest thing on screen; the car read as "a light with a car around it".
7. **THE TOP OF THE CAR WAS A DARK LUMP.** The wing blade was pure `darkMat`,
   the deck spine was the same value as the haunches and the canopy was a black
   hole, so there was no value structure anywhere above the chines.
8. **THE BODYWORK WAS DARKER THAN THE ROAD.** Hull 0x7d8ae0 at 0.5 emissive on
   a lit purple tarmac: the car was a hole with lights on it.
9. **POPS LANDED ON THE HORIZON.** `#pops` sits at 45 % of the screen height,
   which is exactly the skyline, so every "COMBO x4" was an unreadable smear.
10. **TWO DEBUG-LOOKING HUD RECTANGLES.** The lane threat strip's idle lanes
    were flat grey boxes, and the control hint + sound toggle were plain grey
    boxes with a 1 px border - the only parts of the HUD not in the design.

### What changed

**THE HORIZON IS NOW ONE IMAGE (1, 2, 3).**
* `sunMat` rewritten: three stops (deep base -> orange -> hot crown), a bright
  inner core, a hot base glow, a rim, and scanline gaps that WIDEN as they fall
  so the bottom of the disc dissolves. Scaled back 0.86 so bloom keeps the
  stripes readable in the pale sectors (R17c - the first version blew Redline
  out to a white blob).
* `ridgeMesh` now dips every range into a valley on the centre line, so the sun
  sets INTO a pass and the road runs up it. The black pyramid is gone.
* NEW `skylineTex()` + two horizon bands: a far haze row and a nearer, brighter
  row that parallax-drift at 0.16 % and 0.34 % of road speed. R17b: the first
  attempt parked them BEHIND the ridges (invisible) and used black tower bodies
  with additive blending (invisible), which left a field of floating window
  dots - they are now soft purple masses with a hot base line, in FRONT of the
  ranges, on the far plain.

**THE CAR READS AS A CAR (4, 5, 6, 7, 8).**
* NEW hover pods: four dark outboard pods with fender flares, a hot cyan
  under-thruster slot and a ground halo each. The silhouette finally has four
  corners and a stance.
* The rim shell is 1.4 cm at 0.42 opacity (was 5 cm at 0.80): a drawn edge
  instead of a bloom halo. The dark outer shell came in with it.
* The tail bar is split into two 0.50 m banks with a dark gap.
* Hull lifted to 0x9aa6f2, roughness 0.28, env 1.5 - painted metal, not a hole.
* The deck spine is now a DARK gloss channel (0x252c60) between light haunches:
  light / dark / light is the three-value read that makes a top read.
* The wing blade is bodywork (hullMat) instead of `darkMat`; the canopy glass
  emissive went 0.22 -> 0.55 so the cockpit is not a void.

**HUD (9, 10).** Pops moved to 31 % (the empty sky band). Threat strip idle
lanes are dark slots with a cyan hairline and lit lane numbers. The control
hint and the sound toggle are chamfered neon plates with a hover state.

### Verified
Zero console errors on: the menu, launch, 12 s of autopilot in sector 1, sector 5
(Redline, the pale palette that broke the sun), lane change, boost, a forced
crash and its panel, and the game-over panel.

### Still weak - start here next round

* **THE CAR IS STILL NOT GOOD ENOUGH.** It has pods, a stance and value breaks
  now, but the canopy is a dark shape and the wing still reads as a bar sitting
  on the deck. The hull cross-section is still a soft 12-gon; it needs a real
  flat top, a waist and hard fender lines. Do NOT add more small parts.
* **THE ROAD IS STILL FLAT.** It has a wet-sheen shader but nothing REFLECTS:
  no mirrored rails, no car reflection, no sun column you can see. A real
  reflection pass (or a mirrored duplicate of the neon rails under the road)
  is the biggest remaining art win.
* **THE CITY BANDS ARE SUBTLE TO THE POINT OF BEING OPTIONAL.** They work at
  1280x720 but barely read; they need more contrast against the sky, and they
  do not react to the sector palette at all (hard-coded violet).
* **THE OFF-ROAD GRID STILL ENDS ABRUPTLY** at the guard rail on the left in
  some frames, and the floating lamp heads still float (open since R9).
* **SPEEDOMETER LIES** (`G.speed * 3.1` reads ~100 km/h for what looks like
  250 km/h) - open since R16.
* **THE LANE THREAT STRIP STILL HAS NO DISTANCE.** It colours blocked lanes but
  never says how far away they are.
* **THE INTERCEPTOR IS STILL INVISIBLE FROM BEHIND** and only in one sector;
  slipstream is still invisible (open since R13).
* **CHECKPOINTS STILL HAVE NO STAKES**; star awards are still too easy in
  sector 1; no new hazard since R13.
