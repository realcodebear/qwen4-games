# Kaiju! Toy City Rampage - marathon 21

## Pitch
40 m toy-scale monster in a sunny (or dusk / night) tilt-shift toy metropolis. WASD lumber, SPACE leap
(hold = higher), SPACE again = SLAM. Wrecking builds **ATOMIC CHARGE**: hold **F** to burn a line of
blocks with your breath, **Q** to ROAR the army apart. Flatten X% of the city before the clock dies
while tanks, jets, helis, artillery silos and a war mech escalate. 9 levels, 3 skies, 1 boss,
4 skins, stars + best scores in localStorage, `#all` unlocks everything.

## Round 1 (kept) - bugs, controls, camera, game feel
Camera crane/orbit solver, camera-relative WASD, variable jump, slam dive, full monster rig,
trample damage + wobble/topple/rubble, enemies that lead their shots + a global fire gate, HUD chips +
minimap + threat arrows, pause, 6 tuned levels.

## Round 2 (kept) - art direction pass
Real per-instance facade UV patch (128 px tile = one floor x one bay), podium bases, roof caps, AC
units, contact-shadow decals, camera safety net + menu hero camera with fold-away starter towers,
sky shader with sun disc / haze / hills ring, asphalt + crosswalks + raised sidewalks, restyled HUD,
procedural monster hide, desaturated debris.

## Round 3 (this round) - NEW CONTENT
Reviewed with 12+ shot.mjs passes (start, select, L1/L4/L5/L7/L9, beam, roar, silo, boss, win panel).

### The 10 worst things found
1. **No mechanics beyond walk + jump.** 90 seconds of the same input; nothing to spend skill on.
2. **Enemy roster was frozen since round 1** (tank / jet / heli) - no new threat, no set pieces.
3. **No boss, no peak.** Every level ended the same way: flatten X%.
4. **One city look for six levels.** Only a tint flag separated them; no night, no reason to replay.
5. **The camera could end up inside a wall** during play (flat grey slab, monster gone) - seen twice.
6. **Money popups were unreadable** (dim gold on bright facades, no backdrop).
7. **Collapsed blocks left a flat pad and vanishing cubes** - destruction had no footprint.
8. **The beam/crane camera locked behind the monster parked it inside a building** (first attempt).
9. **Night was impossible** - one hemisphere + sun, everything read as noon.
10. **Level select broke** with more levels (title clipped, grid overflowed the screen).

### What changed (all of the above fixed)
- **ATOMIC BREATH (new mechanic).** Charge meter fills from wrecks (+4.5..10 per building, +1/tank-car,
  +11 tank, +16 silo, +45 mech). Hold **F** (or right mouse) to vent it as a 130-unit beam from the
  mouth: additive core + glow + muzzle flare + tip sphere + point light, melts buildings/tanks/silos/
  the mech along the ray, throws sparks, shakes the camera. Movement halves, jaw locks open, and the
  camera switches to a **beam cam** (orbit limited to +-0.9 rad behind, forced +14 lift, distance 58)
  so the shot always reads over the roofline.
- **ROAR (new mechanic).** Q / chip button: 13 s cooldown with an on-screen state chip. Ring shockwave,
  dust + spark burst, damages nearby blocks, knocks tanks into cooldown, stuns helis, flattens cars,
  chips the mech, big shake + hit-stop.
- **Artillery silos (new enemy).** Static launch pad with a spinning radar dish, opening hatch and a
  blinking beacon. Lobs **ballistic arcing shells** (own gravity, orientation along velocity, smoke
  trail, 3.4 s landing marker) that leave scorch and flatten blocks in a 14-unit blast. 240 hp,
  $850, killed by slam / breath / roar. Levels 4+ get them; alert level 1 rolls out more.
- **MECHA-GORILLA MK.II (boss).** Bipedal war mech: hull, cockpit, visor, shoulder pods with 4
  barrels, two-segment animated legs, pulsing core. Walks the streets, flattens blocks under it,
  fires twin spreads, does a stomp shockwave when you get close, and **flattens the city you are
  trying to flatten** - so it is a real obstacle, not a punching bag. HUD boss bar, pink minimap dot,
  210 dmg per slam crit, $3000 + charge on the kill, chain of explosions then it topples and sinks.
  Level 9 opens with one; levels 5-8 send one in at alert level 2.
- **3 new levels + a third sky.** 7 Neon Night, 8 Iron Rain (both night), 9 Mech Showdown (boss).
  `SKY_NIGHT` preset: cold moon disc, 520-point star field that follows the camera, tighter fog,
  exposure 1.5 so the warm lit windows stay the brightest thing on screen. Levels now carry
  `sky` (0 day / 1 dusk / 2 night), `silos`, `mech` and a one-line blurb shown in level select.
- **Camera-in-wall fix.** The occlusion solver now runs (over a restricted candidate fan) while the
  beam cam is active, and always cranes at least +14 during it; the hard safety net still lifts the
  camera out of any building it lands in.
- **Persistent rubble.** Every collapse now drops 5 instanced flat-shaded chunks that stay for the
  whole level (220-slot ring buffer, cleared per level), on top of the scorch decal.
- **Readable popups** (dark pill backdrop + triple shadow), **compact level-select grid** that fits
  9 levels, save data padded to 9 slots so old saves still load.
- Silos on the minimap (orange squares), mech as a pink ring, new DBG hooks (`charge`, `br`, `mech`,
  `silos`) for testing.

Verified: L1-L9 all start and run, zero console errors, 60 fps / 263 draw calls / 126 k tris on the
heaviest level (L8 with 3 silos + 3 jets + 3 helis + beam firing).

## Still weak (next round starts here)
- **No post-processing.** No bloom, so the beam, the moon and the night windows do not glow; the
  tilt-shift is still a CSS blur band. UnrealBloomPass is vendored and is the obvious next win.
- **The beam is directional only.** It cannot be aimed independently of the body, has no overheat /
  charge-up tell before it fires, and the mouth flare is still a plain sphere.
- **Mech AI is crude**: it walks in a straight line at the player, never uses cover, never retreats,
  and its stomp is telegraphed only by sound. No second phase, no weak point.
- **Silos are static targets**: they never move, are easy to ignore, and there is no on-screen
  "silo located" objective or off-screen arrow for them (threat arrows only track bombs/missiles).
- **The kaiju still has no face read from the chase camera** (you rarely see the head), no head
  look-at-target, and the walk cycle is still procedural sine.
- **Night is darker but not dramatic**: no street glow, no searchlights, no lit-window emissive map
  (windows are lit only by texture colour), so the city reads flat at distance.
- **No objective variety yet**: every level is still "flatten X%". A silo-hunt or boss-kill objective
  type would make the new content matter more.
- Cars still respawn instantly, no pedestrians, trees/props still indestructible; no audio check
  (headless) and no touch/gamepad support.
