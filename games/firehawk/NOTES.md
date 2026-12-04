# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and hold F to douse every rooftop fire
before the clock runs out or three buildings come down.
Loop: see a blaze (glow + smoke column + sky beam + HUD marker) -> fly it -> hover and spray
(water column, steam, progress bar on the marker) -> manage the tank -> chain blazes for a combo.
Why different: no other game in the set is a helicopter / vertical-city game.

## Structure
8 missions (level-select cards, 3 stars + best time + best score in localStorage, `#all` unlocks).
Each mission adds one idea: taller towers -> combos -> climb -> crosswind (4) -> night (5)
-> rain halves tank refill (6) -> fires start half-burning (7) -> everything (8).
Start screen -> level select -> play -> win/lose panel (retry / next / menu). ESC pause, R restart,
M mute. HUD: objective chip, score+combo, timer bar, buildings-saved houses, water tank, alert line.

## Round 1 (this round) — focus: bugs, controls, camera, game feel
Rewritten: flight model, camera, fire visuals, HUD, world build/teardown, level balance.

### The 10 worst problems found (all fixed)
1. **Fires were invisible.** A 1.5 m flame cone at 30 % alpha plus a dim glow disc — from the
   chase cam you could not tell a burning tower from an empty one. Now: big additive flame cone
   with a noise shader that shrinks as you douse, hot glow disc, ember/flame particle column,
   a tall black smoke column and a fading light shaft to the sky.
2. **No objective language.** Nothing told you where to go. Added screen-space markers for every
   live blaze (diamond + distance), the nearest one enlarged, off-screen ones clamped to the frame
   edge, critical ones flashing red with `!!`, and a douse-progress bar on the marker.
3. **Camera framing was broken.** Fixed 13 m/5.5 m offset, heli dead-centre hiding exactly what
   you were working on, half the frame empty sky, camera clipping into buildings. Now: lagged
   chase yaw, speed-scaled distance, a hover mode that rises and looks DOWN at the roof, roof
   lift-out, speed FOV kick, bank roll, look-at below the heli.
4. **The helicopter was a red ball with a traffic cone.** Rebuilt: elongated pod, cream belly,
   glass cockpit with a windscreen post, engine deck + exhausts, tapered tail boom, swept fin,
   stabiliser, 4 tapered blades with tips, skids with up-curved ends, nozzle, nav lights,
   strobe beacon, volumetric searchlight cone. Slight emissive on every part so it never goes
   black when backlit.
5. **Rooftop collision shoved you off the fire you were fighting.** The wall test ran up to
   B.h+2.2, so hovering over a roof pushed you sideways off the building. Now you can only be
   blocked *below* a roofline; the floor is clamped to `surfaceBelow + 2`. Bumps give shake,
   sparks and a thud instead of silently teleporting you.
6. **Spraying looked like nothing happened.** The water was a few faint dots. Now a real shader
   jet (scrolling bands, additive, brighter core), droplet streaks, an impact mist ring, steam,
   a green ground reticle + drop line that tell you if you are in range, hit-stop, shockwave
   rings, wet-roof decal and a score/combo popup on kill.
7. **The balance was unwinnable.** `grow` made a building collapse in 8-20 seconds; three
   losses were guaranteed inside a minute. Retuned to 71-166 s to collapse with an accelerating
   spread term, staggered starting heat per level, and longer mission clocks. Buildings-saved is
   now a real score instead of an instant loss.
8. **Everything was one muddy orange.** Fog started at 70 m and swallowed the city. Fog pushed to
   130-430 m, per-level palettes re-tuned for contrast, ground tile rebuilt at the correct scale
   (asphalt grain, lane lines, zebra crossings, manholes), kerbed blocks, rooftop clutter (AC
   units, water tanks, antennas), instanced street lamps, per-building facade/window UV offsets,
   a fringe city + skyline ring + hills so the horizon never dead-ends, sun shadow frustum scaled
   to the map.
9. **HUD was cramped and thrashed the DOM.** Rebuilt every frame with string writes. Now a panel
   HUD (objective / score+combo / timer / buildings / tank), updated at 10 Hz, drawn house icons
   instead of tiny emoji, crosswind readout, low-tank alert line, clamped popups, pause overlay.
10. **Bugs.** Held keys survived alt-tab (now cleared on blur); `loop()` was missing after a
    refactor so the game was a black screen; `window.__firehawk.fires` was a stale array after a
    rebuild; geometry/materials/textures leaked on every restart (now tagged + disposed);
    fire lights were sorted-allocated every frame; InstancedMesh frustum culling used the unit
    box bounds; the debug warp could bury a fire inside an AC unit; HUD `endLevel` could double-fire.

Also: mission-start camera swoop, critical-building alarm + red flash, combo timer, time bonus,
buildings bonus, star thresholds on time left, `#all`, per-mission tip line, `R`/`ESC`/`M`.

## Still weak (start the next round here)
- **Spray is still a straight-down column.** No aiming, no hose arc, no wind deflection of the
  water. Skill depth is only "be centred", and the eff reward (0.45-1.0) is barely visible.
  An angled/aimed hose or a cone-of-effect read would add real depth.
- **The helicopter hides the fire when you are directly above it.** The hover camera helps but
  does not solve it; an offset "work cam" while spraying would.
- **Fringe city + horizon are still the weakest art.** The far skyline reads as pale paper slabs
  and the streets outside the play area are large flat planes. Needs detail or heavier haze.
- **Sound is untested by ear.** Rotor chop, spray, fire bed, alarms and the new ticks were tuned
  blind in headless Chrome; the mix is probably off.
- **Difficulty is still guessed.** Burn times were computed, not playtested by a human. Missions
  6-8 in particular may still be too generous (buildings almost never collapse now).
- No minimap: with 9 blazes the marker clutter at the frame edge is busy.
- Rain is visual + a tank nerf only; it does not affect flight or visibility.
