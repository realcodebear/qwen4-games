# Harvest Day - round notes

## Earlier rounds (condensed)
- R1 rules/feel: start screen, fences, collisions, mud, wheat rebuild, grain economy,
  barn guidance, minimap, day timer + ranks, driving feel, audio, camera.
- R2/R4 art + campaign: ACES + bloom, skies, mountains/clouds/pond/windmill, glass HUD;
  level shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups.
- R5-R7 world: slim stalks, bigger plots, neighbour farms + hedgerows, camera rebuilt,
  tuft v3, steering authority, material pass, GL-point dust pool, tilled soil texture.
- R8-R11 content: crows, night stage + headlights + fireflies, 16 levels, windrow mounds,
  real sheaf models, cut milestones, swath snapped to the pass, drill rows, medal chips.
- R12-R13 grade: crop regraded, real time-of-day tinting, sky rewritten, overview became
  an angled drone shot, cumulus clouds, contact shadows, HUD tightened.
- R14 juice: cut VFX rebuilt (straw flung out of the header sides), off-field boundary
  fixed to the visible headland, unload tower + dedicated unload camera, difficulty
  curve raised, HUD restructured, medal chips named, end-game pressure, per-level
  fastest finish, stars stagger in, chase camera pulled back.
- R15 grade: crop re-registered (hue/lightness), windrow re-coloured so a finished pass
  reads as straw-on-dark-soil, dust and chaff darkened so the machine stays visible,
  HUD `.pop` class collision that ghosted the chain chip off-screen, rank derived from
  stars, second hill ring, grain ears stopped casting shadows.

## Round 16 (this round) - focus: bugs, controls, camera, game feel
Played menu -> start -> GO -> straight pass -> turn -> overview -> cinematic ->
sunset -> unload -> win, ~25 screenshots via shot.mjs (incl. an eval-driven unload rig)
and read every PNG.

### The 10 worst problems found
1. **The crop was olive moss, not wheat.** R15 pushed head lightness down to 0.48 to
   fight an orange wash and landed on a dark desaturated khaki. Under a blue hemi +
   2.05 sun + ACES it read as lichen, and the 4.5% "unripe" clumps were *green*, which
   added an olive cast over the whole canopy.
2. **No drill rows were visible from any camera.** The row band was `sin(x*0.52)*0.055`
   in lightness - about 1/10 of what survives the tone curve - so the field was a flat
   sheet of noise with no structure to line a pass up against.
3. **You could never see the cutting.** The chase rig looked straight down the barrel
   from behind at 34 degrees of pitch; the header was completely hidden by the body and
   the swath appeared behind the machine, out of shot. The one thing the game is about
   happened off-screen.
4. **Cut ground had almost no contrast with uncut ground.** Cut soil was HSL light
   0.135-0.21, the headland dirt was similar, so a finished pass was a barely-different
   patch of brown. From the drone camera 7% of work was a 1-pixel yellow scratch.
5. **The whole HUD said the same number three times** - label "22.7 T TO THE BARN",
   value "0.0 t at barn + 2.2 t tank", plus a percentage - and it led with a zero.
6. **Four messages stacked in the first five seconds**: the level banner, a "DELIVER
   x t IN m:ss" toast, the permanent bottom hint, and the barn arrow, all over a HUD
   that already said the goal. The CHAIN banner also fired on *every* chain-up on top
   of the CHAIN chip in the panel.
7. **The delivery was visually empty.** The grain tower stood at (0, -88.6), dead
   centre of the barn doorway, so the combine hid it and the stream fell on a red wall;
   14 kernels at 0.8-1.4 scale were a few specks; the camera snapped straight back to
   the chase rig the instant the last kernel landed.
8. **The plot edge was a razor-straight instanced-mesh cut** against the grass - the
   field read as a decal, not a farm.
9. **Neighbour fields were flat rectangles.** One shared row texture at repeat 7x7 over
   a 200-300 unit patch put the rows ~35 units apart, i.e. invisible.
10. **Nothing happened on GO.** The machine sat perfectly still for two seconds while a
    toast said GO!, and worse, `harvestStep` ran during the intro so the combine (which
    spawns half on the crop) silently banked ~5 cells and the goal bar opened at 1%.

### What changed
- **Crop regraded for real, twice over.** Heads now HSL 0.118 / **sat 0.96** / light
  **0.60**, stalks 0.112 / 0.72 / 0.315, and the green "unripe" clumps became pale
  sun-bleached ones at 3.5%. The canopy is now the brightest, most saturated thing in
  frame, which is what wheat at midday actually is.
- **Drill rows made structural**: the row term is now `sign(s)*|s|^0.55 * 0.115`
  (squarer profile, 2x amplitude) applied to both height and colour, so the field has
  crisp ridges and troughs you can line a pass up against from every camera.
