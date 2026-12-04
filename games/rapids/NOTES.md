# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, HUD shouts "STROKE x7", the next-side paddle button
glows so the rhythm is learnable in 2 strokes.
**Core loop:** 8 rivers, 60-120 s. Thread slalom gates (+150), grab current boosts (+40), near-miss
rocks (+25 CLOSE!), hop logs (+60 AIR), dodge rocks/whirlpools/banks (3 hull hearts), reach the
finish arch before the clock dies. 1-3 stars (3 = every gate, zero crashes), best score in
localStorage, next river unlocks, `#all` opens everything.

## Structure
- `games/rapids/index.html` — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated `ribbon()` (water strip + banks). `ribbon(z0,z1,step,profile,colorFn,attrFn)`
  now optionally bakes an `aEdge` attribute (0 = mid-stream, 1 = bank) used by the water shader.
- **Water = custom ShaderMaterial**: vertex waves + analytic normals, depth ramp (deep centre →
  shallow banks), 3 scrolling fbm layers for downstream flow, bank foam, whitewater ribs, crest
  highlight, fresnel sky reflection, sun glitter, manual fog. All weather palettes in `WEATHER`.
- Sky = one ShaderMaterial: gradient + horizon haze + sun glow + drifting fbm clouds + stars
  (night) + lightning flash uniform; plus a tight core/halo sun sprite pair.
- Post: EffectComposer → RenderPass → UnrealBloom → custom grade (vignette, saturation, warm tint,
  boost radial speed-streaks + chromatic aberration, damage red rim, film grain) → OutputPass.
- Obstacles: rocks (foam collar), bark logs w/ end-grain + knots, whirlpools (spiral decal + funnel
  cone + glow rim), boost pads (chevron runway + halo), gates (yellow arch + numbered banner +
  buoys + pennants + glowing water line), start/finish arches.
- Decor: instanced trunks, 3-lobe broadleaf canopies, conifer tiers, bushes, waterline reeds,
  pebbles — all with per-instance HSL variation (`vary()`).
- Pooled particles/rings(soft ring texture)/float-text; Web Audio SFX; screens: menu (blurred live
  demo) → level select → play → win/lose; pause on P. `window.DBG` for testing.

## Round 1 — bugs, controls, camera, game feel
Menu never showed on boot; start banner blocked the camera; stroke rhythm was invisible (added the
◀▶ pads); foam collars were underwater; no progress readout (added the top bar + gate arrow);
abrupt start (added GET READY→GO); static camera on bends; gates read as floating planks; win/lose
popped instantly; misc (whirl range, hull clamp, near-miss bonus, boost vignette).

## Round 2 (this round) — art direction overhaul
Played ~20 screenshots first. The 10 worst problems and the fixes:
1. **Water was flat plastic cyan** (a smeary canvas texture on MeshStandardMaterial). → Replaced
   with the custom shader above: depth ramp, flowing fbm streaks, bank foam, whitewater, fresnel
   sky reflection, sun glitter, waves with analytic normals.
2. **No rapids anywhere** — the river read as a canal. → Whitewater ribs + crest foam in the shader,
   denser/streakier foam noise, deeper colour palette per weather (all 5 weathers re-tuned).
3. **Banks were 3 hard flat bands on huge triangles.** → New 10-point profile, noise-displaced
   heights, 4 m rows, per-vertex mottling, a wet-shore band, and a procedural mottled ground texture
   multiplied over the vertex colours; per-weather sand/grass/rock palettes.
4. **Trees/bushes/rocks were identical green blobs.** → 3-lobe broadleaf canopies, conifers,
   bushes, waterline reeds, pebbles; per-instance colour jitter; rock + bark canvas textures.
5. **Sky was a flat gradient with a blown-out sun blob.** → New sky shader (haze, clouds, stars,
   lightning, tight sun glow) + a small core/halo sprite; the huge white bloom is gone.
6. **No post-processing at all.** → Bloom + grade pass (vignette, saturation, warm/cool tint, boost
   speed streaks + chromatic aberration, damage rim, grain), weather-driven bloom strength.
7. **Raft/crew/paddles looked broken and the shadow was a black disc.** → Paddle/blade alignment,
   crew bob, brighter materials, camera lowered (5.3→4.35) so the composition is river-first.
8. **Wake was two dotted lines.** → New turbulent V-trail texture (stern churn, Kelvin arms, bow
   wave), speed-scaled; splash rings got a soft ring texture (the old hard white donut is gone).
9. **Gates read as red/white finish planks; whirlpool was faint; logs were sticks; boosts small.** →
   Arched gates with "GATE n" banners, banded buoys, pennants and a glowing water line; whirlpool
   resized to the real danger radius with a dark funnel + thick spiral arms; logs got bark, end
   grain and knots; boost pads became chevron runways with halos.
10. **HUD/menu were generic dark boxes.** → Themed chips with captions (RIVER/GATES/TIME/SCORE/
    BOOST), START–FINISH progress bar, key-labelled paddle pads, gold combo, blurred live demo
    behind a lighter menu scrim, restyled level cards, panels and buttons.

Also fixed while shooting: pebbles/logs rendered near-black because the new maps multiplied the
old dark base colours; conifers read as black triangles; ambient raised +0.14 so shaded sides are
not crushed; damage flash no longer paints the whole screen red.

## Still weak (honest, for round 3)
- **Terrain silhouette is still smooth**: the banks are one continuous ribbon, so from low angles
  they look like a paper fan. Real shape (boulders jutting into the channel, side-channels, rock
  walls, a drop/waterfall section) is still missing — the biggest remaining upgrade.
- **The dawn sky is grey-lavender rather than a sunrise**; cloud contrast is subtle and lightning
  is wired but never fires. No rain splashes on the water, no god rays.
- **Trees are still stylised blobs**; no wind sway, no per-tree LOD, no autumn/snow palettes.
- **Whirlpool still can't capsize you** — it only pulls and eats boost; no mash-to-recover flip.
- **No music**, no touch controls, and the log hop window is still tight with no telegraph.
- **Stars are gate/crash based only** (no time medal); difficulty curve is still script-tuned and
  untested by humans — levels 6-8 may be too fast.
- Wake quad is a single flat texture; a scrolling/animated wake or a real bow-wave mesh would sell
  speed better at high boost.
