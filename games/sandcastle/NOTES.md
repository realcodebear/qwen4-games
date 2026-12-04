# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls, armoured **shellbacks** and
tunnelling **sandworms** burst from burrows and march on your sandcastle; you place sand walls,
bucket cannons (water drops), beachball mortars (AoE), shade parasols (slow), **sun ray lenses**
(continuous armour-piercing beam) and **crab traps** (ground snares) to stop them.
Fixed self-framing orbit camera over a fully 3D island.

- Hook (10 s): burrows rumble, crabs pop out, you slap your first cannon into the sand.
  Build countdown + "call wave early for bonus shells" + an **INCOMING** preview of the next wave.
- Core loop: **12 beaches**, 3-6 waves each, shell economy, 3 tower upgrades, 1-3 stars by castle HP.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, place, give, spawn, skip, win, lose, state, towers, foes, beam, proj) drives shot.mjs.

## Rounds before marathon-sandcastle-R05
- **R00** built the game (3 towers, 4 enemies, wall-blocking AI, predictive lobs, pooled
  particles/chunks/rings/floats, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop).
- **R01** bugs + feel: real camera rig, sticky build selection, tower select/upgrade/sell/pause/2x,
  ghost footprint + range + keep-out, HP bars, occlusion "!" markers, bigger models, sky dome.
- **R02** art direction: shader ocean, 512 px sand + bump map, warm sun + PMREM environment, ACES,
  rebuilt castle/palms/burrows, signboard HUD.
- **R03** content: shellback + sandworm enemies; sun ray beam + crab trap towers; beaches 9-12.
- **R04** fun/depth: tower unlock curve (beach 1 only has wall+bucket), score + medals + GOLD badge,
  mission strip + wave dots, Web Audio ambience bed, camera re-fit, layout fixes.

## Round 5 (this round) — the island was a flat pancake; rebuild it
### The 10 worst problems I saw in shot.mjs screenshots
1. **The island was a flat `CircleGeometry` disc with a separate `DoubleSide` cylinder "beach face".**
   From the 45° camera that cone's far inner wall projected *above* the island rim, so every single
   screenshot had two hard dark-brown wedges on the shoreline (the thing R03 and R04 both failed to
   kill). It read as a cracked hockey puck.
2. **The sea was flat blotchy "watercolour paper" blue** filling ~45 % of the frame, with no depth
   gradient anywhere: the depth ramp was tuned over 60 units but the whole visible sea only spans
   ~22 units, so it never reached the deep colour. It was one pale fill.
3. **The sand was desaturated grey-beige**, uniform, with no dunes, no wet band and no waterline.
   The "beach" did not read as a beach.
4. **The win/lose card hid the island completely** — the camera pulled back into empty sea and the
   panel sat dead centre, so the two most important moments of a level showed a grey void.
5. **The start screen had no backdrop**: the title sat straight on top of the castle and the palms
   and the key line was unreadable.
6. **Locked build cards were 42 % transparent**, so the 3D burrows and sand showed *through* the
   cards and it looked like a z-fighting glitch rather than a lock.
7. **The pause overlay had no scrim at all** — "PAUSED" floated over a fully lit, still-bright HUD.
8. **Crabs were tiny unreadable blobs** at gameplay distance; you could not tell a crab from a
   hermit crab from a king.
9. **The score rewarded doing nothing**: a run with zero towers still earned the "+150 NO TOWER
   LOST" chip and 1000+ points, and banking shells scored 1:1.
10. **Beach 1 taught nothing** (135 shells, 5/9/8 crabs) and **there was no way to see what was
    coming next wave** before you spent your shells.

### What changed
- **The island is now one real terrain mesh** (`terrainY(x,z)`, 76x132 polar grid, ~20 k tris,
  1 draw call): flat walkable sand, wind ripples, a **dune ridge that is tall on the far shore and
  almost flat up close** (so it breaks the disc silhouette without hiding the build area), then a
  beach that **dives under the sea plane** and an underwater shelf out to r=23. The old `face`
  cylinder, `wet` ring, `shine` ring and `shelf` ring are gone — the dark wedges are physically
  impossible now. Vertex colours bake dry gold -> damp -> waterline wet -> pale submerged sand.
  Palms, burrows and placed towers snap to `terrainY`.
- **Sea shader rewritten.** Depth ramp re-scaled to the 0-22 units actually on screen (pale lagoon ->
  turquoise -> deep blue), broken swell arcs instead of blobs, three-layer chop, shallower breakers
  that stay near the beach, a textured lapping wash, caustics and a sun glitter path. Alpha drops to
  0.70 in the shallows so the real submerged sand shows through.
- **End screens rebuilt.** New `updateEndCamera()` lowers the elevation and raises the focus so the
  island settles into the lower third, and the end card is top-aligned and smaller — you now see the
  beach you just held behind your score.
- **Menus got scrims.** `#menu` and `#levels` have a radial darkening so the type is readable over
  the island; `#pause` gets a blur + dim. Locked build cards are now solid grey instead of see-through.
- **Enemies scaled up 35 %** (gulls 0.8 -> 1.0, kings another 15 %): crabs finally read as crabs.
- **Score re-weighted**: kills x22 + integrity x10 + shells *spent* x0.35 + shells *left* x0.25;
  the no-tower-lost bonus now also requires `towersBuilt>=4`. Beating a beach by building nothing
  is no longer a top score.
- **Beach 1 retuned** to 105 shells and 7/12/16 enemies, and a hint line was added.
- **New INCOMING chip** above the build bar lists the next wave (`● 7 crabs ● 6 hermits`) with
  enemy-coloured dots, refreshed live during the build phase.
- Smaller fixes: camera fit raised to `_v.y>-.54` so the near shore never hides under the cards;
  wave dots are light instead of near-black; tower sand mounds warmed (they read pink before);
  the stale red "blocked" ghost ring now clears when you can no longer afford another tower;
  keep-out ring is a soft cream line, not an orange warning.
- Verified with shot.mjs: menu, level select, beach 1/3/4/5/6 build + combat, pause, win, lose,
  restart — **zero console errors** in every run.

### Still weak (honest list for round 6)
- **The sand still goes grey-olive at low camera angles** (end screen, menu) because the sky
  environment reflection washes it out; `envMapIntensity` is already down to .26. Needs a proper
  fix: a warm bounce light or a tinted env, not more guessing.
- **Draw calls are still high on beach 12** (R04 measured ~950). The static crab/gull parts are
  still separate meshes; merging them per enemy is the top perf task and nobody has done it.
- **The dune ridge is a smooth analytic ring** — it reads as a designed doughnut rather than dunes.
  Two or three real blobs with noise would sell it.
- **Sea foam is still radial**, so on the far side where the dune pushes the waterline outward the
  foam line does not perfectly hug the sand.
- **No wave-intensity audio change, no boss sting, no duck on pause** — the ambience is still one
  static loop.
- **Crab models are still basic** (sphere body, torus legs, googly eyes); the shellback's armour
  and the worm's segments are the two that read worst.
- **Balance of beaches 9-12 is still untested at real time** (headless runs at ~50 % clock).
- **The trap still has no visible reload** and the worm has no sand telegraph other than particles.
- **No tutorial beat on beach 1**: the hint says "pick a card" but nothing shows *where* to build.
