# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast. Fly eight paper-cut canyons,
scoop embers, dodge stone, light the beacon. 3 stars per canyon, best times + 4 balloon
skins in localStorage. `#all` unlocks everything, `#lvN` jumps to a canyon,
`#autoN` runs the dev autopilot (it prints WIN/LOSE — use it to re-check solvability).

## Round 1 — the game was unplayable; it became a real game
Flight model rewritten (ramped thrust, heat gauge instead of fuel, auto-lift assist after a
crash, 5 s launch grace), camera rewritten (corridor fit, lookahead, roll, shake, fov punch),
warning language (floor glow + PULL UP + beeps), levels 7 & 8 rebuilt on a one-idea-per-40-unit
lattice and verified winnable, first art pass (patchwork valley, rolling terrain, trees,
lanterns, soft cloud deck, parallax layers), juice (shockwave rings, envelope shards, hit-stop,
ember combo, win sequence), fuller HUD, skin selector, menus over a live attract camera.

## Round 2 (this round) — art direction pass: nothing may look like a prototype

### The 10 worst things I saw, shot by shot
1. **The stone read as wood planks.** Real bug: the masonry UVs were rescaled for indexed
   BoxGeometry (4 verts/face) but applied *after* `toNonIndexed()` (6 verts/face), so only
   2/3 of each face got scaled and the texture smeared into vertical grain.
2. **The stone was purple masonry**, not canyon rock: grey-lavender brick pattern, flat boxes.
3. **2200 cone "grass tufts" covered the valley like a cushion of yellow pins.** The single
   worst object in the game; it made every shot look like a debug scatter.
4. **The valley floor was a flat bright-green table** with a white plastic river ribbon and
   hard-edged field rectangles; no aerial perspective, so the bottom 40% had no depth.
5. **The cloud ceiling was a garland of identical bread rolls**, cut off by the top of frame.
6. **The mid-air clouds were grey pancakes** (instanced spheres seen edge-on) floating in front
   of the hills.
7. **Thermals/downdrafts were an almost invisible additive streak plane** — the level's main
   new mechanic had no visual language.
8. **The camera-locked foreground was a blurry brown smudge** across the bottom of every shot
   (looked like a dirty lens), and its "conifers" formed a black picket fence.
9. **The hero balloon was small** (~85 px) and the camera framed a corridor with lots of slack,
   so the middle of the screen was empty sky.
10. **The sun was never in shot** (fixed at `len*0.35`, so it sat off-screen on most levels),
    and the HUD chips/labels were flat dark rectangles with no hierarchy.

### What changed
- **Rock system rewritten.** Pillars are now hash-jittered, tapered, faceted columns (rooted
  ones flare at the base, hanging ones at the deck) built with `toNonIndexed` + planar UVs
  from the face normal, so the new **stratified sandstone texture** (horizontal bands, short
  fissures, speckle) always runs horizontally. Boulders get a per-instance squash so none of
  them reads as a ball. Collision boxes are untouched.
- **Valley floor now has aerial perspective**: vertex-colour bake on the ground mesh (cool and
  dark near the camera, melting into the fog colour at the horizon), `Fog` pulled in to 46–235,
  river/plough contrast reduced.
- **Grass pins deleted**, replaced by 200 dark hedgerow blobs and 70 small pale stones placed
  behind the play line — depth without noise.
- **Cloud ceiling rebuilt** from a new lumpy `cloudTexture` (solid core, flat bottom, shaded
  underside) in two undulating rows plus a thin warm under-edge, so the collision line still
  reads. Camera fit widened to `ceiling + 6.4` so the deck is never cropped.
- **Mid-air clouds are soft billboards**, and the **sun is a camera-locked 4-sprite bloom**
  (disc + two halos + wide glow) that is now always near the horizon in shot.
- **Thermals rebuilt**: a new `columnTexture` shaft (feathered sides, chevrons pointing the
  way the air moves, faded ends, additive) **plus 26 drifting motes per column**, animated and
  culled by distance. A downdraft is now unmistakable from 60 units away.
- **Balloon is 1.25x** (R_ENV 2.15, BASKET_DROP 4.25, ember pickup 2.7 to match), camera lead
  trimmed to 7.2 — the hero reads at a glance and the corridor still fits.
- **Foreground re-cut**: two-tone ridge, round copses, warm rim light, darker and lower.
- **HUD**: serif level ribbon, gradient chips with a gold top hairline, a `BURNER` label on the
  heat gauge (it flashes red when cold), and a legible plate behind the flight-path label.

### Still weak (start the next round here)
- **The stone is still too orange in the `warm`/`amber` themes** — the sun tints the strata
  salmon. Consider a per-theme rock tint or a cooler base colour.
- **No mid-air set pieces** (unchanged from round 1): no moving platform, cave interior or
  collectible chain that changes the route. The heat gauge is still barely felt.
- **The ground is still decorative.** Nothing you can touch, no landing pads, no ground hazard.
- **Balloon model is still basic**: a smooth sphere + a cylinder basket. No burner frame, no
  wicker texture, no sandbag, no gore seams; the flame is a single cone.
- **Sound is thin** (burner hiss, blips, crash): no wind that responds to speed, no thermal
  whoosh, no music bed. No pause — ESC still dumps the run.
- **The menu card still covers the balloon**; the attract camera never shows an obstacle.
- Levels 1-4 are still samey once you have the rhythm; the curve 1→4 is gentler than 5→8.
