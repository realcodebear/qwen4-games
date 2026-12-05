# Neon Drift - iteration notes

## Round 27 - focus: VISUAL QUALITY AND ART DIRECTION.
   The car had to stop being a blue slab and the world had to stop being
   black nothing with neon lines drawn on it.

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
  cut to a crash barrier, spawning rewritten (hazard is the beat), menu
  compaction.
* **R25-R26** - measured playability: launch speed down, reaction-time spawn
  gaps, warm-up shortened, threat strip prints metres, car pull-back, tail
  rebuilt as one light bar, HUD chips de-duplicated.

### The 10 worst problems SEEN THIS round (shot.mjs, 12 screenshots)

1. **THE CAR WAS A FLAT BLUE SLAB.** Twelve rounds of notes, and the hull was
   still one mid-blue value (0x39439e) lit by four roughly-equal lights
   (top 2.5, key 1.85, rim 1.95, back 0.38) with envMapIntensity 2.3. Every
   facet landed in the same band, so the car was the brightest, flattest mass
   in the frame and every trim light on it was invisible.
2. **THE WORLD WAS A BLACK VOID.** The off-road grid plane was multiplied by
   `(0.035 + near*0.135)` with `near = exp(-dist*0.0026)`, i.e. alpha 0.04-0.17.
   Beside the carriageway there was literally nothing - no floor, no depth, no
   horizon. The highway read as a ribbon floating in space.
3. **THE GLASSHOUSE WAS A SLIT.** Canopy 0.60 m wide on a 1.92 m car, so from
   the chase camera there was no cockpit at all - just blue deck.
4. **THE AVIATION BEACONS WERE PINK SQUARES.** 1 m instanced CUBES with a hard
   edge, additive, scattered over the skyline. They read as dead pixels /
   debug artifacts in every screenshot, menu included.
5. **ORBS WERE CYAN COTTON BALLS.** The only hard-edged part of an orb was a
   0.44 m rock inside a 1.0 m soft halo, so a line of five orbs was five
   blurry smudges with no point to lock onto.
6. **THE MENU HERO CAR WAS A PLAN VIEW.** Menu craned the lens +1.05 m and
   pulled back 3.4 m, so the attract shot showed the DECK of the car from
   above-behind - the least flattering angle that exists - with the car
   half-hidden behind the panel edge.
7. **THE TARMAC WAS PURE BLACK BETWEEN THE LINES.** The grade's black-point
   crush (R22) plus a 0.050/0.030/0.130 base left no road surface at all, so
   obstacles had nothing to sit against and the bottom half of the frame was
   dead.
8. **THE LIGHT RIG HAD NO COLOUR DIRECTION.** Violet key, cyan rim, white top,
   cool back, cool fill, pink kick - six lights, all similar, so nothing on
   the car was ever lit by a colour you could name.
9. **THE FRAME HAD NO HORIZON.** Sky, city and road all met in a hard black
   band; the only thing separating them was the sun disc.
10. **NO FPS MEASUREMENT, AND THE LATE SECTORS ARE STILL UNPLAYED.** Sector 19,
    the spike rake and touch have not been checked since R21.

### What changed

**THE CAR IS DARK PAINT WITH HOT TRIM (1, 3, 8).**
* Light rig: the four equal lights became a two-colour key/rim - hot magenta
  key 2.30 raking the left flank, cyan rim 2.15 on the right - with the white
  top light down 2.5 -> 1.25, the back light 0.38 -> 0.20 and the fill/kick
  cut. Value now comes from colour, not from six lights averaging out.
* Hull 0x39439e -> **0x1a1f66**, metalness 0.12 -> 0.42, roughness 0.20 ->
  0.17, envMapIntensity 2.3 -> 1.9, emissive 0.18 -> 0.14. Dark, glossy,
  saturated: the synthwave read.
* Deck plate 0x121634 -> **0x333c96** (MID) and the fender flares
  0x39407e -> **0x4b56c4**, so the top of the car is now lighter than the
  flanks - the three-value read (light deck / dark side / hot trim) that makes
  a car read from behind.
* Silhouette rim 0.42 -> 0.55 and the four design lines 0.55 -> 0.85, so the
  outline is a drawn edge instead of a suggestion.
* Canopy rebuilt: 0.60 m -> **0.88 m** wide, lower and longer, with a real
  windscreen rake; the frame line went 0.34 -> 0.70 and the glass emissive
  down. There is now a cockpit.

**THE WORLD HAS A FLOOR (2).** The grid plane's distance falloff is
`0.30 + 0.70*exp(-d*0.0011)` instead of `exp(-d*0.0026)` and its alpha is
`(0.52 + near*0.56)` instead of `(0.035 + near*0.135)`. Tuned by eye at three
brightnesses: at 1.2 it was a purple carpet stealing attention from the road,
at 0.04 it was invisible, ~0.55 puts the plain under the carriageway.

**BEACONS ARE LIGHTS NOW (4).** Cube -> icosahedron with the GLOW map, additive,
0.9 opacity. Soft balls on the skyline instead of pink squares.

**ORBS HAVE A PIN CORE (5).** Added a white-hot 0.17 m core inside the jewel
and tightened the halo, so every orb has a point you can hit at 80 m.

**MENU HERO CAR (6).** Crane 1.05 -> 0.72 m, pull-back 3.4 -> 2.8 m. It is a
three-quarter chase pose now - tail, wing and canopy frame are visible
instead of a bare deck.

### Verified
Zero console errors on: `#all` menu, launch, lane change left/right, jump,
boost, pause panel, forced death + game-over panel, and return. 12 new
screenshots read (menu, sector 1 at 26/88/161 m, sector 15 at 218 m, pause,
game over).

### Still weak - start here next round

* **THE RIGHT-HAND SIDE OF THE FRAME IS STILL A VOID.** The road curves, so on
  most frames the levee hides the plain on one side and the grid only shows on
  the other. The fix is a second, closer ground band (or a wider grid near the
  road) so both shoulders always have a floor.
* **THE ROAD SURFACE IS STILL NEARLY BLACK (7).** The grade's black-point crush
  was not touched this round. A small lift to the tarmac base plus a stronger
  mirrored-sun column would give obstacles something to sit against.
* **NO HORIZON GLOW (9).** The sky/city/road seam is still a hard black band.
  A cheap additive gradient band just above the horizon line would fix it.
* **THE CAR IS STILL NOT A REAL CAR.** It is better, but from the chase camera
  it is still a wedge with bars on it. It needs a nose that is visible in the
  mirrors of the light trails and a wheel-arch/pod silhouette that reads at
  8 m - a geometry pass, not a material pass.
* **THE MENU CAR STILL SITS OVER THE RIGHT LEVEE**, half behind the panel, and
  the panel still covers 60% of the frame.
* **THE POP PLATES RENDER GREY** when they fade ("SWERVE - OR JUMP IT" reads as
  a grey smudge again, exactly the R26 complaint) - the currentColour glow is
  eaten by the animation's opacity ramp.
* **BALANCE IS STILL ONLY PROVEN BY A DUMB BOT.** No difficulty option, no
  practice mode; sectors 18/19, the spike rake and touch are unplayed.
* **NO FPS MEASUREMENT** on a sector-19 road with 120+ live entities.
