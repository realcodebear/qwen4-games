# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed. The pendulum is the character: heavy loads swing wide, slow you and
give you a boost if you pump the swing. 8 shifts, escalating wind, 1-3 stars by time left.

## Round 1 — bugs, controls, camera, game feel
Camera rebuilt to follow the magnet at ~20 m; crane rebuilt as a real gantry (rails along Z, lattice
girder along X, no girder-shaped ground shadows); one-button SPACE that always does something; ground
reticle + landing dust + slam + chain-combo bonus time; truck bed made an obvious goal; all 8 levels
retuned so level 1 is winnable; pause, final-load grace, best-kg per level, level grid with stars.

## Round 2 (this round) — art direction / visual quality
10 worst problems seen in the 8+ screenshots at the start of the round:
1. **One flat hue**: dirt, sky, hills, scrap and crane were all the same rust orange — it read as a
   clay prototype, with no value or temperature separation anywhere.
2. **The girder was a solid brown slab** slicing diagonally over the top third of every frame.
3. **The sky was a 3-stop gradient** with no sun, no clouds; the horizon was a hard orange band.
4. **No image-based lighting**: every metal was matte plastic (envMapIntensity did nothing).
5. **No post-processing**: no bloom on the glowing magnet/bed/beacon, no vignette or grade; the image
   looked like a raw viewport render.
6. **The ground was a 256 px tiled patch on a 160x110 plane**: no detail at 20 m, visible flat
   repetition, and the plane edge showed against the sky.
7. **The trolley floated detached below the girder** with its operator cab hanging in mid-air, and the
   whole crane sat 1.4 m higher than the rail geometry implied.
8. **The truck was 6 boxes** (a green tub on a plank) with white "comb" ribs; no cab detail, no lights.
9. **Scrap was 30 identical flat-shaded boxes** in a bare yard — no heaps, no wear, unreadable scale.
10. **HUD/panels were default-ish rounded rectangles** with 2 px orange borders; the progress bar was an
    empty grey tube and the prompt had no key affordance.

Fixed:
- **Post FX chain**: EffectComposer → RenderPass → UnrealBloom (0.48/0.88) → OutputPass → custom
  finish ShaderPass (split-tone warm highlights / cool shadows, vignette, chromatic aberration that
  spikes with camera shake, film grain, black lift, mild contrast). Impact flash uniform on slam and
  on every delivery.
- **Sky rewritten as a shader**: 4-stop golden-hour gradient, real sun disc + inner bloom + broad
  glow, two octaves of drifting value-noise cloud bands lit from below, horizon streaks.
- **IBL**: the same sky baked to an equirect canvas → PMREMGenerator → `scene.environment` (0.72), so
  chrome, glass and painted metal now reflect a sunset.
- **Lighting rebalanced** for a warm key (2.45) + cool blue fill (0.85) + rim (0.75) + hemisphere;
  exposure/ACES retuned. Shadows get normalBias so thin girders stop acne-ing.
- **Palette discipline**: dirt desaturated to a grey-tan, cool blue shadows, one saturated accent per
  gameplay element (magnet red-orange, truck green, reticle cyan, hazard yellow).
- **Girder is now an open lattice**: 4 slim chords, instanced diagonals + posts, rungs, a rail track on
  top and hazard-striped end trucks with wheels. The sky shows through it.
- **Crane geometry corrected**: rails at RAIL_Y, bridge/anchor/trolley heights derived from constants
  (BRIDGE_Y/ANCHOR_Y/TROLLEY_Y), cable lengths retuned (11.9 / 4.3) so the magnet still reaches the
  dirt; the operator cab hangs from hangers behind the magnet with glass, roof and a blinking amber
  beacon (emissive + point light).
- **Truck rebuilt**: rounded-box cab, chrome grille/bumper/stacks, emissive headlights, glass band,
  fuel tank, rimmed wheels, corrugated bed, hazard tailgate, plus a painted bay decal on the ground.
- **Ground**: 512 px dirt with patches, grit, gravel and tyre ruts, tiled 58x on a 500 m plane (no
  edge in frame), plus oil-stain decals scattered in the play area.
- **Scrap**: shared procedural wear/rust map on every item, per-type colour + roughness/metalness
  (steel cans, orange drums, teal doors, cream fridges, engines, axles), 1.3x scale for readability,
  random resting rotations, and a dirt mound under every heap so the yard reads as a scrapyard.
- **Magnet**: ribbed body, cooling fins, shackle, cap, hazard ring with emissive coil, red lamp.
- **HUD redesigned** as industrial steel plates (hazard-stripe edge, clipped corners, inset highlight)
  for SHIFT / ON THE MAGNET / WIND, a big timer plate that turns red under 15 s, a segmented glowing
  load bar, and a prompt pill. Panels and level grid got the same treatment (hazard top bar, cut
  corners, uppercase tracking).
- **Atmosphere**: 260 pooled ambient dust motes drifting through the low sun; distant scenery replaced
  with two haze-layered ridge rings + silos + portal cranes + stacks on the skyline.
- **Containers** (the flat colour blocks that filled levels 4-8) got a corrugated + rust-bleed canvas
  texture, metalness and a muted palette.
- **Bug found by shooting level 8**: `wx/wz` were used instead of `windX/windZ` in the wind-streak
  update, so *every level with wind threw a ReferenceError every frame* (4-8 were unplayable). Fixed.

## Still weak (honest, for round 3)
- Still a warm scene: the *ground* is better but mid-distance objects and the hills remain one
  family; a stronger cool shadow pass (or a cheap SSAO/GTAO) would add the missing depth.
- The hazard-striped end trucks are big pale yellow slabs whenever the camera reaches the runway end.
- The magnet is dark red against dark dirt; it needs a brighter key accent (e.g. a light pool under it
  when energised) to always be the focal point.
- Delivery aim is forgiving but a released load still tumbles unpredictably when off-centre.
- Scrap shapes are still primitive (boxes/cylinders); doors and fridges could use panels/handles.
- No touch/gamepad support; audio still untested by ear (headless).
- Foreground (bottom ~25% of frame) is often bare dirt when the magnet is away from the heaps.
