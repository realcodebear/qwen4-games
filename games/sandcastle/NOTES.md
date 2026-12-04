# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls and a crowned King Crab
burst from burrows and march on your sandcastle; you place sand walls, bucket cannons (water
drops), beachball mortars (AoE) and shade parasols (slow aura) to stop them. Fixed, self-framing
orbit camera over a fully 3D island.

- Hook (10 s): burrows rumble and glow, crabs pop out and scuttle at the castle while you slap
  your first cannon into the sand. Build countdown + "call wave early for bonus shells".
- Core loop: 8 beaches, 3-5 waves each, shell economy, tower upgrades, 1-3 stars by castle HP.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`.

## Old rounds (before marathon-sandcastle-R01)
R00 built the whole game: 3 tower types, 4 enemy types, wall-blocking AI, lead-targeted drops,
predictive mortar lobs, pooled particles/chunks/rings/floats, Web Audio sfx, menu -> level select
-> play -> win/lose, localStorage stars, burrow telegraphs, camera shake, hit-stop.
Known weaknesses at that point: burrows collapsed to the island centre (a shake-reset bug moved
the whole group), a fixed far-away camera, far-side attackers hidden behind the castle, no pause /
sell / upgrade / speed, no tower range preview, and unverified pacing.

## Round 1 (this round) — bugs, controls, camera, feel
### The 10 worst problems found by playing it with shot.mjs
1. **Burrows collapsed to the origin.** The shake reset wrote `mesh.position.x=0` on the burrow
   *group*, so every mound sat inside the castle: enemies appeared from empty sand, no telegraph.
2. **Camera was a fixed, far, static shot** that never reacted, and it *snapped* to the menu orbit
   the instant you won or lost.
3. **Particles rendered as hard coloured squares** (win confetti). The ShaderMaterial declared
   `uniform sampler2D map` but the texture was passed as `map:` on the material, never as a uniform.
4. **Placement was unreadable**: a tiny 62%-opaque ghost, no range preview, no keep-out zone,
   no footprint marker, and the build selection was dropped after one placement.
5. **No tower information at all**: no range ring on the selected tower, no HP bars, no sell, no
   upgrade, no pause, no speed control.
6. **Towers and enemies were far too small** for the island (buildings ~1.5 m on a 32 m island),
   so the whole fight read as specks.
7. **The castle read as a melting blob** of floating cubes; battlements stuck out past the tiers,
   turrets floated, the gate arch was detached, and it was the same colour as the sand.
8. **Flat washed-out art**: pale grey sea with no depth, scribbly sand ripples, palm trees that
   were spiky stars, starfish that looked like red confetti, dark menu overlay.
9. **HUD had no numbers that matter**: no castle HP value, no enemies-left, no wave countdown,
   no way to call a wave early, no feedback on why a placement failed.
10. **Enemies stacked in one file** (no separation) and the swarm looked like a single red lump;
    gulls were larger than the King Crab.

### What changed
- **Camera**: a real rig — projected fit-point bisection every frame (castle ring + shore ring +
  every living enemy) so nothing important ever leaves the frame, focus drifts toward the action,
  distance/zoom-punch smoothing, an intro swoop per level, shake, and *no snap* on win/lose (the
  end camera keeps playing and slowly orbits). Island shrunk 16 -> 14.6 m and elevation lowered to
  0.82 rad so everything reads bigger.
- **Bugs**: burrow shake now moves the mound only; particle uniform bound properly; king-crown and
  fire heights re-fitted after rescaling; `#cast` on the menu no longer crashes; dead buildings are
  removed from the pick map.
- **Controls**: sticky build selection (right-click/Esc cancels), click a tower to select it,
  upgrade (U) to level 3 with visible gems, sell (X) for 60%, pause (P), 2x speed (F),
  Space calls the next wave early for bonus shells. Ghost now shows a footprint disc, the tower's
  range and a red keep-out ring around the castle, and says *why* a spot is bad.
- **Readability**: enemy and building HP bars (billboards), occlusion "!" sprites for attackers the
  castle hides (real ray test, not a guess), castle HP number, enemies-left chip, wave countdown,
  streak counter, onboarding hint until the first tower.
- **Art**: sky dome + deep radial sea + soft lagoon halo + sun glitter, ripples toned down,
  palms rebuilt (baked curved trunk + drooping textured fronds), rebuilt castle with proper
  tiers/lips/domed turrets/integrated gate, new crab (claws, 6 legs, eye stalks, shell bumps),
  gull, hermit, King Crab with a crown, 4 distinct building silhouettes at 1.3x scale.
- **Feel**: soft round particles, confetti *chunks* on wave clear and victory, mortar target marker
  + flying shadow + impact decal, screen flash on wave start and king death, hit-stop, zoom punch,
  castle shake and -dmg floats, damage decals, wave banner with the enemy mix.
- **Perf**: baked palms and castle crenellations into single meshes — idle draw calls 300 -> 124,
  60 fps with 16 enemies + 5 towers in headless Chrome.
- **Two stray-geometry bugs found and fixed while shooting**: the sun-glitter used a radial-ring
  geometry with radial UVs (wrong mapping produced a white arc in the sky), and the new parasol
  aura group was still being spun on Z, tipping its ground discs vertical into the same kind of
  arc. Both were only visible in screenshots, never in the console.

### Still weak (honest list for round 2)
- **The occlusion marker has never actually been seen fire.** The ray test is correct but enemies
  only hide behind the castle for a second or two; it needs a scenario that proves it, or the
  castle needs to be shorter/wider.
- **Walls are a solved answer.** One wall in a lane stalls everything; there is no "leak" pressure
  (no enemies that climb, burrow past, or target buildings). Later beaches need new threats.
- **Pacing is still unverified on a fast machine.** Headless runs the clock at ~50%, so real-time
  feel of a 14 s build phase and a 2 s mortar reload is a guess.
- **The Parasol's slow has no effect you can see on the crab** — the shade zone ring reads fine,
  but a slowed crab should tint blue / move its legs slower so the player sees it working.
- **No music, no ambient surf loop**, and the sfx are all short blips; the wave horn is the only
  "event" sound.
- **The sea never touches the beach** — no wave run-up, wet-sand shine, or foam washing over the
  shore, which is the one thing that would really sell "beach".
- **Level select is a grid of identical cards**; no preview of the beach, no difficulty rating,
  and unlocked levels do not visually pulse to pull you in.
- **Star thresholds are trivial on early levels** (100% castle every time with two cannons).
