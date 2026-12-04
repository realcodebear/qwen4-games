# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank -> chain blazes for a combo -> beat your bonus objectives.

## Structure
11 missions + an ENDLESS mode (level-select cards with stars, best score, 3 stars +
localStorage, `#all` unlocks, the endless card is always open).
Each mission adds one idea: taller towers -> combos -> fire spread + SURGES -> crosswind (4)
-> night (5) -> rain (6) -> pre-burning (7) -> everything (8) -> car fires (9) -> rescues (10)
-> gas cylinders (11) -> Night Siege endless.
Start -> level select -> play -> win/lose panel with rank. ESC pause, R restart, M mute.

## Rounds 1-3 (summary)
- **R1** flight model + chase camera rewritten; fires rebuilt; rooftop collision; water jet +
  reticle; balance pass; street furniture; HUD at 10 Hz.
- **R2** art direction: nested flame sheets, camera kept the horizon, cool dusk palette,
  real asphalt/facade/roof/pavement textures, instanced parked traffic, richer HUD panels.
- **R3** killed the black-frame bloom bug (8-bit composer target), one shared window layout for
  albedo + emissive, real outskirts, silhouette variety, tactical minimap, and the CONTENT:
  burning cars, civilian winch rescues, exploding gas cylinders, fire spread, hull damage,
  3 new missions and ENDLESS Night Siege.

## Round 4 (this round) — focus: fun and depth
### The 10 worst problems found by playing it (screenshots first)
1. **The water jet — the core verb — was a pale white ghost cone.** Additive, no structure,
   and the "edge" term was keyed off `uv.x` which on a cylinder is a *seam*, not a silhouette,
   so half the tube was white and half was gone. Rebuilt from scratch: a normal-blended water
   body with a fresnel rim (clear down the middle, bright where the sheet turns away),
   scrolling foam, grain, a bright pressurised core, an impact mist fan, and a hose ARC that
   bends with the helicopter's velocity in the vertex shader.
2. **Every blaze rendered as a cream/white traffic cone.** The flame was ADDITIVE, so over a
   dusk sky it saturated past 1.0 and ACES + bloom bleached it; DoubleSide drew the near and
   far wall of the cone, doubling it again. Now the flame body uses NORMAL blending with a
   saturated red->orange->yellow ramp, plus a dark smoke shell inside it for volume and a small
   additive hot core for glow. It finally reads as fire at 20 m and at 100 m.
3. **Dousing was a 1-second button press** (0.95/s). No hover tension at all. Now 0.52/s scaled
   by accuracy (0.38..1.0) so a blaze takes 2.5-6 s of *dead-centre* hovering, the water also
   COOLS the fire while you work (a partial pass buys real time), the tank drains faster, and a
   new on-screen **SOPRING BLAZE** meter shows the progress where you are looking.
4. **Fires were tiny next to the towers** and looked like props. Bigger flame geometry, a scorch
   patch that grows with heat, a wider glow pool, more/larger flame particles.
5. **No reason to replay a mission you had already beaten.** Added per-mission **BONUS
   OBJECTIVES** (no losses, x3 combo, early finish, rescue all, all cars out) worth 600-900 each,
   shown as HUD chips, awarded live with a popup, and listed with stars on the results screen.
6. **The results screen was two lines of text.** Now: S/A/B/C rank badge, animated star row,
   score with NEW BEST flag, a full stat table (fires, civilians, buildings, airframe, best
   combo, time, surges, bonuses) and the bonus objective checklist.
7. **Markers piled into an unreadable stack** on the screen edge in busy missions. Rewritten:
   candidates are gathered, sorted by distance, capped, and de-stacked by nudging down until
   they clear each other; off-screen clamping bounds tightened so they stay clear of the HUD.
8. **The clock was a formality** — nothing happened mid-mission. Missions 3+ now get **FIRE
   SURGES**: two timed events that ignite a fresh blaze with a siren, flash, shake and ember
   burst, so the difficulty ramps inside a mission instead of only between missions.
9. **Pop-ups landed on the minimap and on each other** ("FIRE OUT! +150" over the map). They
   are now kept out of the HUD corners, de-stacked when several fire at once, and smaller.
10. **The audio was static.** The rotor is now a real engine: pitch and filter open with
    airspeed, an airflow bed fades in as you speed up, and a low pulsing **tension drone**
    swells while a building is near collapse. The win now hits with a 0.4 s slow-motion beat,
    a flash and an ALL CLEAR pop-up.

### Also changed
- Camera aim leans towards the nearest objective out to 75 m (was 34 m), so the blaze you are
  flying to is in frame while you close on it, not only once you are on top of it.
- Streets were a black void at dusk: the road plane is brighter and self-lit.
- Level-select cards show BEST score; "COMBO x1" no longer displays; `surges` tag on cards.

## Still weak (start the next round here)
- **Difficulty is still not playtested end to end.** I verified a single blaze takes ~4 s and
  that the tank lasts ~2 fires, but nobody has finished mission 8 or wave 6 of the siege.
  With slower dousing + surges the later missions may now be unfair; the numbers need a real
  pass, and the surge count may need to scale with mission index.
- **The flame is still a cone.** The fresnel/normal-blend pass made it read as fire, but the
  silhouette is smooth up close — it wants crossed billboard cards or a proper volumetric.
- **The camera still loses the helicopter** when you spin hard (camYaw lag puts it behind the
  camera for ~0.5 s) and it still clips setbacks/crowns at low altitude.
- **Bonus objectives are only shown as short chips**; the player has to guess what "x3 COMBO"
  means. A tooltip or a line on the level-select card would fix it.
- **No street-level content yet**: cars are parked, civilians are only on roofs, and a burning
  car fire is the only thing down in the canyons.
- **Rain is still cosmetic + a tank nerf** (no visibility loss, no drag).
- **No music**, only beds and stingers; the tension drone is the only dynamic element.
- The **endless mode** was not played past wave 2; the wave ramp and the car/civ/tank unlocks
  are still guesswork.
