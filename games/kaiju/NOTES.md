# Kaiju! Toy City Rampage - marathon 21

## Pitch
You are a 40 m "toy scale" monster loose in a sunny tilt-shift toy metropolis.
WASD to lumber, SPACE to leap (hold = higher), SPACE again mid-air to SLAM.
Walking straight through a building crushes it; the slam is the burst. Flatten X% of the
city before the clock dies while the army (tanks, jets, missile helis) escalates.
Stars for speed + HP kept. 6 levels, 4 skins, best scores in localStorage, `#all` unlocks.

## Round 1 (kept) - bugs, controls, camera, game feel
Camera crane/orbit solver (12 candidate angles, occlusion test, lift/pull-in); camera-relative
WASD, variable jump, slam dive, lean, trample drag; buildings replaced collision with trample
damage + wobble/flash/topple/rubble; denser city with per-level seed and a guaranteed starter
ring; full monster rig (neck, hinged jaw, 4 legs, arms, 4-segment tail, back plates, walk cycle);
enemies that orbit and lead their shots + a global fire gate so the army cannot lock on at once;
HUD chips + canvas minimap + off-screen threat arrows; pause/restart/blur-pause; 6 tuned levels.

## Round 2 (this round) - art direction pass
Played it with shot.mjs (start, select, first seconds, run, jump, slam, trample, dusk L5/L6,
pause, win) and looked at every PNG. The 10 worst things:

1. **The facade UV patch never worked.** `onBeforeCompile` in r187 receives `parameters`, whose
   `vertexShader` still contains `#include <uv_vertex>` - the old string replace targeted the
   *resolved* chunk, so it silently did nothing. Every building had ONE giant window per face and
   read as a cardboard box.
2. **Camera ended inside buildings.** The solver's last resort was "pull in", which parked the
   camera in a wall; whole frames were a flat tan slab with the monster hidden.
3. **Menus showed no monster and leaked UI.** The menu camera orbited the *city* at r=104, so the
   hero was never on screen; `gotoSel()` never hid `#startScr`, so the title copy bled through the
   level grid.
4. **Lighting was flat and one-note.** Single hemi+sun, no sun disc, no fill, no contact shadows -
   the city floated on a green plane with an empty horizon.
5. **Dusk levels were a mismatch**: orange sky, midday-lit buildings, near-black asphalt
   (`map` multiplied a dark `color`).
6. **Streets were a chessboard**: flat quads, no sidewalks, curbs, crosswalks or road texture.
7. **HUD**: the chain chip collided with / got clipped by the goal chip, money floated in mid-air
   at an arbitrary height, HP bar was a bare grey pill, the minimap was a black square of white
   dots with no goal direction.
8. **Debris were saturated building-coloured cubes** the size of a car - read as placeholder blocks.
9. **The monster was a smooth green blob** (no surface detail, spikes flat, 0.82 scale = small).
10. **No atmosphere**: no hills, no skyline depth, fog started too far out.

### What changed
- **Facades (fixed for real)**: 128px tile = one floor x one bay (reveal, gradient glass with a
  reflection streak, mullion, sill shadow, plaster grain), tiled per instance with the
  `aUvw` attribute; patch now appends after `#include <uv_vertex>` and logs if it ever stops
  matching. Separate dusk tile with warm lit glass + higher metalness/lower roughness.
- **Buildings**: wide podium base steps every tower off the street, thinner lighter roof cap,
  instanced rooftop AC units, antennas kept, and a **soft contact-shadow decal under every
  building** (instanced, `softTexture`) which finally grounds the city.
- **Camera**: play arm now 40 out / 20.5 up (was 41/23) with the look point lower - the monster is
  bigger in frame and the roofline clears. Occlusion scoring now prefers **craning up to 52 units**
  over pulling in, plus a hard safety net that lifts the camera out of any building it lands in.
- **Menu hero camera**: new `menuOrbit()` samples 28 angles x 12 points for the clearest sight line
  to the monster and drifts to it; the camera is also lifted out of walls; the 4 starter towers fold
  away on menus so the plaza is clear; a camera-side fill light keeps the hero out of shadow. The
  monster is framed off-centre right and the start screen became a left-hand text column over a
  3D hero shot.
- **Sky / light**: sky dome shader now has three colour stops, a horizon haze band, a sun disc,
  inner halo and wide bloom; per-preset sun direction drives the directional light (dusk = low,
  warm, long shadows), a cool fill light, fog range and exposure. Distant **hill ring** (64 instanced
  cones, fogged) closes the horizon.
- **Streets**: asphalt canvas texture with grain and cracks, zebra crosswalks at all 100
  intersections, and block pads are now raised **sidewalk boxes** with curbs; trees lifted to match.
- **HUD**: chips restyled (gradient, inner highlight, cool border), goal/time stay centred, the
  chain chip moved into its own centred wrapper row below them (no more collision/clipping), money
  became a labelled "WRECKAGE VALUE" panel top-right, HP bar got depth, the level name got a plate,
  the hint became a slim pill, and the **minimap** was redrawn (gradient, blue roads, gold pulsing
  ring on the densest standing cluster = where to rampage next).
- **Monster**: procedural hide texture (dorsal blotches, scale rows, top sheen) on body and belly,
  emissive-tinted spikes, scale 0.82 -> 0.95.
- **Debris**: smaller, desaturated toward rubble grey, tighter size range.
- Level select: lock icons, `x` separators, gold best score, no ghost panel behind.

Verified with shot.mjs: start (hero), select, first seconds, run, jump, slam, trample chain,
dusk L5/L6, pause, win panel, restart. **Zero console errors** on every run, ~60 fps.

## Still weak (next round starts here)
- **Camera still cranes very high in the densest blocks** (score prefers lift <= 52 over sliding);
  the monster can end up small in frame. Consider an x-ray fade on the single true occluder instead.
- **No post-processing**: no bloom on the dusk windows, no depth-of-field on the hero shot; the
  tilt-shift is only a CSS blur band, which reads as "blurry top/bottom" rather than miniature.
- **Rubble is still instanced cubes** that vanish; a collapsed block leaves a flat dark pad plus a
  scorch decal. Persistent rubble mounds would sell destruction much harder.
- **The monster still has no face read from the chase camera** (you never see the head), no spine
  bend, no head-look-at, and the walk cycle is still procedural sine.
- **Enemies are unchanged from round 1** and were not re-reviewed visually this round: tank/jet/heli
  silhouettes are still basic primitives, jets fly at y=21-34 (often off-frame), no tracer/bomb art.
- **Dusk is brighter now but still muddy** - the pink asphalt tint and purple fill fight each other.
- Cars still respawn instantly, no pedestrians, trees/props still indestructible.
- **No audio check** (headless) and no touch/gamepad support.
