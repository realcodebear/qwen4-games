# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY** paper-cut canyons PLUS an endless mode, **THE DRIFT** — a stream of legs, each canyon
that ends streaming a new one in behind a wall of dust. Fly the stone, ride the thermals, scoop
embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion crows / kiln
fireballs / dust devils / cinder rain / THE BACKDRAFT / **THE ARC** / **THE CRUSH**, grab the caged
lanterns, and light the beacon. **Every canyon carries THREE BOUNTIES**; 3 stars + a letter rank +
a best score per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.
Useful test line: `node shot.mjs games/balloon/index.html 3 "eval:[window.__eb.startLevel(0,false)]" wait:2500`

## Old rounds, summarised
- **R1-R6** — unplayable demo -> a real game: flight model, camera, menus, juice, HUD, skins;
  then content (geysers, mills, gates, wisps), a beat-based course generator, instanced buttes.
- **R7 / R12 / R17 — three art-direction passes**: stone fBm + butte wall textures, the balloon
  rebuilt (lathe profile, gores, crown, cables, burner), cool accent moved into the light rig,
  instanced mesas, a cloud deck lit from below, every UI panel recut from fired clay.
- **R8 / R13 / R18 — three content passes**: crows, kilns, dust devils, cinder rain, caged
  lantern charms, THE BACKDRAFT, THE ARC, THE CRUSH; twenty canyons in all.
- **R9-R11, R15, R16 — readability, juice and feel**: readable rings, `#floorshade`, toasts out
  of the play area, one consolidated HUD panel, bloom + a custom grade pass, lethal stone with an
  ink outline, key-cap control row, a four-ember opening comb, ember magnetism, cast shadow.
- **R14 — fun and depth**: three named bounties per canyon that tick off live and become the
  stars, badges on the level-select card, risk-pays shaving, chain milestones, slow-mo catch.
- **R19 — ENDLESS DRIFT**: `buildDriftCourse(legNo)` streams a 1150 m canyon per leg, distance
  banked into `P.legOff`, per-leg escalation, sub-leg bonuses; ARC matrix fixed; night de-lavendered.
- **R20 — playthrough polish**: camera rewritten to a screen-space anchor (balloon 0.53 at the
  floor, 0.37 at the deck), burner moved into the open gap, juniper crowns, fit margin widened.
- **R21 — bugs / controls / feel**: cloud deck pushed behind the lane, PULL UP demoted to a slim
  bottom strip, scoring re-balanced (0.95 s cooldown), pops stack and cap, tutorial dies on first
  burn, burner a third bigger, plants pulled to dead scrub, the upper third given SOARERS and
  motes, level select rebuilt, lethal stone de-plastered.

---

## Round 22 (this round) — ART DIRECTION / DEPTH pass

### The 10 worst problems at the start of the round
1. **No aerial perspective.** Foreground slab, mid pillar and far mesa were all the same
   terracotta at the same value — the frame had no depth at all. Flagged in R17, R19, R20, R21.
2. **The trees were still Christmas trees.** Every plant in the game was a CONE (6-sided far
   stand + 374 flattened cones for the mid "junipers"). No amount of darkening fixes a cone.
3. **The 200 scattered scrub bushes were pure black lumps of coal** (albedo at 30% of the rock),
   littered right across the flight lane — the highest-contrast thing in every frame.
4. **The floor was one smeared tan wash** over the bottom third: the largest area on screen and
   the emptiest, with one blurry 512 px texture stretched across 900 m.
5. **The burner flame was geometry** — a hard-edged additive cone. It read as a lamp, not fire.
6. **The balloon envelope was the flattest thing on screen**: one striped ball, no lit edge, no
   separation from the rock behind it.
7. **Score pops landed on the toast banner** at the top of the sky and overlapped each other;
   the field was capped at five and pruned at 900 ms while the DOM lived 1000 ms.
8. **The bottom HUD was three unrelated strips** (bar at 50 px, hint at 26 px, a bare combo line
   bottom-right) floating over bare sand — UI debris, not an instrument panel.
9. **Checkpoints read as STREET LAMPS**: a 3.6-unit additive halo completely swallowed a 0.72-unit
   lantern, leaving a white ball on a thin dark post in every single level.
10. **Dust motes were big soft cream balls** (0.18-0.60 units at 30% opacity) hanging at the
    bottom of the frame like lit globes.

