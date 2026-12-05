# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 13 levels, 3 skies,
4 skins, 3 difficulty settings, stars + best scores in localStorage, `#all` unlocks everything,
`#lv7` boots straight into level 7.

## Rounds 1-9 (kept, summarised)
- **R1** camera solver, camera-relative WASD, variable jump, slam, monster rig, trample + topple + rubble,
  leading enemy shots, HUD chips + minimap + threat arrows, pause.
- **R2** art direction: per-instance facade UV patch, podiums, roof caps, AC units, contact shadows,
  sky shader, asphalt + crosswalks, procedural hide, desaturated debris.
- **R3** ATOMIC BREATH, ROAR, artillery silos with ballistic shells, MECHA-GORILLA boss, night sky,
  camera-in-wall fix, persistent rubble, level select.
- **R4** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows, killable gunships,
  adaptive score + ambience + heartbeat, slow-mo, grid level select.
- **R5** camera rewritten as a line-of-sight solver, HUD consolidated, local tactical minimap, stars +
  end panels rebuilt, SOUND/BLOOM/SHAKE settings.
- **R6** camera re-graded (weighted sight lines), beam cam broadside, dust rebuilt, destruction slabs,
  objective arrows for MECH/SILO.
- **R7** film grade pass (split tone, vignette, grain, per-sky), city BOWL, menu diorama, sphere-swept
  tail, coloured minimap, `#endCard` result card, paved spawn plaza.
- **R8** HUNTER DRONES, levels 12-13, mech phase-2 OVERDRIVE, per-building facade variation + shopfronts,
  popup system rebuilt, score rebalance, compact level-select typescale.
- **R9** RAMPAGE meter + KAIJU FURY, three-wave army rollout, difficulty setting, camera re-grade,
  canyon escape tiers, audio motifs, drone minimap blips, popup clipping fixed.
- **R10/R11** bug + game-feel round: camera re-framed to lead the run, `lensPart` (towers between lens and
  monster sink out of the way, in play as well as on menus), neck + tapered tail, ATOMIC BREATH rebuilt
  (fat beam, impact flare, embers, scorch, rumble), FURY given an identity (molten body, aura, scorch
  rings, slow-mo), RUSH wake, SLAM crater + slabs, RAMPAGE BEACON + arrow, arrow keep-out zones.

## Round 12 (this round) — ART DIRECTION PASS
Reviewed with 11 shot.mjs passes: start screen, level select, L1 walk (3 angles), L7 Neon Night (2 runs),
plus menu diorama. Focus was purely visual: lighting, materials, colour, composition, effects, HUD.

### The 10 worst things I saw (before the fixes)
1. **The game had no sky and no horizon.** Every gameplay frame was 100% city + ground: the lens sat at
   CAMH 24 over CAMD 52 and then climbed further with lift tiers up to +26 m, so it was a 35-45° top-down
   view of rooftops. Nothing looked like a movie; it looked like a level editor.
2. **Facades were flat coloured cardboard.** The wall tile was pale plaster with a small pale window, so a
   40 m tower at chase distance was one saturated rectangle with a faint stripe. No value structure at all.
3. **The streets were the brightest thing on screen.** Tan block pads (0xcfc7b4) + pale plaza + light
   asphalt meant the ground out-lit the buildings and the monster sank into the composition.
4. **The kaiju had no readable head.** A small round skull sitting on a thick neck merged into the shoulder
   humps; from behind it was a green potato with two ear cones.
5. **The dorsal ridge read as a purple zipper.** Cones were laid almost flat (rotation.x −1.4) and thin, so
   from the chase camera they were a purple seam down the spine, not a monster ridge.
6. **The tail was a fat segmented worm** (base radius 1.72, big joint balls) — as wide as the hips in
   silhouette and it dragged along the ground.
7. **The camera kept climbing to bird's-eye on every dense level.** `lensPart` only sank towers in a narrow
   27 m / +5 m corridor, so any slightly-off tower forced the "climb out of the canyon" tiers.
8. **Nearby rooftops sliced across the monster's shins.** The LOS solver weighted the feet 0.22, so a low
   roof in the foreground was accepted and the kaiju looked like it was standing in a sandbank.
