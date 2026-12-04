# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump tanks and broken gaps, slide under pipes, punch or
stomp bandits, hit the loot quota, reach the green gate. 3 hearts, 3 stars, best score in
localStorage, level select, `#all` / `#lvlN` / `#win` / `#lose` hash routes, `window.DBG`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
5 car kinds (flat/tank/pipe/crate/break) x 3 deck skins, streamed 230 m ahead, culled behind.
Two pooled Points particle systems (additive sparks + normal dust), Web Audio sfx + a
speed-driven wind bed, fixed-offset chase camera, EffectComposer (bloom + grade) post chain.

## ROUND 1 — bugs, controls, camera, game feel
Camera re-centred and raised; fixed the `S.vx` NaN that blanked the screen; player no longer
blinks out during invulnerability; deck curb so a stray `D` tap is not death; replaced the
fake rear dust wall with a real `rearGap` that sprint opens and brake closes; added
underframes, handrails and edge trim so it reads as rolling stock; additive speed streaks;
bigger loot with light shafts; fairer crate colliders with a hazard chevron; bandit telegraph
before a lunge; a real pause screen; jump buffer, coyote time, squash/stretch, lateral inertia.

## ROUND 2 — art direction pass (this round)

### The 10 worst problems, as seen in the screenshots
1. **The world was two flat striped sheets.** `wallGeo` was a `PlaneGeometry(1200,58)` with a
   blurry mottled texture, identical on both sides, top edge a perfectly straight line across
   the frame. It read as a corridor, not a canyon.
2. **The river was a cyan swimming pool cut through the rock** — a flat emissive plane at
   deck-adjacent height that visibly overlapped the train and the deck in two shots.
3. **The sky was a flat lavender gradient with a blurry white ball** — read as a moon at noon,
   zero mood, and it never changed between levels.
4. **The hero was a debug box-man.** Tan box torso, floating detached arms, blue legs, and the
   torso colour was the same value as the deck, so the player vanished into the floor.
5. **Nothing cast a shadow.** Every deck/obstacle box was created with `cast:false`, the shadow
   map was 1024 and the light sat straight overhead, so the deck was a flat texture.
6. **The lighting was one brown.** Deck, walls, boulders, sky and fog all sat in the same
   200-230 hue/value range. No accent, no depth cue, no mood per level.
7. **The loco was a black cut-out** with a grey slab beside it, and the loot beacon rendered as
   a huge translucent yellow sheet whenever a bag passed the camera.
8. **The HUD was placeholder.** A bare number top-right, four identical brown chips, a 13 px
   bar with no marker, and no indication of what sprint/brake were doing.
9. **Zero post-processing** — no bloom, no grade, no vignette discipline, so emissives (loot,
   lanterns, gate) did not glow and night levels looked flat.
10. **The start screen was near-black** and the idle camera cropped the rider's head off the
    bottom-left corner; the game behind the menu was invisible.

### What I changed
1. **Canyon rebuilt as real geometry.** Each wall is now a displaced heightfield ribbon
   (260 columns x 11 rows, static, 2.2 km long) driven by a hash value-noise `fbm()`: a
   terraced ragged rim, per-column erosion inset, a talus flare at the foot and a lean at the
   crest. Boulders got a noise-displaced icosahedron. Scree banks are proper two-row sloped
   ribbons hugging the wall base (the old talus planes were floating in mid-air — deleted).
2. **World depth re-scaled**: floor dropped to -42, embankment narrowed to 6.6 m so you glimpse
   the drop, river moved to the canyon floor with a separate additive sun-glitter strip.
3. **New sky system.** A 54x34 dome with a 4-stop vertical gradient (zenith / mid / horizon /
   below) plus a *baked* sun glow computed per-vertex from `SUN_DIR`, 760 additive twinkling
   stars on night levels, and three parallax cloud banks (cylinder shells with canvas cloud
   alpha) that drift. `SUN_DIR` now drives the sun light, the sun disc and the halo, so the
   light and the sky agree.
