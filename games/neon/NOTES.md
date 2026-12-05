# Neon Drift - iteration notes

## Round 22 - focus: art direction (lighting, colour, materials, HUD)

### Older rounds, condensed
* **R5-R9** - hero car rebuild, engine trails, sector palettes, combo, shield /
  overdrive / magnet pickups, near-miss chains, the lane threat strip, touch.
* **R10-R14** - car proportions, two-tone deck, tail light bar, wet asphalt,
  the sweeper, tractor beam, interceptor, nitro pads, checkpoints, reactive
  music, tamer bloom.
* **R15-R17** - hazard chevron bug, wreck camera, the sun, ridge + two city
  bands, hover pods, HUD plates.
* **R18** - seeker mines, plasma sentries + lances, three sectors, the
  featured-threat system, threat-strip range bars.
* **R19-R20** - the heat economy, live objective chips, boost VFX as screen
  spokes, hazards de-bloomed, objectives actually tick, hazard density every
  62 m, `#auto`/`#gates`/`#boost`/`#heat` review flags.
* **R21** - the camera snaps on launch, the hull got a value, the speed curve
  became monotonic, the lens commits to a lane change, the gate warn stripe
  stopped flooding the frame, pops moved off the sun, the threat strip grew,
  the menu hero car came back, `window.DBG` finally exists.

### The 10 worst problems found this round (from screenshots, not guesses)

1. **THE FRAME WAS A PURPLE WASH.** Every surface sat between 0.25 and 0.55.
   There was no black anywhere in the game, so no neon had anything to sit
   against - the whole image read as a flat mid-value violet photo.
2. **PARTICLES WERE LENS BOKEH.** Points were capped at 42 px with a soft
   radial sprite; bloom turned every burst into giant out-of-focus discs
   drifting across the sky. The crash in particular looked like a dirty lens.
3. **THE CAR THREW NO LIGHT ONTO THE ROAD** (open since R12). The underglow and
   tail pools were horizontal quads 7 cm above the tarmac, which at a grazing
   chase angle projects to a sub-pixel sliver. The headlight plane was at
   0.045 opacity. The car floated on nothing.
4. **THE HULL WAS THE BRIGHTEST SURFACE IN THE FRAME.** `0x9aa6f2` pale
   grey-blue, so the car was a light slab with two light bars on it - the
   bath tub, 22 rounds in.
5. **THE CANOPY WAS A DOME ON A SLAB.** One smooth curve from nose to tail,
   no step up, so the silhouette had no top edge.
6. **THE LANE THREAT STRIP WAS FIVE GREY INPUT FIELDS.** R21 made it bigger but
   it was still five anonymous dark rectangles - the most-used HUD element
   looked like a debug bar.
7. **THE SECTOR PANEL WAS AN OPAQUE FLAT SLAB** that hid the entire hero image:
   no sun, no skyline, no car behind the menu.
8. **THE SPEED SPOKES RAN OVER THE SKY AND THE SKYLINE** as thin scratches,
   reading as a rendering artefact rather than speed.
9. **THE CITY WINDOWS ARE STILL CONFETTI** (open since R21) - now better
   contrasted but still multicoloured squares competing with gameplay objects.
10. **THE OFF-ROAD IS STILL A VOID** (open since R17) and the road still
    reflects nothing but a shader fake.

### What changed

**THE BLACK POINT IS BACK (1).** The grade pass now subtracts a shadow-targeted
violet lift, applies a contrast pivot around 0.30, a stronger S-curve and more
saturation, and the vignette went 0.34 -> 0.52 starting further in. This one
edit changed the whole image more than any mesh change in three rounds: the
sky is black, the tarmac is dark, and the trim / sun / lane lines are the
brightest things on screen.

**PARTICLES ARE SPARKS NOW (2).** Point cap 42 -> 18 px, tighter falloff, the
sprite alpha is gamma'd so the core stays hard, and anything inside 7 m of the
lens fades out. Bursts read as debris, not bokeh.

**THE CAR IS GROUNDED (3).** Underglow 2.7x4.6 -> 3.6x7.2 and lifted to
0.40 below the body, a new hot `underCore`, a longer `tailPool`, headlight
0.045 -> 0.19, exhaust flames +40 %, and the car's point light now doubles in
boost. There is a real pool of light under and behind the car and it responds
to the throttle.

**THE CAR IS PAINT, NOT CLAY (4, 5).** Hull `0x9aa6f2` -> deep indigo `0x3c46b4`
with a harder clearcoat; the deck plate went near-black so the bodywork is now
three values (dark deck / indigo haunches / hot trim). The canopy is a narrow
tower with a near-vertical screen instead of a dome. Wing raised and narrowed
so it reads as a wing.

**THE THREAT STRIP IS A MAP OF THE ROAD (6).** Each slot is a perspective
trapezoid with a scrolling centre dash, and the hazard fills the lane as a
coloured cap. It now reads as five lanes seen from above.

**THE MENU IS GLASS (7).** The panel is translucent with a double neon frame,
an inner scanline texture, a magenta outer glow and a 2 px backdrop blur, so
the sun, the skyline and the hero car stay visible behind it.

### Verified
Zero console errors on the menu, launch, lane change, jump, boost, a full
autopilot run of sector 1 to a 2-star win (6006, 21 orbs), the win panel and
`#all`.

### Still weak - start here next round

* **THE CAR STILL READS AS A BOX WITH A WING.** Much better - dark, grounded,
  lit - but the rear is still a wide flat panel and the four hover pods read as
  separate blue blocks stuck to the sides. It needs a real rear haunch shape
  (the pods merged into the bodywork with a lit wheel-arch slot) and the deck
  needs to fall away toward the tail.
* **THE CITY WINDOWS ARE STILL CONFETTI** (9) - untouched this round.
* **THE OFF-ROAD IS STILL A VOID** (10) - untouched. The ground grid below the
  road is now almost invisible against the new black point, which made the
  sides of the frame emptier than before. THIS IS THE BIGGEST REMAINING WIN.
* **SPEED SPOKES OVER THE SKY** (8) - not fixed. Mask them to the lower two
  thirds and to the frame edges only.
* **THE SUN IS STILL CLIP ART** - the stripe gaps are hard-edged and the disc
  sits behind the skyline with no atmospheric separation.
* **CHECKPOINTS STILL HAVE NO STAKES** (open since R14).
* The +25 % speed from R21 still has not been played by hand; the autopilot
  clears sector 1 at 185-205 km/h.
* Zero Hour, Time Attack and Endless have never been played end to end.
* Touch controls were not re-tested after R21-R22.
