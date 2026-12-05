# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank -> chain blazes for a combo -> beat your bonus objectives.

## Structure
13 missions + ENDLESS (Night Siege) + a WATCH AUTOPILOT demo. Level-select cards with stars,
best score, mechanic chips, 3 stars + localStorage, `#all` unlocks. ESC pause, R restart, M mute.

## Rounds 1-10 (summary)
- **R1** flight model + chase camera, fires, rooftop collision, water jet, HUD.
  **R2** dusk art direction, real asphalt/facade/roof textures, instanced traffic.
  **R3** minimap, burning cars, winch rescues, gas cylinders, fire spread, hull damage.
  **R4** water jet rebuilt, results screen, bonus objectives, marker de-stacking, FIRE SURGES.
  **R5** balance + water economy, autopilot as a test harness. **R6** blaze billboards, camera
  reframe. **R7** lighting/fog pass, incandescent fire heart, PLUME card, road tile rewrite.
  **R8** building COLLAPSE + rubble, the WATER TENDER refill route, EMBER STORMS, 2 missions,
  mission cards with mechanic chips, wider jet. **R9** polish. **R10** balance rebuilt (the game
  had been UNWINNABLE), fog/art pass, colour-grade ShaderPass, results card + orbit camera.

## Round 11 — bugs, controls, camera, game feel
Water jet rebuilt as droplets (was an opaque white cone); fires reshaped from 24 m traffic cones
to 14 m; per-pool point-size clamp killed a 70 px white ball in the sky; soak bar / hint overlap
fixed; unlit glass changed from navy to a sky reflection; water drain 13 -> 8 %/s; camera reframe
box tightened; score pops got dark pills; minimap contrast inverted; pause became a card.

## Round 12 (this round) — focus: visual quality and art direction

### The 10 worst problems, as seen on screen
1. **THE GROUND OUTSIDE THE CITY WAS A BLACK VOID.** The horizon plane was one flat colour at
   `fog*0.5` and the street skirt only ran 4 cells, so everything past ~110 m was near-black
   dirt filling the bottom half of every frame. This was the loudest "unfinished level" tell.
2. **THE RING OF BUILDINGS AROUND THE PLAY AREA WAS GREY PLACEHOLDER CUBES.** The `out`
   instanced mesh used a flat `0x3f3831` material with no windows — dozens of untextured grey
   boxes floating in the dark ring, closest to the camera of anything outside the play area.
3. **EVERYTHING WAS WASHED FLAT BY AMBIENT.** `hemi` ran at ~2.9 and `fill` at ~1.5 on top of a
   3.4 sun, so every surface got the same light: no face ever fell into shadow, no tower threw
   a readable shadow, and the whole city was one mid-brown mud.
4. **THE WATER JET WAS STILL A WHITE ICE-CREAM CONE.** Even after R11 it was a smooth 0.92 m
   wide sheet at up to 0.26 alpha with a hard silhouette — the core verb still looked like
   hanging a solid funnel off the belly.
5. **SMOKE COLUMNS WERE NEAR-BLACK SMEARS.** Smoke colour 0.115 through the pool's 2.2 gamma
   correction is 0.009 linear, so every plume was a dirty dark streak painted over the city.
6. **FIRES LIT NOTHING.** The light pool was 4 point lights at range 34 m / decay 1.7 — a blaze
   changed the colour of nothing around it, so fire read as a decal stuck on a roof.
7. **BRIGHT WHITE OUTLINES ROUND EVERY BLOCK.** The kerb band was `0xe8e2d4`, which drew a
   pale wireframe around every lot — literally debug-overlay looking.
8. **EVERY ROOF WAS THE SAME FLAT TAN SLAB.** One shared roof material meant the biggest
   surface in frame at heli altitude was a field of identical brown squares.
9. **CARS AND TREES WERE TOY PRIMITIVES.** Cars were hard-edged boxes in saturated red/yellow/
   white; trees were saturated green cones on saturated green plates.
10. **THE SUN WAS OVERHEAD, SO DUSK HAD NO SHADOWS.** Sun at y=95 put every shadow under the
    tower it came from; the single strongest "this is sunset" cue was missing.

### What I changed
- **GROUND REBUILT (1).** New `groundTex()` — mottled earth with patchwork blobs, grain and
  field seams — on a 2600 m plane tinted to the local fog and given a fog-coloured emissive so
  it can never go black outside the shadow camera. The street skirt went EXT 4 -> 6 cells.
- **OUTER RING IS NOW REAL BUILDINGS (2).** That instanced mesh got a facade map + lit-window
  emissive map and a warm concrete tone.
- **LIGHTING REBALANCED (3).** Ambient cut to roughly half (`hemi` `p.hi*1.30 + night*0.70`,
  `fill` `0.80 + night*0.40`), key up to `p.si*2.15`, exposure 1.18, grade vignette 0.42 -> 0.36
  and saturation up. Facades now have a lit side, a shaded side, and the city has depth.
- **JET FIXED PROPERLY (4).** Sheet narrowed to 0.17 -> 0.55 m, alpha cap 0.20, a high-contrast
  grain breaks it into streaks, and the column now DISSOLVES as it falls instead of staying
  solid. Droplets 9 -> 14 a frame with a 2.6 m/s fan-out so the stream visibly spreads; the
  impact mist cone is much wider, much fainter, and the steam burst is 70/s.
- **SMOKE IS LIT SMOKE (5).** Base colour 0.30 + heat*0.10 warm-grey instead of 0.115.
- **FIRE LIGHT POOL (6).** 6 lights, range 62 m, decay 1.25, intensity `40 + heat*260`; the
  rooftop glow disc went 5+6.5 -> 8+11 m at higher opacity, and the flame cards grew ~15%.
- **KERB BAND (7)** is now `0x8e8779` concrete — it still draws the grid, it no longer glows.
- **ROOFS (8).** Four roof families (light gravel, dark membrane, tar ballast, rusted deck)
  picked per tower.
- **CARS AND TREES (9).** RoundedBox shells with dark glass cabins and a desaturated 9-colour
  paint list; trees are faceted icosahedron crowns in dark olive on a darker lawn.
- **SUN (10).** y 95 -> 58 and pushed further out — long raking dusk shadows across the streets.

### Still weak (start the next round here)
- **The mid-ground ground plane is still the weakest surface.** It is textured now but it is a
  huge, very dark, almost featureless band between the play area and the skyline. It wants
  visible street continuation, parked-car clusters and more lamp pools out there.
- **Roofts are still large empty planes at close range.** Four tones helped, but there is no
  helipad marking, no roof-edge shadow, no per-building roof detail beyond 1-3 AC boxes.
- **The sky is a flat gradient.** No volumetric cloud layer, no god rays, no sun shafts between
  the towers; at dusk that is most of the backdrop.
- **The camera is still too close at spawn** on some missions — the heli can fill a third of
  the frame — and the occlusion lift still pops.
- **Missions 2-13 have still never been played end to end.** This round changed lighting and
  exposure globally; night/storm palettes (`blue`, `storm`, `laststand`) have NOT been checked
  since the ambient cut and may now be too dark to play.
- **No heat shimmer, no rain-on-glass, no music.** The lose screen still lists numbers instead
  of showing the city you failed to save.
- **The tender is still only a refill** and ember storms are still a scripted timer.
