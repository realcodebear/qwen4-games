# Harvest Day - round notes

R1 start screen, fences, collisions, mud, wheat rebuild, grain economy, barn
guidance, minimap, day timer + ranks, driving feel, audio, camera re-tune.
R2 full art pass (ACES + bloom, brighter wheat, stubble, chase cam, skies,
mountains/clouds/trees/pond/windmill, glassmorphism HUD). R3/R4 campaign with
shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups,
per-level goals and clocks. R5 slim stalks, bigger plots, sky/fog matched,
neighbour farms + hedgerows. R6 camera rebuilt, tuft v2, own stubble mesh,
steering authority. R7 material pass, riding shadow box, tuft v3, GL-point dust
pool, tilled soil texture, HUD tightened. R8 crows (a moving hazard), night
stage + headlights + fireflies, 4 new levels (14 total), level-start beat,
wheat rebuilt as a canopy, darker stubble, crow HUD row + minimap dots.

## Round 9 (this round) - focus: fun, depth, readability
Playtested with 13 screenshots: menu, level select, intro swoop, first seconds
of driving, turning, mid-level, overview, level 5 with the flock, sunset, night.

### The 10 worst problems at the start of the round
1. **A cut swath was a bare brown trench.** Nothing was left lying on the
   ground, so two minutes of work looked like *less* wheat, not a harvest.
2. **Golden sheaves rendered as tall white poles** stuck in the field. The
   additive light pillar was opaque-looking and read as a bug, not a pickup.
3. **The goal bar sat at 0% for the first half of every level.** Grain in the
   tank was invisible on the goal meter, so the main objective gave no feedback
   until you reached the barn 60 m away.
4. **Crows were unreadable** - small black darts, no light on them, invisible
   against dark cut soil.
5. **"PECK!" popups were pale pink** with a weak outline: unreadable over gold.
6. **The chase camera was too low and too tight**: you saw the back of a green
   box and never the swath you were laying or the crop ahead.
7. **Field-cut progress had no celebration** - only a thin HUD bar moved.
8. **Night was murky**: the crop went olive and everything turned grey.
9. **Loads were never shown**, so there was no sense of "that was my third
   load" and no reward rhythm across a level.
10. **The windrow/canopy had no tonal separation** - the wheat, the soil and
    the cut ground were all within a few percent of lightness.

### What changed
- **NEW: a windrow system.** Every cell the header cuts now leaves a low
  faceted straw mound (one extra InstancedMesh, `windMesh`, icosahedron +
  offset clump, ~40 tris/cell, no shadow pass). Consecutive passes join into a
  continuous golden ridge, so the swath you have laid is instantly readable
  from the chase camera and the plot visibly changes as you work. Crow pecks
  leave the same ridge, so stolen crop is visible too. Deterministic per-cell
  yaw/size so it looks hand-laid, not tiled. Colour pushed to a warmer, darker
  gold (H .10-.12, L .29-.42) so it separates from both crop and soil.
- **Sheaves rebuilt.** The 16-unit additive pillar is gone. A sheaf is now a
  real bundle - 9 leaning stalks, a core, a red twine torus and a grain ear -
  plus two crossed quads with a canvas radial-gradient halo (additive, no
  depth write). It reads as a glowing pickup instead of a white post.
- **Goal meter now always moves.** A hatched ghost segment
  (`#goalGhost`) shows delivered + grain currently in the tank, over the solid
  delivered fill, and the goal line appends the load count.
- **Milestones.** 25 / 50 / 75 / 100% of the plot fires a big popup, a chime,
  hit-stop, camera shake, a straw burst and a score bonus (400/900/1400/2500).
- **Crows**: instance scale 1.6 -> 2.05, lighter wing material, and a new pale
  belly InstancedMesh so the silhouette breaks against dark ground. `.pop.bad`
  is now white with a heavy red outline.
- **Camera**: CAM_Y 15.6 -> 17.4, CAM_D 21.5 -> 23.5, CAM_A 15 -> 19, look
  height 3.8 -> 3.0. You now see the header, the swath and the standing crop.
- **Night** lifted: sun 0.62 -> 0.85, hemi 0.5 -> 0.78 with a warmer ground
  bounce, so the crop is gold and not olive under the headlights.

### Still weak (start the next round here)
- **The core loop is still "drive in a straight line for two minutes".** There
  is exactly one moving hazard (crows). A rival tractor on the dirt road, a
  runaway hay trailer, or a wandering bull would add the missing variety.
- **No reason to replay a finished field.** Best score/time is stored but there
  is no medal chase, no daily challenge, no "beat your own run" ghost.
- **The combine still reads as a green box from behind.** The cab, grain tank
  and auger do not silhouette; a taller, narrower cab + a visible full tank
  would fix it.
- **Boulders are still flat grey litter** and the triangle headland still has
  no fence or hedge along its cut edge.
- **No windrow *ridge* on the headland turns** - the U-turns leave a gap in the
  swath pattern that looks unfinished.
- **The grass outside the fence is a flat untextured green** and the plot is a
  small island in a lot of empty ground; neighbouring fields are far away.
- **Sound mix is still unverifiable headless** (engine, chop, chime, alarm all
  exist but nothing has been heard).
- **Auto drive is still the only way to see the whole pattern**; there is no
  "next row" guide line drawn on the crop for the player.