- **Value order fixed again, harder**: standing crop = bright gold, windrow = pale gold
  (light 0.615, sat 0.94), cut soil = near-black tilled brown (light 0.085-0.16). A
  finished pass is now an obvious dark lane with a bright straw ridge in it.
- **Chase camera rebuilt** to `CAM_Y 24 / CAM_D 21.5 / look-ahead 20 / look-y 1.8 /
  CAM_X 8`: a raised rear-**three-quarter** rig at ~40 degrees of pitch. The header,
  the wall of standing wheat in front of it and the swath laid down behind it are all
  in shot at once, and the machine is ~20% of frame height instead of 30%+.
- **Crop excluded from the time-of-day grade** (tint factor 0.30 vs 1.0 for scenery,
  0.55 for the combine). Sunset used to turn the wheat to mud brown and night to
  grey-blue; lighting and fog still do the time-of-day work.
- **HUD goal row rewritten** as one score line: `0.0 / 22.7 t` with a small amber
  `+2.2 in tank` suffix, label `GRAIN DELIVERED - TARGET 22.7 T`, percentage honest
  (banked + tank). No leading zero, no triple statement.
- **Message diet**: three level-start toasts became one banner carrying the goal
  (`LEVEL 1 FIRST FURROW / DELIVER 22.7 t - 3:50 of daylight`); the crow line moved to
  +4.2 s; the CHAIN banner now only fires at x4 and x6; the permanent WASD hint fades
  out after 15 s of clean driving and returns the moment there is something to say;
  the barn arrow hides inside 22 m so it stops fighting the "Press E" prompt.
- **Delivery rebuilt as a moment.** The tower moved to (-13, -84), 1.4x scale, out of
  the doorway, with a canvas "GRAIN POINT" sign and its own night lantern (plus a
  collision circle and POUR_AT moved with it). The pad moved to (-8, -77). The pour
  now throws 26 kernels at 1.5-2.6 scale - an unmistakable gold ribbon. On completion:
  a grain burst out of the hopper, hit-stop, a bigger shake, and **1.6 s of unload
  camera hold** so the player looks at what they did. The duplicate "GRAIN DELIVERED"
  toast was removed (the banner already says it).
- **Unload camera re-anchored** on the delivery point from the open side of the yard
  (`(19, 11.5, POUR_AT.z+21)` looking at `(-6, 7.4, POUR_AT.z+2)`): combine, auger,
  hopper and the barn as backdrop, all at readable size.
- **Green-light moment**: on GO the reel spins up (`reelSpin`), the exhaust cracks,
  the header kicks a fan of 30 straw + 8 dust puffs, the frame shakes and a warm
  full-screen flash fires (`#flash`). The tank-full beat flashes too.
- **Intro cutting bug fixed** - `harvestStep` now also returns while `state.intro > 0`,
  so the goal starts at 0%.
- **Ragged plot edge**: `buildFringe()` scatters up to 900 loose, leaning straw tufts
  (shares `stalkGeo`, one InstancedMesh, rebuilt per level from the level's own shape)
  on the outside of every boundary cell, so the crop frays into the headland.
- **Neighbour fields given real drill rows**: each patch clones the row texture and
  scales the repeat to its own size (~9 units per row), with a stronger row contrast.

### Verified
- Zero console errors on every run, including `#all`, menu, all three cameras, all
  three skies, unload, win. 60 fps steady through a 9-second straight pass; 58 fps in
  the overview; the intro swoop dips to ~48 for two seconds.

### Still weak (start the next round here)
- **Driving up to the barn still frames a roof.** The camera sits at y 24 and the barn
  ridge is 26, so the last 20 m before the pad is a top-down view of shingles. It wants
  a short "yard" rig that drops and swings to the side inside ~35 m of the barn.
- **The header is still only half-visible.** The three-quarter rig shows it, but from
  dead behind it disappears again. A brief camera swing to the header side for the
  first second of every new pass would sell it.
- **Auto drive was not exercised this round.** Its watchdog, its turn at the headland
  and its behaviour when the tank fills are all still unverified.
- **Balance still unverified by a real player.** Level 1 wants 22.7 t of 2704 cells in
  3:50; measured cut rate is ~22 cells/s while driving straight, so it is achievable
  but there is still no playtest data behind the star thresholds.
- **The fringe is subtle from the chase camera** - it reads well from the drone shot
  and barely at all from ground level. It probably needs to be taller and warmer.
- **Sunset and night have not been re-shot since the crop regrade**; the tint factor
  is a guess (0.30) and may now be too warm at night.
- **Sound is still unverifiable headless**; the mix has never been heard.
- **Perf measured headless only** (60 fps in the field); real hardware unknown.
