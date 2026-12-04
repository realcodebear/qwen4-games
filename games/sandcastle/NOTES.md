# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls and a crowned King Crab
burst from burrows and march on your sandcastle; you place sand walls, bucket cannons (water
drops), beachball mortars (AoE) and shade parasols (slow aura) to stop them. Fixed, self-framing
orbit camera over a fully 3D island.

- Hook (10 s): burrows rumble and glow, crabs pop out and scuttle at the castle while you slap
  your first cannon into the sand. Build countdown + "call wave early for bonus shells".
- Core loop: 8 beaches, 3-5 waves each, shell economy, tower upgrades, 1-3 stars by castle HP.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG` (start,
  place, give, spawn, skip, win, lose, state, towers, foes) drives the shot.mjs play-throughs.

## Rounds before marathon-sandcastle-R02
- **R00** built the game: 3 tower types, 4 enemies, wall-blocking AI, predictive lobs, pooled
  particles/chunks/rings/floats, Web Audio sfx, menu → level select → play → win/lose,
  localStorage stars, burrow telegraphs, camera shake, hit-stop.
- **R01** fixed bugs and rebuilt feel: burrows no longer collapse to the origin, particle uniform
  bug, a real camera rig (projected fit-point bisection, focus drift, intro swoop, no snap on
  win/lose), sticky build selection, tower select/upgrade/sell/pause/2x speed, ghost footprint +
  range + keep-out, HP bars, occlusion "!" markers, bigger models, sky dome, rebuilt castle,
  palms, crabs, gull and King Crab, confetti chunks, wave banners, perf 300 → 124 idle draws.
  It still read as *flat, pale and placeholder*.

## Round 2 (this round) — art direction pass
### The 10 worst problems, seen in shot.mjs screenshots
1. **The sand was brushed wood.** A 256 px texture with long sine streaks repeated 12× over a
   29 m disc: vertical grain, no grain up close, no bump, one flat tone.
2. **The sea was a static painted disc** with faint arcs — no depth, no waves, no shore. The one
   thing that sells "beach" was completely missing.
3. **The foam rings were three white annuli** drawn at fixed radii, pulsing in opacity: they read
   as drawing artefacts, not surf.
4. **Flat lighting.** One white sun + one blue rim, no environment, no bounce: every material was
   matte plastic and the whole image was low contrast and slightly grey.
5. **The island was a flat coin.** No beach face, no underwater shelf, no wet-sand gradient — the
   wet ring was a hard-edged lighter band that looked like a road painted round the island.
6. **Palm fronds were cardboard paddles**, so every tree looked like a green bottle brush, and the
   near-camera palms were big green blobs parked between the camera and the castle.
7. **Burrows read as bagels**: a cream torus on a cream mound with a flat black circle for a hole.
8. **The castle was the same value as the sand** — cream-on-cream, no contact shadow (it floated),
   and a pale "glow" disc under it that looked like a spotlight on the floor.
9. **HUD was generic white Bootstrap**: white chips, white cards, gray locked level cards that
   were unreadable, and a red "hurt" vignette that tinted the *entire* frame pink.
10. **Composition**: starfish were red pentagon confetti, the wave subtitle was white text on pale
    sand, and the far/near shore framing meant the shoreline was never in shot.

### What changed
- **Ocean is now a shader** (`ShaderMaterial`, tone-mapped + colour-space chunks): turquoise
  shallows → deep blue ramp, two layers of drifting swell, three wobbly breakers that roll in and
  break on the beach, a shore wash that laps in and out, and a directional sun-glitter lobe aimed
  at the sun. Depth-sorted against a translucent shallow band so the island sits in water.
- **Island rebuilt**: 512 px tileable sand (grain + shell flecks + short broken ripples) with a
  matching **bump map**, vertex-colour dune shading, a sloping beach face under the waterline, an
  underwater shelf, and a soft **damp-sand gradient** ring plus a breathing waterline shine.
- **Lighting/art direction**: warm low sun, sand-coloured ground bounce, cyan rim, a PMREM sky/sand
  environment at 0.42 for material colour, ACES exposure, softer fog, and a permanent soft
  edge vignette so the frame has depth.
- **Castle** got turquoise trim bands on every tier, a cooler white top, a dark wet base skirt and
  a real contact shadow (the spotlight disc is gone).
- **Palms**: fronds are now a curved rib with drooping leaflets (real silhouette), deeper green,
  and all six trees moved to the far half of the island so nothing blocks the castle or build area.
- **Burrows** got a funnel down into a dark hole, a thicker sand rim and a warmer mound.
- **HUD restyled** as a warm "beach signboard": cream panels with a sand outline on every chip,
  card and level card; coloured accent strip per build card; shell glyph on costs; deeper key
  badges; chunkier inset castle HP bar; a pill background behind the wave subtitle; level cards
  pulse if they are the next unplayed beach.
- **Fixed**: hurt/good vignettes are edge-only now, starfish are extruded 5-arm stars, the whole
  scene loads with zero console errors (a MultiplyBlending contact shadow was reverted).

### Still weak (honest list for round 3)
- **The surf is still too subtle in game.** The breakers only read at the frame edges; the near
  shore (bottom third, under the build bar) is where the player looks and there is no foam there.
  The wash needs to run up the sand as a visible wet patch, and the shoreline needs a foam lip.
- **Palm crowns are still mops.** The leaflets are uniform quads; they need taper, per-frond
  variation, a couple of dead/drooping fronds and some colour break-up between trees.
- **Enemies are still red lumps at gameplay scale.** Claws are spheres, legs are cylinders, and
  nothing animates the walk (no leg cycle, no body bob). The gull's wings are boxes.
- **The parasol's slow still has no visible effect on a crab** (no blue tint, no slower legs).
- **No ambient sound**: no surf loop, no wind, no music; every event is a short blip.
- **Impact VFX are generic**: water drops land with a small puff — there is no splash crown, no
  wet decal that dries, and a crab death is a fade rather than a shell/chunk burst.
- **Level select is still a card grid**; no beach preview, no difficulty rating.
- **Star thresholds are still trivial** on the early beaches, and the end panel is plain text on
  a dark translucent box.
- **Pacing is still unverified in real time** (headless Chrome runs the clock at ~50%).
