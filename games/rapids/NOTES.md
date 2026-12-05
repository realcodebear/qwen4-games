# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, HUD shouts "STROKE x7", the next-side paddle button
glows so the rhythm is learnable in 2 strokes.
**Core loop:** 11 rivers, 60-120 s. Thread slalom gates (+150), grab current boosts (+40), ride a
**kicker wave** into the air through **star tokens** (+120, BIG AIR on landing), grab **supply
crates** (hull repair / +250), near-miss rocks (+25 CLOSE!), hop logs (+60 AIR), dodge rocks /
whirlpools / **drifting logs** / banks (3 hull hearts), reach the finish before the clock dies.
A whirlpool can **capsize** you — mash A/D to right yourself. 1-3 stars (3 = every gate, zero
crashes), best score in localStorage, next river unlocks, `#all` opens everything.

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
- Hazards: rocks (foam collar), bark logs w/ end-grain + knots, **drifting logs (oscillating, orange
  marker + pennant + moving foam collar)**, whirlpools (spiral decal + funnel + glow rim),
  **kicker waves (wedge + foam crest tube + chevron telegraph)**, **star tokens**, **supply crates**,
  boost pads (chevron runway + halo), gates (arch + numbered banner + buoys + pennants + water line),
  start/finish arches.
- Terrain: 10-point bank profile scaled by a per-level canyon factor `CL` + an instanced shoreline
  boulder belt (some rocks jut into the channel), then instanced trees / conifers / bushes / reeds /
  pebbles with per-instance HSL jitter.
- `window.DBG` test hooks are getters as well as functions, so `eval:DBG.r1` in shot.mjs fires them.
- Decor: instanced trunks, 3-lobe broadleaf canopies, conifer tiers, bushes, waterline reeds,
  pebbles — all with per-instance HSL variation (`vary()`).
- Pooled particles/rings(soft ring texture)/float-text; Web Audio SFX; screens: menu (blurred live
  demo) → level select → play → win/lose; pause on P. `window.DBG` for testing.

## Round 1 — bugs, controls, camera, game feel
Menu never showed on boot; start banner blocked the camera; stroke rhythm was invisible (added the
◀▶ pads); foam collars were underwater; no progress readout (added the top bar + gate arrow);
abrupt start (added GET READY→GO); static camera on bends; gates read as floating planks; win/lose
popped instantly; misc (whirl range, hull clamp, near-miss bonus, boost vignette).

## Round 2 — art direction overhaul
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

## Round 3 (this round) — NEW CONTENT + the 10 worst problems
Shot ~20 screenshots first (menu, first seconds, gate, whirlpool, rock, hop, every weather, win,
lose). The 10 problems and what I did:
1. **8 rivers that all felt the same** → 3 new levels (8 Eddy Run, 9 Falling Water, 10 Ghost Gorge,
   11 The Maelstrom), old 7/8 re-tuned, and every level card now lists its features.
2. **Hazard set had no new ideas** → three new content types with their own art, SFX and VFX:
   **drifting logs** that sweep across the channel (hop them or eat a heart), **kicker waves** that
   launch the raft (BIG AIR bonus scaled by airtime), **star tokens** strung through the air after
   each wave (+120) and **supply crates** that repair the hull or pay +250.
3. **Whirlpools were harmless** → sitting in the eye now **capsizes** the raft: it rolls over, the
   HUD shouts "MASH! n / 6", alternating A/D rights it (+80) or the 3.2 s timer costs a heart.
4. **The kicker read as a white plank** → rebuilt geometry (steeper wedge, side walls, foam crest
   tube, orange lip, flag poles) + a chevron telegraph runway painted on the water in front.
5. **Star tokens were washed-out white blobs** (additive) → new canvas star (gold gradient, dark
   outline, small glow), normal blending, bob + tilt animation.
6. **The "sunrise" sky was grey-lavender** → warmer dawn/sunset palettes, a `uWarmSky` sky term
   (warm horizon band + stronger sun bloom) and a sunrise gradient exponent that keeps peach low.
7. **Banks were a smooth paper fan** → per-level canyon factor `CL` (1.0 / 1.25 / 1.55) scales the
   outer profile and a new instanced boulder belt breaks the shoreline, some rocks jutting in.
8. **The wake quad sat to the right of the raft** → geometry pre-rotated flat with flipped UVs, only
   `rotation.y` set; it now trails dead behind the hull and scales with speed.
9. **Damage flash painted the whole screen pink** → edge-weighted radial gradient + faster fade.
10. **Camera showed ~40% dead sky and a tiny river** → raised (4.35→5.5), pulled back, looks
    20-32 m ahead; plus more whitewater in the water shader and 3 chevrons per boost pad (was one
    huge white X).

Also fixed while shooting: the MASH banner stayed up forever after a level change (reset in
`startLevel`), drifting logs were pale blonde planks (darker bark, bigger marker + pennant),
obstacle reset now clears every list generically, DBG getters let `eval:DBG.r1` fire in shot.mjs.

## Still weak (honest, for round 4)
- **No new game mode.** An endless checkpoint Gauntlet (timer refilled by gates, streamed chunks)
  was scoped and not built — the biggest remaining "one more try" win.
- The kicker still reads a little flat from the follow camera; it wants a curved crest, spray along
  the lip and a shaped landing splash.
- Banks are still one ribbon per side: no side-channels, no rock walls meeting the water, no
  waterfall/drop section — the terrain silhouette is better but still one profile.
- No music, no touch controls, no wind sway on trees, and the drift-log telegraph is a marker rather
  than a warning line on the water.
- Stars are still gates/crash based (no time medal); the curve is script-tuned and untested — levels
  8-11 add several ideas at once and may be too hard on a first run.
- Water still lacks rain splashes, mist/god rays and an animated scrolling wake.
