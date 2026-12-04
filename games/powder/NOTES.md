# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers and chain spins/flips/grabs through slalom gates to hit the
star target before the timer dies. 6 mountains: open piste -> pine alley -> kicker park ->
foggy whiteout -> narrow tree chute -> night moonlight run.

- Hook in 10 s: you are already at 100 km/h with snow spraying off the board.
- Loop: gate line (+250) + trick score vs countdown; bail = tumble + -4 s; 1-3 stars from score
  targets + time bonus, best saved per mountain, `#all` unlocks, `#lvlN` / `#lvlNnear` debug hooks.
- Controls: <-/-> carve (board angle vs travel angle), ^ tuck, SPACE hold=ollie, in the air
  <-/-> spin, ^/v flip, SHIFT grab, R restart, Esc menu.

## Round history
- **R0 (factory)**: first build — heightfield mountain, instanced pines/rocks, slalom gates,
  kickers, ollie+air trick model, pooled particles, full menu/level-select/save shell.
- **R1**: full feel rewrite — real carve model, chase cam on the travel angle, landing grades
  (PERFECT/GOOD/SKETCHY/BAIL) + trick names + chain multiplier, one obstacle collider for ground
  and air, HUD rebuilt (progress rail, star pips, gate arrow), 900-1450 m mountains with kickers,
  powder bowls, mogul bands, audio cues, cinematic menu fly-by.

## R2 (this round) — art direction pass: "nothing may look placeholder"
### The 10 worst problems (as seen in 12 shot.mjs screenshots)
1. Everything was one desaturated blue-grey mush: grey-lavender snow, white sky, no key light,
   no colour temperature contrast. Read as a greybox.
2. The off-piste slope was a hard-edged blue band (vertex-colour ramp over 10 m) that looked
   like a texture seam.
3. Distant peaks were flat white 2D triangles floating with no base — pure paper cutouts.
4. Trees were flat green Christmas cones with no snow, tiny, identical.
5. The rider was a red capsule with two blue balls for hands and a green box scarf; the board was
   a dark sliver. No snowboarder silhouette.
6. Kickers were floating white styrofoam slabs with a visible gap under them.
7. The sky was a featureless white void — no sun, no clouds; ~45 % of the frame was empty.
8. Lighting was flat: no shaping on the snow, no shadow-side/light-side anywhere.
9. HUD was debug-like: a plain grey slider with white ticks, grey emoji chips, nothing styled.
10. Menus: level cards wrapped 5+1 with gradient placeholders, locked cards invisible, the title
    "POW**W**DER" gold letter read as a typo, the start backdrop was a murky dark wash.

### What I changed
- **Post pipeline**: EffectComposer -> RenderPass -> UnrealBloom (strength .2-.6, threshold 1.05,
  so only emissives glow) -> OutputPass -> a custom **grade pass**: per-level tint, saturation,
  cool shadow lift, highlight punch, vignette, film grain and a cheap radial speed blur that
  ramps with velocity/air. This alone kills the "flat prototype" look.
- **Lighting rig per mountain**: each LEVEL now carries `top/hor/sun/el/az/fogc/grade`. Low warm
  key sun (up to 3.1) + cool sky bounce + rim light + hemisphere; sun direction drives both the
  light and the sky billboard. Long soft PCF shadows rake the snow.
- **Sky**: richer 4-stop gradient, 46 painted cloud bands, per-level fog colour, and an additive
  **sun/moon billboard** placed along `sunDir` (depth-tested, sized/coloured per level) for bloom.
- **Snow surface**: new procedural height field -> albedo + **normal map** (coarse corduroy +
  wind-drift sastrugi + sparkle grains), normalScale .5, roughness .66. Vertex colours now bake
  fake hollow/crest shading from the height gradient; the off-piste cool-out is a 46 m ramp, so
  the boundary is invisible.
- **Peaks**: two rings (520 m / 1000 m), each a 2-cone massif with a snow cap and a snow gully,
  `fog:false` and hand-hazed toward the horizon colour so they keep form instead of vanishing;
  plus a huge snow "skirt" ring so the world never ends in void.
- **Trees**: real snow-laden spruce — 4 dark blue-green tiers, each with a wider flat white snow
  shelf, plus a snow mound at the base; varied hue/scale/rotation.
- **Rider rebuilt** (scale 1.3): dark deck + yellow top-sheet + red band + kicked tips, angled
  bindings with straps, two-segment bent knees, two-tone jacket with chest panel and hem, arms
  angled down/back with mitts, helmet + gold brim + goggle strap + metallic lens, 3-segment
  whip-able scarf, and a soft contact shadow so he is glued to the snow.
- **Kicker rebuilt** as a smooth curved quarter-pipe (procedural geometry, snow material), with
  packed snow side walls, a glowing lip bar + side rails and additive approach chevrons; the
  launch trigger was moved to the lip so it matches the art.
- **Gates**: emissive poles, a gradient **light curtain** between them (additive, animated),
  bigger beacon. Readable from 80 m.
- **HUD art direction**: frosted-glass piste rail with gradient fill + glowing rider dot, gate
  ticks that go green/red, glass chips with inner highlight and shadows, a new mountain-name chip
  top-left, glass speed pod and combo bar, pill-shaped hint bar.
- **Menus**: gradient title with a gold W, brighter backdrop (the fly-by mountain is visible),
  level select is a 3x2 grid of larger cards with a sky/snow/peak preview, greyed-but-readable
  locked cards, hover lift.

Verified with shot.mjs: start, level select, ride, tuck, carve, ollie+air+grab, mid-run,
night mountain, finish panel, restart, Esc — **no console errors**.

## Still weak (be honest — R3 starts here)
- **The near snow is still too clean.** The normal map reads at a distance but the first 15 m in
  front of the rider is a blank white sheet. Needs drift mounds/sastrugi geometry or decals near
  the camera, and visible powder-bowl shapes (still only a colour tint + flags).
- **Trees are still one silhouette** at one size class and are planted on flat banks; no
  variation in trunk/branch shape, no wind sway, no fallen logs or boulder clusters.
- **Composition**: ~40 % of the frame is empty sky on straights. The camera never dips or looks
  back at the rider on a big air, and there are no framing props (rocks, arches, cliffs) to break
  the horizon.
- **The speed lines are still world-space white streaks** on the snow (they read as scratches);
  the new radial blur in the grade pass is doing the real speed work now — the lines should go or
  be re-cut as camera-space streaks.
- **Level select previews are CSS gradients**, not real thumbnails of each mountain.
- **No landing aid in the air** (rotation dial / landing shadow ring), so grades are still guesswork.
- Trick scoring is still untuned against a human (scripted autopilot only); no diminishing returns.
- Sound is unverified by ear; no music or per-level ambience. No touch/gamepad controls.
