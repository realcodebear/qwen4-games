# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and hold F to douse every rooftop fire
before the clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and spray ->
manage the tank -> chain blazes for a combo.

## Structure
11 missions + an ENDLESS mode (level-select cards, 3 stars + best time/score in localStorage,
`#all` unlocks, the endless card is always open).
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

## Round 2 — focus: visual quality and art direction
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

## Round 3 (this round) — focus: NEW CONTENT + the black-frame bug
### The 10 worst problems found (screenshots first, then fixed)
1. **THE WHOLE FRAME WENT BLACK** whenever you sprayed on top of a blaze (reproduced twice).
   It was the bloom: the additive fire + water stack overflows the half-float composer target and
   the blur mips go Inf -> NaN. **FIXED PROPERLY** — the composer now renders into an 8-bit
   (`UnsignedByteType`, samples:4) target so values clamp to [0,1] before the bloom ever sees them;
   OutputPass still tone maps at the end. Bloom can no longer kill the game.
2. **The city was TV static.** `facadeTex()` and `winTex()` each rolled their own random window
   grid, so the emissive "lit windows" landed on top of unrelated dark glass; on top of that the UV
   repeat was 1 tile per 4 m, i.e. 0.7 m windows. Now ONE window layout is shared by the albedo and
   the emissive map, and the repeat is 14 m x 28 m (2.3 m windows, 2.1 m floors). Every tower reads
   as a building now. Plus 3 brightness tiers per facade so neighbours never glow identically.
3. **The outskirts were flat purple placeholder slabs** filling the top half of every daytime shot.
   They are real facades + windows now, tinted into the haze, and two big back-side haze cylinders
   dissolve the far skyline into the sky (aerial perspective).
4. **No new content** (the round brief): added burning street vehicles, civilians to winch out,
   gas cylinders that explode, fire that spreads between buildings, 3 new missions and an ENDLESS
   mode. See below.
5. **Buildings were all the same box.** Heights now follow a curve towards the city centre and tall
   ones get setbacks, crowns, spires and mast beacons, so the skyline has a core and a silhouette.
6. **The camera framed a street fire without the helicopter** (aim point dropped to y+3.5, heli left
   the shot entirely). The work-cam now clamps its aim to 11 m below the heli and pulls back when
   you are high above a low fire.
7. **Every surface turned red mud at dusk**: the sun colour was fully saturated and intensity 1.7x.
   Sun colour is now lerped 34% to warm white at 1.35x, and a cool fill light from the camera side
   stops the shaded faces going pure black.
8. **The HUD could not tell you anything about a 9-fire mission**: added a 190px tactical minimap
   (blocks, fires with heat size + douse arc, red dots for gas cylinders, cyan for civilians, heli
   arrow), objective chips (CAR FIRES / RESCUE), and an AIRFRAME (hull) row.
9. **Smoke hid the fire you were working** — shorter life, smaller, lighter grey, fewer particles.
10. **The rotor blur disc was an opaque grey umbrella** across the frame at 0.30 opacity; now 0.15.

### What is new (content)
- **Burning vehicles (mission 9 "Ember Rain", endless waves 3+)** — small blazes at street level
  between the towers, so you have to fly LOW through the canyons. They count as a separate objective
  chip and score; leave one too long and it fuel-bursts (damage + knockback if you are close).
- **Civilians (mission 10 "Highrise Rescue", 11, endless 2+)** — a waving figure on a roof with a
  cyan ring and light beam. Hover SLOW (<7.5 m/s) within 6 m for 2.4 s: a winch cable drops, the
  progress ring fills, +300 and a combo tick. They are a hard win requirement.
- **Gas cylinders (mission 11, endless 4+)** — red tanks bolted to burning roofs. They cook while the
  blaze burns and cool while you spray it; at 100% the roof explodes (building lost, 90 fire
  particles, hull damage + a big shove if you are near, and the fire spreads).
- **Fire spread** — from mission 3 on, a blaze that reaches 100% ignites its nearest neighbour
  (siren, red flash, ember burst). Triage became a real skill.
- **Airframe / hull** — 3 pips; blasts and fuel bursts damage it, 0 = FIREIGHTER DOWN panel.
- **3 new missions** (Ember Rain, Highrise Rescue, Chemical Block) and **ENDLESS "Night Siege"**:
  waves of increasing size, car fires and tanks and civilians unlocked as the waves go on, no clock,
  best score saved, 1-3 stars by wave reached. The endless card is always unlocked.

## Still weak (start the next round here)
- **The water jet is still a pale plume.** It is the core verb and it still reads weakly; it needs a
  real hose arc (a curved tube from the nozzle to the impact), a wider mist fan at the bottom and a
  less additive look. Highest value remaining fix.
- **Difficulty is computed, not playtested.** The new hazards were never played through by hand:
  the gas cylinder fuse (~20 s from full heat), the winch speed gate and the endless wave ramp are
  all guesswork. A real playtest pass is needed, especially for missions 9-12.
- **The camera still clips** a setback/crown when you hover next to a tower at low altitude (the
  push-out only considers the main roof box, not the new setbacks).
- **Rain is still cosmetic + a tank nerf** — it should also reduce visibility and add a light drag.
- **Sound is untested by ear** (rotor, spray, fire bed, alarms, boom, winch all tuned blind).
- **The streets are still empty of people/traffic in motion**; the parked cars are static.
- **Civilians are only on roofs**; a street-level rescue (from a balcony or a car) would add variety.
- **No mid-level escalation music/tension** — the fire bed audio is the only dynamic element.
- The **fire is still small** relative to the towers; a big blaze should look like it is eating a roof.