4. **Per-level art direction.** Every level owns a `PALS[]` entry: zenith/mid/horizon/haze/sun/
   cloud colours, fog, bloom strength, sun/rim/hemi colours and intensities, rock and water
   tints, star colour. Eight moods: dawn gold, desert noon, hot ochre, amber afternoon, dust
   storm, dusk lantern, deep night iron, blood dusk. `applyPal()` re-tints every registered
   material (`TINT[]`) plus the lights, fog, sky, sun sprites and the grade's warm colour.
5. **Lighting.** 2048 shadow map, tighter ortho frustum, bias/normalBias/radius tuned; the sun
   now sits at a 25-degree elevation ahead-right so everything throws a long shadow towards
   the camera; a new `rim` fill trails the camera from behind so nothing in front is a
   cut-out. Obstacles, crates, tanks and characters cast.
6. **Post chain**: `RenderPass -> UnrealBloomPass -> OutputPass -> grade ShaderPass`. The grade
   does edge-only chromatic spread, a warm-highlight/cool-shadow split tone, a slight
   saturation lift, a controlled vignette and fine film grain. Bloom strength eases per level.
7. **Player rebuilt**: bone-white duster (tapered cylinder + flaring skirt), charcoal trousers
   with boots, crimson sash and bandana with a trailing tail, gun belt with a gold buckle,
   hip holster, shoulder-pivoted arms with hands, narrower hat with a gold band. The cream
   coat is the highest-value object in frame, so the hero always reads.
8. **Bandits rebuilt** to match: dark coat, red bandolier, boots, shoulder-pivot arms — they
   now read as threats from 40 m out instead of grey boxes.
9. **Materials**: much stronger plank texture (deep gaps, lit top edges, grain, bolt heads) at
   a repeat that actually shows on a 5.7x14 m deck; three distinct warm deck skins; darker
   less-blown trim and pipe metal; new stratified wall texture (hard sedimentary beds, soft
   wide erosion channels, weathering blotches, anisotropic).
10. **HUD rebuilt** as a railway/wanted-poster kit: gradient chips with inner highlight and
    blur, small-caps labels, a big `SCORE` block with a glow, a `CRUISE / SPRINT / BRAKING`
    pace pill that recolours, a sleepers-patterned progress track with a moving locomotive
    marker, and a pulsing warning chip. Menu overlay lightened and the idle camera reframed to
    a three-quarter key-art shot of the rider with the consist running away.
    Also: popups are now clamped inside the viewport and away from the HUD, and the loot
    beacon fades/shrinks as it passes the camera.

### Verified with shot.mjs
Zero console errors on the plain start, `#all`, `#lvl3`, `#lvl4`, `#lvl6`, `#lvl8`, `#win`,
`#lose`. Screenshots cover the menu, first seconds, sprint, strafe, jump, night levels and
the win panel.

### Still weak (round 3 starts here)
- **The canyon still reads as a smooth tube.** The wall faces have relief but no *surface*
  detail: no normal map, no crevice darkening, and the strata repeat identically along the
  whole 2.2 km. It looks like draped fabric at a distance. Needs a normal/roughness map and
  some kind of per-tile variation.
- **Nobody has finished a level with a keyboard yet.** Difficulty is still arithmetic, not
  playtested; obstacle spacing, loot quotas and star thresholds are guesses.
- **No touch/gamepad input**, and no per-level landmark (tunnel, trestle, burning water tower).
- **The loco is still set dressing** 62 m ahead; it never slows, never couples, and its smoke
  plume is the only thing it does.
- **Audio has never been heard** — the mix is set by node graph only.
- **Bands still have no group behaviour**, so two bandits can chain you with no dodge reward.
- **Night levels are still red-dominated** (levels 6-8): the warm rim light saturates every
  surface. Needs a cooler ambient split or a per-material tint.
- **Particles are unchanged from round 1** — no dust kicked off the deck at speed, no sparks
  on the rails, no wheel-screech VFX on a hard landing.
