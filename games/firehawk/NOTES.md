# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and hold F to drop water on every
rooftop fire before the timer runs out or three buildings burn to the ground.
Core loop: pick a target (smoke plumes + glow discs are visible from anywhere) -> fly it
-> hover above and spray (water column + steam) -> manage the tank (drains while spraying,
refills on the move) -> beat the clock for 1-3 stars.
Why different: no existing game is a helicopter/vertical-city game. Genre (rescue sim),
controls (WASD+A/D yaw, Space/Shift altitude, F spray), camera (chase cam flying a 3D city)
and art (dusk-to-night city with lit windows + bloom) all differ from balloon, bumper,
ghosthunt, golf, harvest, hayrun, marble, neon, sheep and subdive.

## Earlier mistakes it avoids
1. Camera in geometry: chase cam is raised above any building it lands inside; spawn is a
   street intersection facing the centre.
2. Unreadable player: heli is big, red, lit by a searchlight, rotor + beacon animate.
3. No win/fail: explicit per-level goal (all fires out), timer fail, 3-building-collapse fail.
4. Unfair hazards: fires telegraphed by smoke columns + pulsing glow discs from t=0; fires
   grow slowly enough to be beatable; tank empties with an on-screen warning, not a trap.
5. Flat look: per-level palettes (sunset->night), emissive windows, fogged hill rings so the
   horizon never dead-ends, ACES + bloom.
6. Juice: hit-stop on douse and collapse, camera shake, steam bursts, embers, debris,
   score popups, confetti on win, rotor/spray/fire Web Audio layers.
7. Particle bugs: aColor/aSize/aAlpha attribute names, near-linear colours, bloom threshold .85.
8. Progression: 8 levels, stars + best-time in localStorage, level-select cards, #all unlock.

## What is built
- 8 missions with difficulty curve: more fires, taller buildings, faster burn, storm levels
  (rain + half water regen), palettes from sunset to blood-red night.
- Full 3D city generator (seeded per level): sidewalks, parks with trees, rooftop boxes,
  facade/window canvas textures, fogged hill backdrop.
- Helicopter: capsule body, glass nose, skids, 4-blade rotor, tail rotor, strobe beacon,
  searchlight that brightens at night; velocity-based tilt, soft building collision.
- Fires: heat growth, additive glow disc, pooled flame/smoke/ember particles, 3 roaming
  point lights, scorch decals; burn-down turns a building charred and costs a life.
- Win/lose panels, star thresholds by time left, best saves, retry/next/menu.
- Debug helpers on window.__firehawk (warp/fly/spray/dbg) used for headless testing.

## Still weak
- Fire hunt can feel like flying to smoke plumes; a subtle HUD arrow to the nearest fire
  would help new players.
- Spray is a straight-down column; an aimed/angled hose or bigger douse radius variance
  would add skill depth.
- No wind drift on smoke in storm levels yet (rain is visual + tank nerf only).
- Sound mix untested by ear (headless); rotor chop may need a volume trim.
- Difficulty curve guessed, not playtested by a human: levels 6-8 may need timer tweaks.
