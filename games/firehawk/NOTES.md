# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and hold F to douse every rooftop fire
before the clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and spray ->
manage the tank -> chain blazes for a combo.

## Structure
8 missions (level-select cards, 3 stars + best time/score in localStorage, `#all` unlocks).
Each mission adds one idea: taller towers -> combos -> climb -> crosswind (4) -> night (5)
-> rain halves tank refill (6) -> fires start half-burning (7) -> everything (8).
Start -> level select -> play -> win/lose panel. ESC pause, R restart, M mute.
HUD: objective chip, score+combo, timer bar, buildings-saved houses, water tank, alert line.

## Round 1 — bugs, controls, camera, game feel
Flight model + chase camera rewritten; fires rebuilt (flame cone, glow, embers, smoke, sky beam);
screen-space fire markers with distance/progress; rooftop collision only below rooflines;
water jet shader + impact mist + reticle; balance retuned so missions are winnable; fog pushed
back, ground/road texture, kerbs, rooftop clutter, street lamps; HUD rebuilt at 10 Hz;
leaks/stale arrays/blur-key bugs fixed.

## Round 2 (this round) — focus: visual quality and art direction
### The 10 worst problems found (screenshots first, then fixed)
1. **The fire was a white ball.** Additive orange glow disc + additive flame stacked to >1 RGB,
   so ACES + bloom turned every blaze into a featureless white blob — you could not tell fire
   from a street lamp. Now: nested flame sheets with a noise "licking tongue" shader whose blue
   channel stays near zero (deep red base -> orange body -> yellow tip), a tighter inner core,
   a burnt scorch decal with a hot emissive core, and a much dimmer roof glow.
2. **Bloom blew the whole screen to black** next to a fire (strength 0.80 -> NaN in the blur chain).
   Retuned to strength 0.62 / radius 0.55 / threshold 0.98 so only true highlights bloom.
3. **The camera was a top-down sandbox view** with no horizon: 14 m out, 7 m up, looking down at
   streets. Now a cinematic chase cam (20-27 m, 8-11 m up, side offset) that keeps the horizon and
   the skyline in frame, and that DROPS its aim point to the roof when you are working a blaze so
   the fire is never cut off at the bottom of the screen.
4. **The helicopter hid the fire.** A work-cam blend swings the camera round and to the side and
   biases the aim point towards the blaze, so heli and fire are both in frame while spraying.
5. **The city was one muddy brown plane.** Fog/palette re-tuned from brown-plum to cool blue-violet
   dusk with warm sunset accents; asphalt rebuilt (cool grain, tar seams, kerb edge lines, dashed
   centre line, real zebra crossings that tile seamlessly, stop lines, manholes, oil stains).
6. **Facades were white noise.** New 192x384 facade: vertical sun/shade gradient, pilasters, floor
   slabs, framed glass with sky reflections, per-building UV offsets, darker base tones and a
   separate warm-window emissive map so lit windows read as light, not as painted dots.
7. **Rooftops and pavements were flat colours.** Added a gravel/tar roof texture and a paving-slab
   texture for the kerb plates; the kerb overhang was also narrowed so the streets are 9 m wide
   instead of 7.6 m and the road markings finally fit.
8. **Nothing filled the streets.** Instanced parked traffic (body + cabin, per-instance colour)
   parked against the kerbs down every street arm; sky gained a sun bloom, fbm cloud bands and
   horizon haze so the top of the frame is not an empty gradient.
9. **The heli read as a red ball with a white slab.** Cream belly shrunk to a band + flank rescue
   stripe, and a soft additive rotor-blur disc with radial spokes replaces the static sticks.
10. **HUD/markers/reticle looked placeholder.** Panels got a lit left accent edge, blur and inner
    highlight; SCORE gained a label; the water tank became a segmented glowing gauge in its own
    panel; the targeting reticle is now a real reticle (arc, ticks, centre dot) that is subtle and
    cool-coloured instead of a big flat green ring.

Also: water jet toned down (it was a screen-filling white blowout), fire sky-beam dimmed to a
faint warm shaft, spray droplets made smaller and bluer.

## Still weak (start the next round here)
- **Bloom is on a knife edge.** Strength 0.80 and even 0.62 turned the whole frame BLACK next to a
  fire (the additive fire radiance overflows the half-float bloom mips -> Inf -> NaN). It is now
  pinned at 0.42 / radius 0.5 / threshold 0.85 with a comment in the source. Any new bright additive
  element can re-break it — prefer manual glow sprites over raising the strength.
- **The water jet is still a bright white plume** rather than a blue arc; it needs a hose-aim
  animation and a less additive look.
- **The ground outside the play area is still empty and flat.** The far ground plane is a dark
  sheet; the suburbs ring and the far skyline read as flat purple slabs. Needs haze layering,
  ground detail or a much heavier fog band at the horizon.
- **The city is sparse.** 20-30 boxes per mission with big empty street gaps; buildings are all
  axis-aligned boxes. Silhouette variety (setbacks, spires, podiums) and a denser core would help.
- **Smoke is heavy and dark** — at night it becomes a black blob over the skyline. Tune alpha/size
  and tint it with the fire light.
- **No minimap.** With 9 blazes the frame-edge markers are still busy.
- **Sound is untested by ear** (rotor chop, spray, fire bed, alarms tuned blind in headless Chrome).
- **Difficulty is computed, not playtested.** Missions 6-8 may still be too generous.
- **Rain** is visual + a tank nerf only; it does not affect flight or visibility.
- Camera can still clip a tall building when you hover right next to one at low altitude.