9. **Night windows blew out.** The emissive tile used the full glass bay, so Neon Night was a wall of solid
   yellow cheese with no piers, no slab bands, no reading of a building.
10. **No atmosphere/depth cue.** Fog started at 240 m (outside the city), so distant blocks sat as hard
    saturated shapes right up to the hill line; there was no aerial perspective anywhere.

### What changed
- **Camera re-graded to a street-level chase**: CAMH 24→15.5, CAMD 52→46, look point y 13.5→11.0 and less
  height-coupled, FOV 57→60, lift tiers cut (0/3/6 and 1.5/4/8/12 and 8/13/19) and lift is now scored at
  −210 with a +420 bonus for staying at lift 0. Result: sky, horizon, hills and clouds are in frame and the
  towers tower instead of lying down.
- **`lensPart` corridor widened** (27→38 m reach, +5→+8 m perpendicular, sinks anything up to lens+18 m) and
  the sink rate raised to 13/s, so the city parts *instead of* the camera climbing.
- **Feet now weigh 0.85** (was 0.22) and the chest 0.7 (was 0.55) in the LOS score: no rooftop cuts the
  monster's legs any more.
- **Aerial perspective**: fog near/far tightened to 120/470 (day), 95/420 (dusk), 70/300 (night) — the far
  city now washes into the sky instead of ending in a hard edge.
- **Facade tile rebuilt with value structure**: pale vertical pier columns at both tile edges with a shadow
  reveal, brighter slab band with a dark underside, wider recessed glass bay with a deeper blue/violet glass
  gradient, head glint, stronger sill shadow, denser plaster grain. Emissive twin re-aligned to the new bay.
- **Ground re-balanced darker**: asphalt base #6a6f7a→#43474f with tar patches and worn wheel ruts, block
  pads tan→cool concrete (0xa9a596), parks and plaza rings desaturated. Buildings and monster now sit on
  top of the frame value-wise instead of being swallowed by it.
- **Kaiju silhouette rebuilt**: skull +15% with a longer, deeper snout, an under-jaw line, a heavier brow,
  bigger eyes with a bright specular pip, nostrils; neck raised and pushed forward (y 8.5→9.1, z 1.1→1.7)
  and thickened so the head clears the shoulders and juts ahead of them; arms +20% and moved outboard.
- **Dorsal ridge is now a fin ridge**: 9 flattened (scale.z 0.42) triangular cones standing up at −0.5 rad
  instead of lying flat, tallest at the shoulders, plus matching fins on the first four tail joints.
- **Tail thinned and lengthened** (base radius 1.72→1.38, tip 0.28→0.20, segments longer) — it reads as a
  tail again instead of a second creature.
- **Night emissive inset** inside the glass bay so Neon Night keeps piers and slab bands; the city stops
  blowing out to a yellow block.

Verified: start → select → L1 (walk, three angles) and L7 Neon Night (two runs). **Zero console errors**
in every pass.

## Still weak (round 13 starts here)
- **The camera still climbs on the densest levels** (L7 spawn is still a high three-quarter shot). The
  solver is a discrete 12-angle search re-rolled every 0.22 s; it needs a continuous/hysterised orbit and a
  proper "no roof in the bottom third" constraint.
- **The palette is still candy-chaos**: 14 saturated building colours at full chroma next to each other.
  It needs a curated 3-family palette (warm sand / cool slate / accent) with per-sky remapping so the
  monster is always the most saturated thing on screen.
- **The minimap is confetti** — every building is a bright dot, so it reads as noise, not a city. Needs
  footprints with height shading, road grid, and a goal ring.
- **The streets are still dead**: no pedestrians, cars respawn instantly, plazas empty. Instanced fleeing
  civilians + a crowd bonus is still the loudest missing piece.
- **Rooftops are bare** (2 AC boxes + a cap). Water tanks, roof doors, parapets and helipads would sell the
  toy-city read now that the camera is low enough to see them.
- **Shopfronts are still flat boxes** (no door, no signage, no lit interior at night).
- **No touch or gamepad support**; no combo that links goals together; waves are still "more of the same".
- **The beacon column is a plain additive cylinder** — it should be a shaft with a scrolling gradient and a
  ground glyph, and it must not be drawn through a canyon.
