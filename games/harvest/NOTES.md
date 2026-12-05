# Harvest Day - round notes

R1 start screen, fences, collisions, mud, wheat rebuild, grain economy, barn
guidance, minimap, day timer + ranks, driving feel, audio, camera re-tune.
R2 full art pass (ACES + bloom, brighter wheat, stubble, chase cam, skies,
mountains/clouds/trees/pond/windmill, glassmorphism HUD). R3/R4 campaign with
shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups,
per-level goals and clocks. R5 slim stalks, bigger plots, sky/fog matched,
neighbour farms + hedgerows. R6 camera rebuilt, tuft v2, own stubble mesh,
steering authority. R7 material pass, riding shadow box, tuft v3, GL-point dust
pool, tilled soil texture, HUD tightened. R8 crows, night stage + headlights +
fireflies, 14 levels total, level-start beat. R9 windrow mounds, real sheaf
models, goal ghost segment, cut milestones, brighter night, wider chase cam.
R10 windrow rebuilt as a snapped swath, crop regraded, open grain tank, auto
drive stall watchdog, 7-unit headland, grass cleaned up, honest goal meter,
faster machine and clock. R11 cut/swath readability, drill rows, banner+popup
split, sunset regrade, off-field penalty, combine rear built out, live medal
chase chips.

## Round 12 (this round) - focus: visual quality and art direction
Reviewed with 17 screenshots: menu, first seconds of play, several drives,
follow/overview, day/sunset/night, the barn approach, auto drive, the win
panel and level 5.

### The 10 worst problems at the start of the round
1. **The crop was a sheet of confetti.** Per-plant colour jitter of +-0.045
   lightness on 4096 clumps destroyed every large-scale read: from the chase
   camera the field was flat olive noise with no rows, no drift, no depth.
2. **The canopy had holes in it.** Clumps were 2.5-3.15 wide on a 2-unit grid,
   so dark soil showed through everywhere and the field read as scattered
   broccoli rather than a wheat canopy.
3. **The whole crop was crushed to olive.** `mergeBlades` multiplied the
   per-instance colour by a vertex gradient whose root was 0.30 and whose blue
   channel was 0.32 - i.e. every grain head was being multiplied by roughly
   (0.95, 0.78, 0.32). No amount of instance colour could make that gold.
4. **Night did not darken the world.** The sun dropped but every lambert
   material stayed noon-bright: a black sky over a daylight lawn. The single
   most obviously fake thing in the game.
5. **The daylight sky was a flat gradient.** No visible sun disc, no haze
   banding, no cirrus, and a cold grey-blue fog that washed the horizon out.
6. **The overview camera pointed straight down.** It was a minimap: no sky, no
   horizon, no clouds (they were hidden in that mode), and pressing Sunset
   changed literally nothing on screen.
7. **The clouds were white slabs.** A vertical stack of flat boxes seen from
   the drone camera read as paper sheets floating at the horizon.
8. **The tilled headland was a mud moat.** A near-black chocolate brown ring
   around the field, far darker and more saturated than anything else.
9. **The combine had no contact with the ground.** The crop canopy does not
   receive shadow-map light, so on bare ground the machine looked pasted on.
10. **The HUD read like debug UI.** Plain grey buttons next to the glass panel,
    and a goal line that said "0.0 / 16.2 t +0.9t tank   0% - 5%", which reads
    as a bug rather than as progress.

### What changed
- **Crop regraded end to end.** Vertex gradients lifted above 1.0 on the tips
  (heads 1.12/0.92/0.48, windrow 1.38/1.28/0.96), per-plant jitter cut from
  0.045 to 0.016, drill-row banding deepened (0.035 -> 0.055 colour, 0.055 ->
  0.085 height) and clump footprint widened to 3.05-3.75 so the canopy closes.
  Standing crop is now deep gold, the windrow is pale cut straw - the contrast
  that makes a finished pass readable is stronger than it has ever been.
- **Real time-of-day grading.** Every opaque world material is collected once
  (`TINT_MATS`) and re-coloured by the active sky: day neutral, sunset
  (1.0, 0.88, 0.74), night (0.34, 0.40, 0.62) with the combine on a gentler
  curve so it never vanishes. Night sun 0.85 -> 0.40, exposure and fog pulled
  down too. Night now reads as night.
- **Night headlight fixed.** The additive cone was hottest at the nozzle, which
  rendered as a white fog ball parked on the crop. The beam now fades in from
  the lamp and peaks half way out, and a real warm `PointLight` sits in front
  of the header so the wheat it points at is actually lit.
- **Sky rewritten**: crisp sun disc, three stacked haze bands, a forward-scatter
  halo, faint cirrus streaks, and warmer day colours (top 0x1f6ed6, exposure
  1.06). Day no longer looks like an overcast grey.
- **Overview is now an angled drone shot** (0,106,178 looking at 0,8,-34) with
  clouds enabled and the fog pulled back only 1.7x, so the horizon, sky and
  sunset are in frame.
- **Clouds rebuilt** as puffs scattered through a flattened ellipsoid and moved
  down to 44-76 units, so they read as cumulus from above instead of slabs.
- **Tilled soil regraded** to dry sun-bleached plough ground (#b08a58) with
  lighter furrow contrast and 2200 straw strokes.
- **Contact shadows**: a soft radial blot under the combine, and a ground blot
  under every crow (the canopy cannot receive shadow-map light, so the real
  crow shadow was invisible and they read as black smears).
- **HUD**: button groups now use the same warm glass as the info panel; the
  goal line reads "0.0 t at barn + 0.9 t tank" with one honest percentage and
  the target moved into the label ("GOAL - 16.2 T TO THE BARN").
- Golden sheaf halos shrunk and toned down (they read as campfires).

### Still weak (start the next round here)
- **The barn approach is the worst-looking moment in the game.** The camera is
  shoved against the roof by `clearSight`, the roof goes near-black, the silo
  is a plain cylinder and the yard is bare grass with scattered boxes. It needs
  a dedicated unload camera and a dressed yard.
- **The crop is still a repeating texture at distance.** No wind gusts travelling
  across the field, no colour drift big enough to give the plot shape, and the
  drill rows fade out beyond ~60 units.
- **Neighbour fields are flat tan/olive rectangles** with no rows; from the
  drone camera they look like unfilled placeholder patches.
- **The mountains are untextured flat wedges** and now haze less than they used
  to, so the far ridge is the flattest thing on screen.
- **Crows are still black blobs at distance.** The ground blot helps them read
  as grounded, but the body itself has no silhouette detail.
- **Grass outside the fence is still the brightest surface at night** and has no
  texture variation at range.
- **Perf is 39-61 fps in headless Chrome** and oscillates; the shadow pass over
  4096 grain heads is the likely cost. Not measured on real hardware.
- **Triple-redundant messaging** on crow levels: the panel row, the toast and
  the bottom hint all say the same thing at the same time.
- **Sound mix is still unverifiable headless.**
