# Neon Drift - iteration notes

## Round 12 - art direction pass: the car finally reads, and the world stops being pink mush

Focus: lighting, materials, colour, composition. Nothing placeholder-looking.

### Older rounds, condensed
* **R5-R9** - the long fight with the hero car. Nine rounds of light and
  material tuning on a rounded 10-point loft: it could never read as a shape
  because a soft ring has no corners. Fixed the inverted winding, killed the
  EdgesGeometry wireframe, removed the fat rim shells. Also: rebuilt the
  engine trails (strip -> instanced quads -> real ribbon), rebalanced the
  5-light rig into a 3-point setup, added sector palettes, badges, combo,
  shield/overdrive pickups, phase walls, ramps, head-on traffic, drones.
* **R10** - rebuilt the car as an angular 12-point wedge (flat belly, hard
  chine, flat deck), deleted ~20 lump-like box parts, added a rear wing and
  canards. Fixed the boost grade wash (+vec3(.02,.26,.40) -> a tight edge
  lift), the FOV kick that shrank the car, streaks crossing the skyline, the
  white tail smear and the invisible canopy.

### The 10 worst problems at the start of R12 (18 screenshots)

1. **THE CAR WAS A PINK SLAB.** Not a metaphor - literally. The env map had a
   hot magenta horizon band at v .53; a low chase camera reflects the horizon
   off every upward-facing panel, so the deck, the haunches and the tail were
   painted flat hot pink. Six rounds of "the car is pink clay" were this one
   texture stop.
2. **THE CAMERA LOOKED DOWN ON THE CAR.** At 2.34 m over a 0.41 m tall car you
   saw only the deck - a featureless plane. The car had no silhouette to read.
3. **THE CAR WAS TOO FLAT AND TOO LONG.** 6.4 m long x 1.94 wide x 0.71 tall.
   A 9:1 length-to-height ratio is a floor mat, not a car.
4. **NO TOP LIGHT.** The chase camera only ever sees the deck and the tail and
   there was no light coming from above, so both were a single flat value.
5. **THE DECK HAD NO VALUE BREAK** (open since R10) - one huge dark plane.
6. **THE TAIL WAS THREE DETACHED DASHES** at different heights on a black
   panel. Read as broken indicators, not a light bar.
7. **THE WING STRUTS WERE A GOAL MOUTH.** Two posts inboard at +-0.48 with a
   thin wire blade above them.
8. **THE ROAD WAS FLAT PAINT** (open since R9) - one purple value, no wet
   reflection, so the neon lines had nothing to sit on.
9. **A LONE "L" IN THE BOTTOM-LEFT CORNER.** The four HUD corner brackets were
   half-hidden behind the score/velocity panels; only the bottom-left one was
   ever visible, and it looked exactly like a debug artifact.
10. **THE SUN COLUMN TURNED THE ROAD RED.** A first attempt at a wet-sun
    reflection used a wide Gaussian at 0.085 - five times the blue channel of
    the tarmac. The carriageway became a red carpet.

### What changed

**CAR (1-7).** Proportions rewritten: 5.06 m long, 1.96 wide, **0.81 tall**
(deck 0.49 vs 0.41) - a real car height. New ring section with a tumblehome
(deck attaches at 0.80 w, not 0.985). **New two-tone paint**: `plateMat`
(light periwinkle 0xa9b4f5) deck plate + shoulder blisters over a mid-slate
hull (0x6b78cc), so the top of the car has structure without relying on the
neon chine lines. Tail rebuilt as **one full-width cyan bar over one magenta
bar** on a lighter recessed panel. Wing: blade 1.58 x 0.50 chord, struts moved
out to the blade ENDS at +-0.66, magenta endplate edges. Canopy raised and
widened so it clears the wing line.

**LIGHT + ENV (1, 4).** Env map horizon band moved DOWN under the horizon and
made cool/narrow; a bright cool softbox strip added at the top where the deck
actually reflects. Pink kick light 0.55 -> 0.30, back light 0.42 -> 0.30,
hemisphere 0.30 -> 0.22, cyan rim up to 1.95, and a new **`topLight`**
(0xcfe8ff, 1.85) straight down from behind-above.

**CAMERA (2).** `CAM_Z` 7.55 -> 8.05, eye height 2.34 -> **3.20**, look target
lowered. It is now a proper hang-on view: you see the deck, the canopy, the
wing and 90 m of road.

**ROAD (8, 10).** Wet-asphalt terms added but kept dim so the lane lines stay
the brightest thing on the surface: a mirrored sun column (narrow, 0.03-0.06),
cool vertical smears under every lane divider, and a slow horizontal wet
shimmer. Base tarmac raised slightly and shifted cooler.

**HUD (9).** The four corner brackets are now a full-width **canopy frame**: a
magenta hairline at the top edge and a cyan one at the bottom, both fading out
at the sides. Banner moved from 21% to 27% so it stops colliding with the
threat strip.

**MENU.** Attract camera pull-back 6.4 -> 4.6 and the sideways slide -3.3 ->
-1.7. The hero car is now fully in frame under the panel instead of being
cropped by the bottom-right corner (open since R7).

**SPEED STREAKS.** The R10 camera change had pushed the whole annulus out of
frame - boost had *no* streaks. Moved inboard (6.2-12) and up, longer.

**TRAILS.** Width 0.15 -> 0.085, growth 0.30 -> 0.16, brightness 1.85 -> 1.25,
anchored at +-0.54 (the actual exhausts) instead of +-0.28, so they stopped
being two laser tripwires wider than the car.

### Verified
Zero console errors on: menu, launch, lane change left/right, jump, boost at
144 km/h, 160 m of sector 1, and 18 screenshots across the round.

### Still weak - start here next round

* **THE CAR IS READABLE BUT STILL BOXY.** The tail is a flat slab and the nose
  is never seen. It needs a tapered tail (the blunt tail plants in frame but
  kills the silhouette) and the nose/splitter should be visible in the menu
  three-quarter view.
* **The wing endplates are chunky blocks** at speed; they want to be thinner.
* **THE OFF-ROAD GRID IS STILL BRIGHTER THAN THE ROAD** on the left, so the
  eye goes to the wrong place. The grid should be a dark backing with the
  road clearly the brightest band.
* **Floating lamp heads.** The pole mesh is too thin to see, so the cyan lamp
  bars appear to hover over the grid with nothing under them (open since R9).
* **A dark teal triangle sits directly in front of the sun** (the mid ridge
  layer) and reads as a rendering glitch rather than a mountain.
* **Boost is still undercooked**: the streaks are back but there is no tunnel,
  no chromatic pulse and no ground blur at the frame edges.
* **The road still has no barriers.** The carriageway just ends in a bright
  magenta line and then grid. Guard rails or a light wall would frame it.
* **Sectors 6-8 still look alike** - the palettes differ but the geometry
  doesn't, so "Blackout" is not visually distinct enough.
* **Orbs are still worth too little** relative to distance at high combo (R9).
* **The test autopilot is weak** on sectors 7/10 - still the verification
  bottleneck.
