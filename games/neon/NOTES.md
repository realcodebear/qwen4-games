# Neon Drift - iteration notes

## Round 16 - focus: bugs, controls, camera and game feel
## (first 10 seconds, responsiveness, the wreck, the car's readability)

### Older rounds, condensed
* **R5-R9** - nine rounds on the hero car (finally an angular 12-point wedge).
  Rebuilt the engine trails as ribbons, the 3-point light rig, sector palettes,
  badges, combo, shield/overdrive pickups, phase walls, ramps, head-on traffic,
  drones. R9 added the lane threat strip, touch controls, three named
  challenges per stage, near-miss chains and an FPS guard.
* **R10** - rebuilt the car as an angular wedge, deleted ~20 box parts, added a
  rear wing and canards, fixed the boost grade wash and the FOV kick.
* **R12** - art direction: killed the hot-pink env-map horizon, raised the
  chase camera, gave the car height and a two-tone deck, rebuilt the tail as
  one light bar, wet-asphalt road terms, canopy frame.
* **R13** - new content: the sweeper, the tractor beam, the interceptor (a rival
  with a state machine, slipstream, pursuit rail), guard rails, two new sectors.
* **R14** - pacing (pattern gap 94-66 -> 76-47 m), NITRO PADS, CHECKPOINTS at
  33 %/66 %, reactive music driven by combo/overdrive/nitro, calmer lane dashes,
  tamer interceptor/redline bloom, side chines, lower chase camera, a
  hazard-only danger filter.
* **R15** - the hazard "giant chevrons over the skyline" bug was found and fixed
  (entities were drawn between the car and the lens; they now shrink out), plus
  a tail pinch on the hull, a wreck camera and a pause exit.

### The 10 worst problems found at the start of R16

1. **THE CAR WAS A BLACK HOLE IN THE FRAME.** The hull rim was a 2 cm shell
   that bloom ate, so the car was an unlit dark mass: a "washing machine" with
   no readable shape. Open since R5, eleven rounds.
2. **A MINT GREEN PLANK SAT ON THE ROOF.** A flat `plateMat` deck slab caught
   the white top light and read as a green shelf/bench balanced on the car.
3. **THE REAR WING FLOATED.** It sat 0.11 m above the deck on two thin posts,
   so it read as a handle, not a wing, and it was the highest-contrast shape on
   the car.
4. **THE TAIL WAS A DARK SLAB WITH A HAIRLINE ON IT.** A 0.36 m panel with a
   7 cm bar - the surface you look at for the entire run had no graphic weight.
5. **THE CHASE CAMERA LOOKED DOWN ON THE DECK** (8.05 m back / 2.88 m up), so
   you saw the roof and none of the tail face, wing or chines.
6. **THE LANE DASH HAD NO PAYLOAD.** 0.28 s glide, one quiet swish, no particles,
   no camera response, no body language. The most-pressed control in the game
   felt like nothing.
7. **THE FIRST FOUR SECONDS WERE EMPTY TARMAC.** 140 m of nothing after LAUNCH
   at a slow crawl - exactly the window where a player decides if this is good.
8. **THE WRECK VANISHED.** `car.visible = false` on impact and the shards were
   gone by 1.15 s, so the last 0.6 s before the panel showed literally nothing.
9. **THE MENU HERO CAR WAS HALF BURIED BY THE PANEL** (and after the camera
   change it went fully behind it), so the attract shot was wasted.
10. **THE HULL WAS AN UNLIT VOID** against a dark road - no emissive floor, no
    env contribution, so every panel on the car was the same near-black.

### What changed

**CAR READABILITY (1, 2, 3, 4, 10).**
* The silhouette rim is now a real neon shell (1.021/1.030/1.006 at 0.80
  opacity) with a hard dark shell outside it: the whole car is outlined in cyan,
  the Tron read, and it finally separates from the road.
* The mint deck slab is GONE. The deck is now a narrow dark spine plus two
  haunch blisters in hull material with thin cyan seams - three values instead
  of one bright shelf.
