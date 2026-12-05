# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls, armoured **shellbacks**,
tunnelling **sandworms**, floating **tide jellies** and healing **reef medics** attack your sandcastle;
you place sand walls, bucket cannons, beachball mortars, shade parasols, sun ray lenses and crab traps.
Fixed self-framing orbit camera over a fully 3D island. 15 beaches + an **Endless Tide** bonus mode.

- Core loop: 15 beaches (3-6 waves), shell economy, 3 tower upgrades, 1-3 stars by castle HP,
  gold badge at 100%, Endless mode with a saved best tide + score.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, beam, sx, setel, **surf**,
  draft, power, ring, rings, zoom).

## Rounds before marathon-sandcastle-R12 (summary)
- **R00-R02** built the game: 6 tower types, wall-blocking AI, predictive lobs, pooled particles /
  chunks / rings / floats / HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop;
  then camera rig, ghost footprint + keep-out, art direction (shader ocean, sand + bump map, PMREM
  env, ACES, sky dome, signboard HUD).
- **R03-R06** content + camera: shellback, sandworm, sun ray beam, crab trap, beaches 9-12, unlock
  curve, score/medals/GOLD, mission strip, ambience; real terrain mesh, sea depth ramp, end screens,
  camera rewrite (ellipse fit + `setLift`), HUD declutter, title screen rebuilt.
- **R07** coast wobble shared with the sea shader, dunes, islets, fog fixed (islet-only).
- **R08** tide jelly, reef medic, beaches 13-15, ENDLESS TIDE with `genWave`, instanced boulders /
  sea grass / driftwood, trap warning stakes, `airOf(e)`.
- **R09** tide powers (Q Tidal Wave / E Sand Mend), 3-card tide gift draft (12 perks), wave
  escalation + FINAL WAVE + king crab sting, camera refit, damage numbers, castle damage state.
- **R10** enemy models rebuilt into real crabs/hermits/worms/jellies/medics.
- **R11** bug + feel pass: shared geometry cache (no per-spawn allocation), rings lifted onto the
  terrain and made thick, Tidal Wave rewritten, combat feedback (numbers, sparks, muzzle bursts),
  two-tone crabs, tighter separation, lighting contrast, warm burrow shafts, wheel/`Z` zoom,
  cursor states, pulsing build spots, SVG draft icons, beach 1 retune.

## Round 12 (this round) — ART DIRECTION: the ocean, the beach, the light
The whole round was spent on the two things that fill 80% of every frame: the water and the sand.
The game was *readable* before and *pretty* nowhere.

### The 10 worst things I saw at the start of the round (screenshots + shader)
1. **The island sat in a milky halo, not on a beach.** Three gaussian "breaker" rings with widths
   of 1.1-2.7 units, all at once, plus a 1.25-wide wash and a 0.7 lace, covered the entire lagoon in
   white. `DBG.surf` + a greyscale `col.r` dump proved it: the water's red channel was ~1.0 from the
   sand out to d≈25.
2. **Hard-edged white quadrilaterals floating on the water** (title screen and every gameplay frame).
   `h21()` multiplied the raw world coordinate by 311.7 before `fract()`; at d=40 that is ~150k where
   float32 spacing is ~0.01, so the hash quantised and every high-exponent noise term (`pow(...,20)`,
   `pow(...,38)`) became blocky white plates.
3. **"Distant islets" were bright green half-spheres at r=45..84** — flat green discs glued to the
   water, the ugliest object in the frame. My first replacement (sand cays at r=68..110) was worse:
   a 12-unit cay at r=68 subtends ~550 px.
4. **8 cloud groups (3-6 white spheres each) at r=55..110, y=22..36.** The play camera is pitched 37°
   down and the sky dome is never in frame, so the clouds rendered as huge soft white smears over the
   open sea — and cost ~40 draw calls to do it.
5. **One pale value everywhere.** hemi .56 + sun 2.55 + rim .5 + bounce .62 + bounce2 .34 + env: the
   sand, the sea, the castle and the crabs all sat at the same brightness. Nothing had shape.