### What changed
- **REAL FOG (1).** `scene.fog` is now a proper aerial-perspective curve: a desaturated (max 26%
  saturation), slightly brightened haze colour mixed from the theme fog and the horizon sky,
  near 44 / far 250. The lane sits below `near` and is untouched; the mid layer takes ~27% and the
  far range ~55%. The baked fog lerps in `farCol` were halved to match, or the far range turned
  into a flat pastel slab. This is the single biggest change of the round — the canyon finally has
  a front, middle and back.
- **THE CONES ARE GONE (2).** A merged `snagGeo` — a wind-sheared trunk, seven leaning branches
  and fourteen twigs, ~20 low-poly primitives in one geometry — replaced both stands. The far
  stand is 54 snags, the mid stand 40 (down from 374 cone instances). They silhouette as bare
  desert cottonwoods, which is what an ember canyon actually has.
- **Scrub is scrub now (3).** Value raised from 30% to 72% of the rock, per-instance jitter,
  flattened to wind-combed mounds, and clustered against the far bank instead of scattered in the
  lane. Stones were darkened the same way — the pale end of the ramp was chalk-white confetti.
- **The floor has marks (4).** `groundTexture` gained 15 families of wandering wind ripples (lit
  crest + shadowed trough) and 54 cracked-mud polygons.
- **A NEAR FIELD (4, cont).** 120 wind-carved boulders and slabs from z=-7 to z=-21, sized
  0.5-3.1, half-sunk, casting shadows, in three value bands. This is the layer that was missing
  between the lane and the mid rock; it fills the empty band and gives the shot parallax.
- **THE FLAME IS A SHADER (5).** `FIRE_FRAG`: 4-octave value-noise fbm scrolling up the cone,
  domain-warped, eroded from the tip upward, with a white-hot -> orange -> ember temperature ramp
  keyed to distance from the nozzle and a two-sine flicker. Three shells (plume, core, sheath),
  three uniforms per frame, no allocation. The old per-frame random scale was removed — it made
  the plume strobe; the noise does the licking now.
- **The balloon has an edge (6).** A `BackSide` fresnel shell over the envelope: warm sun rim from
  the upper left, cool sky rim on the shadow side, and a warm bounce picked up off the sand below
  the throat. Additive, depth-write off, one extra draw call.
- **Pops (7).** Clamped to the 24-72% band (away from the toast), pushed consistently to the right
  of the emitter, collision window widened to match a 1100 ms DOM life, field capped at three.
- **ONE instrument dock (8).** `#dock` is a single fired-clay plate holding the label, the flight
  bar and the control strip; the combo read-out got the same plate. PULL UP moved above the dock.
- **Lanterns are lanterns (9).** Body 0.72 -> 1.02 with a stronger paper emissive, cap and post
  thickened and darkened, halo 3.6 -> 2.2 at half the opacity.
- **Motes are dust (10).** 0.10-0.30 units at 15% opacity, kept above 60% of the ceiling.

Verified with 19 screenshots at levels 1, 3, 5, 12, 18 and THE DRIFT, burning and coasting, plus
the start screen, the level select and the end panel: **zero console errors on every run.**

### Still weak — start the next round here
- **One rock family for every canyon.** `stoneTint` keeps a single warm sandstone for all themes,
  so DUSK and THERMALS are both monochrome red. A per-theme hue shift (cooler in the storm, more
  ochre in the amber) is still owed; the fog now gives the room to do it safely.
- **The rock has no surface detail at mid distance.** The stone map is tuned for the near slabs;
  at 60-100 m the buttes are clean flat facets. A second, higher-frequency detail map or a
  tri-planar blend would fix it.
- **The sky is still the weakest layer.** No sun disc, no god rays, and the cloud deck is big flat
  cream blobs with a hard lower edge. It is the last thing that reads as painted.
- **The dead `if(false&&idx===N)` block is STILL in `buildCourse`** — seven rounds now. Delete it
  first, before anything else.
- **THE BACKDRAFT is still a flat gradient rectangle** with a hard vertical leading edge; it needs
  a horizontal alpha falloff and a ragged crest.
- **No drift bounties / no star rating for endless mode**; bounties are still hand-authored;
  THE CRUSH monolith is still a stretched box; the leg transition is still a flat white flash.
- **The grade pass is heavy.** Corners go muddy in every frame and the near ground is flattened;
  a lift on the shadows and a slight desaturation of the mid tones would open the image up.