* The wing is an integrated duck-tail: a 1.26 m blade sitting on solid pylons,
  WIDER than the tail so it cuts the silhouette, with tall magenta endplates and
  a cyan trailing edge.
* The tail is a 0.54 m recessed panel with a THICK 11.5 cm light bar, two red
  brake blocks inside it, a magenta underline, taller corner blades and a wider
  bloom quad. The rear now has real graphic weight.
* Hull colour lifted (0x7d8ae0, env 1.25) and the emissive floor raised to
  0.50 so the bodywork is not pure black.

**CAMERA (5, 9).** 8.05/2.88 -> 8.35/2.28. The lens is now level with the
canopy: you see the tail face, the wing endplates and the chine lines instead of
a plan view of the deck. It also rides the car's lean (+-0.16 m) so a lane
change has weight. Menu lens re-framed (camZ +5.4, height +2.25) so the hero car
sits fully below the sector panel instead of behind it.

**CONTROLS (6).** Lane settle 16.5/s -> 26/s (0.28 s -> 0.16 s), lean rate up
and lean amplitude up (0.055 / 0.30 rad), and a dash now throws sparks off the
rear wheel line, kicks the camera 0.55 m INTO the turn (decaying in 0.15 s),
pops a hull squash-and-stretch and adds a small shake. Camera follow stiffened
13 -> 17 to match.

**FIRST TEN SECONDS (7).** LAUNCH now fires a 1.3 s nitro beat: flash, shock
ring, exhaust burst, hit-stop, a GO! pop. The warm-up road opens with an orb
ribbon down the middle lane at 52 m and a second at 96 m, so there is something
to steer towards in the first second instead of four seconds of grey tarmac.

**THE WRECK (8).** The hull stays. It tumbles on a random axis, sinks onto the
tarmac, squashes to 72 %, glows hot orange-red and cools over the slow-motion
beat while throwing smoke and ember particles. The camera drift is reduced so
the wreck stays in frame.

### Verified
Zero console errors on: menu, launch, 30 s of autopilot in sector 1 through the
win panel, sector 13 (interceptor palette) for 11 s, forced crash at 77 m and
its wreck + panel, lane dashes, boost, pause.

### Still weak - start here next round

* **THE CAR IS STILL NOT A CAR.** It is now a legible neon-outlined vehicle with
  a tail bar and a wing, but the hull cross-section is a rounded blob: from
  behind it is still a rounded rectangle, not a wedge with fenders. The next
  round should re-cut `hullRing` (flat top, vertical sides, a real waist between
  the cabin and the haunches) rather than adding parts.
* **THE ROAD IS EMPTY AGAIN PAST ~350 m.** R14 tightened the pattern gap but the
  autopilot screenshots still show 200 m of nothing between beats. Hazards are
  also tiny dots at 100 m; they need a taller silhouette or a painted lane
  warning 120 m out so a threat is readable before it is a problem.
* **THE LANE THREAT STRIP IS STILL USELESS** - five grey boxes and a 3 px arrow.
  It should colour the blocked lanes and show the closing distance.
* **SPEEDOMETER LIES.** `G.speed * 3.1` reads 90-135 km/h for what looks like
  250 km/h. Either scale honestly or re-tune the sector speeds.
* **THE INTERCEPTOR IS STILL INVISIBLE FROM BEHIND** and still only in one
  sector; slipstream is still invisible (open since R13).
* **CHECKPOINTS STILL HAVE NO STAKES** - pure reward, no skill test.
* **THE DARK TRIANGLE IN FRONT OF THE SUN** still reads as a glitch (R12) and
  the floating lamp heads still float (R9).
* **STAR AWARDS ARE TOO EASY**: sector 1 hands out 3 stars on a first autopilot
  run (3rd star at 14 orbs, the run collects 20+).
* **NO NEW SECTOR OR HAZARD SINCE R13.** Two rounds of depth work have been
  polish; the content list is stale.
