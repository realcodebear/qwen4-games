# Neon Drift - iteration notes

## Round 14 - focus: fun and depth (pacing, a new reward mechanic, checkpoints,
## reactive music, road contrast)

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
* **R13** - new content: the sweeper (a wall you cannot jump), the tractor beam,
  the interceptor (a rival with a state machine, slipstream, pursuit rail),
  guard rails, two new sectors (Redline Club, Interceptor).

### The 10 worst problems found at the start of R14

1. **THE ROAD WAS EMPTY.** 94-66 m between pattern beats = three seconds of
   nothing at 34 m/s. Sector 1 in particular was a long grey stretch with one
   gate every few seconds. Nothing to do, nothing to chase.
2. **NOTHING ON THE ROAD WAS WORTH STEERING TOWARDS.** Every object was
   something to avoid, or an orb you happened to be near. There was no decision
   of the form "that is worth a lane change".
3. **A 4 KM SECTOR WAS ONE GREY STRETCH.** No intermediate goal, no reward
   between the start and the finish line, so a long run had no shape and a
   crash at 3 km felt like losing everything.
4. **THE MUSIC NEVER REACTED TO THE RUN.** Ten mood tables, but the same bass +
   arp loop whether you were on a x1 chain or a x9 chain in overdrive. The
   single best-feeling state in the game was sonically silent.
5. **THE LANE DASHES WERE THE BRIGHTEST THING ON THE ROAD** (0.52 + halo 0.30 +
   the lane tracker on top). Hazards sat on top of a light box and got lost.
6. **THE INTERCEPTOR PALETTE BLOOMED THE ROAD INTO A MOLTEN SMEAR.** Sector 13
   at bloom 0.66 turned the carriageway into one orange wash with a white-hot
   bottom third - the road disappeared. Same problem, milder, in Redline Club.
7. **THE CAR STILL READ AS A BATH TUB.** A wide flat dark slab with a bright bar
   on the back: no waist, no nose, no lean. Open since R5.
8. **THE CHASE CAMERA LOOKED STRAIGHT DOWN ON THE ROOF** (3.20 m), which is the
   reason the car had no silhouette and the horizon sat too high.
9. **NITRO/REWARD OBJECTS WOULD HAVE FLARED THE DANGER VIGNETTE** - the
   lane-danger read did not filter non-hazard entities, so anything new placed
   on the road would have painted the threat strip red and pulsed the red edge.
10. **THE PAD AND CHECKPOINT DECALS NEEDED TO SAY WHAT THEY WERE.** A glowing
    strip on tarmac at 100 m is anonymous; a first-time player cannot learn the
    rule from colour alone.

### What changed

**NITRO PADS (1, 2).** A new tarmac object and a new beat in the spawn rhythm:
every 6th pattern places a lane-wide scrolling chevron strip (`makeNitro`:
additive chevron field, two hot edges, two light columns, a NITRO wordmark
holo). It is always placed in an EDGE lane or one you must swing into, with an
orb ribbon riding over it, so taking it costs a line. Driving over it:
+0.34 boost, +30 m/s for 1.5 s, +200 (x2 on overdrive), +1 combo, hit-stop,
flash, camera shake, a cyan ring, 28 particles and a new `nitro` Web Audio
voice (rising saw through a sweeping band-pass + noise whoosh).

**CHECKPOINTS (3).** Every finite sector over 1500 m now has two, at 33 % and
66 %. They drop into the world 230 m out as a full-width gold chevron line with
two beam pillars and a CHECKPOINT holo (`makeCP`). Crossing one: +1200 (x2 on
overdrive), boost refilled to 100 %, a 1.4 s nitro burst, +2 combo with a 3.6 s
window, +7 s in Time Attack, a banner reading `CHECKPOINT 1/2`, double ring
shockwaves, 60 particles, flash and shake. A long sector is now three stages.

**REACTIVE MUSIC (4).** `AU.heat` is driven every frame by combo, overdrive,
nitro and the tractor beam. Above 0.35 the track adds a backbeat kick, an
octave-up square stab every fourth 16th and a busier hat, and the BPM lifts 8.
A x6 chain now sounds different from a x1 chain.

**PACING (1).** Pattern gap `lerp(94,66)` -> `lerp(76,47)` plus a per-sector
`pace` hook (default 1), so the road is never empty for more than about two
seconds and tightens as difficulty climbs.

**ROAD CONTRAST (5).** Lane dashes 0.52 -> 0.26, halo 0.30 -> 0.14, lane
tracker 0.34/0.20 -> 0.20/0.12. The tarmac is now a surface hazards sit on.

**PALETTES (6).** Interceptor bloom 0.66 -> 0.50 with a deeper fog and a less
saturated sun/halo; Redline Club 0.60 -> 0.52.

**CAR + CAMERA (7, 8).** Added two SIDE CHINE light blades laid exactly on the
hull's hard chine (plus a soft flank glow each side), registered as livery trim,
so the body has an edge and the lean reads. Chase camera 3.20 -> 2.88 m so you
see the body, the chines and the tail instead of a plan view.

**DANGER FILTER (9).** The lane-danger scan skips `nitro` and `cp`: a reward on
the road no longer flares the red vignette or the threat strip.

### Verified
Zero console errors on: menu, launch, 20 s of autopilot in sector 1, a forced
nitro pad at 46 m, the sector 2 checkpoint at 528 m (banner + gold beams +
particles), lane changes, boost, the win panel and its badges.

### Still weak - start here next round

* **THE CAR IS STILL THE WEAKEST THING IN THE GAME (open since R5).** The
  chines help a little but the rear is still a wide flat panel: it needs a real
  tapered tail (the last two SECS entries pinched in) and a visible nose from a
  three-quarter launch beat. The canopy blob on the roof still reads as a
  blue dome, not glass.
* **THE NITRO PAD IS EASY TO MISS AT 120 m.** It needs a taller holo, a beam
  you can see over a gate, or a sound cue when it enters range.
* **CHECKPOINTS HAVE NO STAKES.** They are pure reward. A "clean checkpoint"
  bonus, or a checkpoint that opens a second gate you must hit, would make the
  middle of a sector a skill test instead of a freebie.
* **NO NEW SECTOR OR HAZARD THIS ROUND.** The content list is unchanged from
  R13; the new depth is pacing and rewards, not new decisions.
* **THE INTERCEPTOR IS STILL INVISIBLE FROM BEHIND** and still only in one
  sector (open since R13). Slipstream is still invisible too.
* **THE DEATH CAMERA IS STILL BAD**: after a crash the lens sits low beside the
  guard rail and the panel covers the wreck.
* **The lane lines are calmer but the off-road grid is still brighter than the
  road on the left**, and the dark triangle in front of the sun still reads as
  a glitch (open since R12). The floating lamp heads still float (R9).
* **Giant orange chevrons appeared over the skyline once** in a sector 13
  screenshot (never reproduced, never identified). If it comes back, bisect by
  hiding scene groups.