6. **The water depth ramp went pale→blue in 3 units**, so almost the whole frame was one flat mid-cyan.
7. **White text straight onto pale sand.** The build hint and the "Build now — wave 1 in 10s" sub-line
   were unreadable; same for damage numbers (soft drop shadow, no outline).
8. **The draft panel could stay open underneath the win panel** — the last wave clearing into the gift
   draft while the castle holds left the perk cards and the RETRY / Next Beach buttons overlapping.
9. **The sand was flat cream** — texture repeat 30 across a 46-unit island with `DRY 0xffe6b0`, so the
   beach read as a paper plate with no grain and no colour.
10. **Draw calls were 250-370 in a busy wave** with ~40 of them spent on invisible clouds.

### What changed
- **Ocean shader rewritten.** Depth ramp now runs shoal → lagoon → reef → deep → far over 30 units
  (wide saturated tropical shelf, dark channel past the shelf), a new `band()` gaussian is the *only*
  foam primitive, two narrow breakers instead of three wide ones, sparse broad whitecaps instead of
  milky patches, caustics in the shallows, and the haze pushed from `30..72` to `52..135` so it stops
  bleaching the middle of the sea. Sea alpha near the shore raised 0.70 → 0.86 so surf is not diluted.
- **Hash fixed** (`mod(p,97)` + small multipliers). Every noise octave in the water is smooth now and
  the white plates are gone for good.
- **New surf ribbon system** (`SURF`): two ribbons laid along the real coastline at sea level, with
  per-vertex `y = max(SEA_Y, terrainY+0.05)` so they ride up the wet sand instead of floating or
  sinking. Procedural lace canvas textures (tileable, drawn 3× across the seam), counter-drifting UVs
  and a breathing opacity. This is what finally gives the beach a visible waterline.
- **Islets and clouds deleted.** The horizon is now the sea shader's haze and whitecaps. 19 islet
  meshes + ~40 cloud meshes gone; `DBG.surf('sea'|'i'|'o', bool)` replaces them for testing.
- **Lighting/contrast pass**: hemi .56→.40, sun 2.55→3.05 with a warmer key, rim .5→.30, bounce
  .62→.30, bounce2 .34→.16, exposure 1.0→0.94. Shadows read, the sand is warm, the water is blue.
- **Beach**: stronger wet-sand band shifted seaward, a new dark teal `TROUGH` ring just past the tide
  line (the foam needs something dark to sit against), sand vertex colours warmed and darkened
  (`0xffe6b0/0xe4bc7e` → `0xfce3ae/0xdcb178`), texture repeat 30→52, bumpScale .5→.85.
- **HUD**: `#hint` and `#sub` moved onto dark glass pills with borders (readable over sand), damage
  numbers got a hard `-webkit-text-stroke` outline.
- **Bug**: `winLevel()` / `loseLevel()` now `closeDraft()` first.

### Still weak (honest list for round 13)
- **Draw calls are the big one and it got worse, not better: 749 in an 8-crab wave on beach 8.**
  Every crab is still ~25 separate meshes and the decor/props were never merged. Merging each foe
  into one geometry per kind (or instancing the crowd) is still the outstanding win — R11 promised it,
  R12 spent the time on the ocean instead.
- **The sand is still flat.** The texture repeat and vertex colours helped, but there is no real
  relief: the dunes are 0.5-1.5 units and the build ring is deliberately flat, so from this camera
  the beach reads as a smooth disc. A displaced/normal-mapped shore band and some scatter (shells,
  footprints, wet-sand specular streaks) would do more than any colour tweak.
- **The far water is a smooth gradient.** It needs a horizon: at this camera angle the top of the
  frame is open ocean with no sky, no land and no cloud, so the composition has no top edge.
- **Crabs, hermits and the medic still read as plush blobs**; only the shellback and worm have any
  silhouette. No x-ray/fade for the castle when a crowd reaches it.
- **The end screens are the least art-directed part of the game** — a cream card on a heavily dimmed
  scene, and the win panel's "Take 60 shells instead" button is a muted yellow that looks disabled.
- **No music**, and the ambience bed does not react to the wave.
- Endless ramp numbers are still untested guesses; the draft perk curve is still unplaytested.
