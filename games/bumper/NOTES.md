# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(~1700 lines, three r187 + `RoomEnvironment` / `RoundedBoxGeometry` / `BufferGeometryUtils`, no other deps).

## What's in it

**Look**
- Candy palette (tomato / sunny yellow / sky blue / mint), `MeshPhysicalMaterial` with clearcoat for the
  glossy toy-plastic highlights, `RoomEnvironment` PMREM for the clear specular hits.
- Warm sun (2048 shadow map, PCF soft, ±30 box) + sky-blue hemisphere + pink rim light. No tone mapping,
  so the colours stay flat and punchy instead of filmic.
- Arena: a round floating platform. The top is a 1024² canvas texture drawn in code (pie wedges, candy dots,
  concentric rings, a big smiley logo, circus rings near the lip). Each frame the pattern is clipped to the
  *current* radius and re-uploaded, so the floor genuinely shrinks. Around it: instanced curb stones and an
  instanced red/cream striped skirt that follow the edge, a cream plastic underside with a yellow knob,
  and a burst of instanced debris chunks that tumble into the sea when the floor shrinks.
- Bright cartoon sea (custom shader: banded waves, foam crests, glints) and ~30 instanced puffy clouds
  drifting below the platform.
- Hazards are drawn as playset furniture: bouncy posts are red/white barber-striped poles with a yellow
  ball on top (deliberately not car-shaped, so they never get mistaken for a car), the spinning bar is a
  yellow rounded bar with red tips, the oil slick is a dark iridescent disc with a pulsing yellow rim.
- Cars: rounded-box body + nose dome, fat rubber bumper torus with a coloured trim ring, four chunky wheels
  with coloured hubs, a little driver (round head, cap, googly eyes whose pupils wobble with steering and
  shake on impact), a pole with a flickering spark + additive glow + point light, squash-and-stretch,
  lean-into-turns tilt, and a soft white "you" ring under the player.

**Gameplay**
- Hand-written arcade physics: forward/lateral velocity split (grip vs drift), throttle/brake/reverse,
  speed-scaled steering, separate impact spin that decays, mass and momentum.
- Car-vs-car: circle collision with impulse resolution (restitution 0.92), positional separation, an
  *aggressor bonus* (the faster car / the one with boost on shoves harder) and a tangential friction impulse
  that converts side hits into spin-outs.
- Big hits trigger hit-stop (time scale 0.07 for ~60-90 ms), screen shake, instanced spark/foam blobs,
  squash on both cars, an emissive impact flash and a comic "BONK! / WHAM! / POW!" pop-up.
- Fall off the lip → the car tumbles (rotating root), then a white water-blob splash in the sea, a
  "SPLASH!" pop and the Web Audio splash.
- Best of 5, first to 3 round wins. The arena shrinks each round (14.6 → 9.4) with a crumbling edge;
  round 2 adds bouncy bumper posts, round 3 a spinning bar (segment collision + tip-speed impulse),
  round 4 an oil slick (grip drops to ~10%) and round 5 has everything on the smallest floor.
- To stop stalemates: after 34 s the floor starts sinking continuously; if you get knocked out you spectate
  and the floor sinks fast so the round still resolves and still awards a point. Two small guard rails keep
  a round from ever wedging: a round ends immediately if nobody is left alive, and the intro re-spawns the
  grid if it somehow starts with an empty arena.
- AI personalities: **Bruiser** chases the current leader and boosts when lined up, **Wobbles** (coward)
  hangs around the middle and sidesteps threats, **Ziggy** (wild) re-targets randomly and boosts at random.
  All three have reaction lag, a random steering error, occasional "panic" freezes, lead-prediction,
  edge braking, bar-dodging and oil-avoidance, and they honk at each other.
- Power-ups drop from the sky with a landing marker: **BIG** (1.45× scale, ~2.6× mass), **MAGNET**
  (pulls nearby cars in, pulsing aura), **SPRINGS** (hop over hits — you're immune while airborne).
- Camera: high 55° view, distance keyed to the arena radius, target leans 45% toward the cars' centroid,
  plus decaying shake.
- HUD: round panel, hazard chips, four car cards with drawn faces + round-win pips (greyed out when sunk),
  boost cooldown meter, active power-up chips with timers. Start screen with a one-line how-to and the
  roster; win / lose / dead-heat panel with a Restart button.
- Web Audio only: honks, bonks, boings, splash, boost whoosh, pickup arpeggio, crumble rumble,
  crowd cheer (filtered noise + tremolo) and a sad descend for losses.

## Verified
`node shot.mjs games/bumper/index.html …` many times: menu, intro crumble, rounds 1-5, hazards, power-ups,
falling + splash, round banners, win screen, restart. No console errors, 61 fps at 1280×720 headless.

## Bugs I hit (and how they were found by looking at screenshots)
- The arena underside cylinders were scaled on the wrong axes (`scale.set(r, r, 1)` on a Y-axis cylinder),
  which produced an 80-unit-tall cream slab through the middle of the screen.
- The underside's *top caps* sat above the painted floor, hiding the whole floor texture.
- The floor material was `transparent: true`, so it rendered in the transparent queue *after* the particles
  and covered them. Point sprites also turned out not to rasterise at all in this headless Chrome, so the
  particle system was rewritten as `InstancedMesh` blobs (which also look better and cast no sorting issues).
- The player spawned on the far side facing the camera, so "W" drove towards the edge.

## Still weak
- **Cars read as small blobs at gameplay distance.** The camera has to be far enough to see the whole arena,
  so the drivers' faces are only legible in the close-ups. A dedicated "zoom to your car" or bigger cars
  would help; I compensated with the white ring and the highlighted HUD card.
- **AI can stalemate.** Bruiser vs Wobbles circling in the middle is common; the sinking floor is a safety
  net, not a real fix. The bully also tends to orbit its target instead of committing to a shove.
- **No gamepad / touch / mouse controls**, and no pause key.
- **The splash is small** relative to the drama — the car falls out of frame before the water reads clearly.
  A camera dip that follows the falling car would sell it much better.
- **Sound is untested by ear** (headless screenshots can't hear it). Levels were set by eye against the
  node graph; the crowd cheer in particular may be too loud or too hissy in a real browser.
- **The spinning bar's collision is a 2D segment test**, so it ignores height — a car hopping with springs
  is immune by rule rather than by geometry, and the bar can't hit a car that is mid-fall.
- **Power-up crates fall straight down** with no collision against the floor tiles that crumble, and only
  three types exist; no negative/hazard pickups for extra chaos.
- **No crowd, no audience, no music** — the arena feels a bit empty apart from the sea and clouds.
- Debris chunks and water blobs are untextured spheres/boxes; a foam-sheet decal on the water at the splash
  point would look richer.