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
faster machine and clock.

## Round 11 (this round) - focus: bugs, controls, camera, game feel
Playtested with 16 screenshots: menu, first 2 s of play, 5 s / 10 s drives,
U-turns, overview, sunset, night, the win panel, the lose panel and a 20 s
auto-drive run.

### The 10 worst problems at the start of the round
1. **You could not tell what you had already cut.** From the chase camera a
   20 m swath looked identical to standing wheat - the single most important
   feedback in the game was invisible. Stubble was nearly as tall as the crop
   and the windrow was a flat pancake lying on the soil.
2. **The field was one flat sheet of yellow noise.** No rows, no structure, no
   depth cue. Nothing on screen told you where the next pass should go.
3. **"CHAIN x21!" was a 30 px label pasted over the machine**, dead centre of
   the screen, blocking the view exactly when you wanted to see.
4. **Popups were clipped by the HUD.** The left clamp was 252 px so a popup
   slid *under* the info panel and showed as a half-cut "HAIN x2"; "PECK!" was
   dark grey on a dark field.
5. **The toast was a 34 px headline** at 16 % height, i.e. exactly where the
   new banner wanted to live, and it fired for trivial things.
6. **Sunset was broken.** sun 0xff9646 at intensity 2.75 + a brown hemisphere
   ground turned every green surface brick red; the crop went orange and the
   palette fought itself.
7. **Leaving the plot was free.** You could drive onto the farm yard, get lost,
   and lose the day with no feedback at all except a tiny "BARN 77 m" chip.
8. **The back of the combine was a grey grille on a green slab** - the only
   angle the chase camera ever shows - with no cab, no ladder, no hazard
   markings, nothing that read as a machine.
9. **40-48 fps in the follow camera** (60 in overview).
10. **No mid-run goal.** Stars were decided at the end only, so between barn
    trips there was no tension and no reason to push.

### What changed
- **Cut vs standing is now obvious.** Stubble height 0.75-1.25 -> 0.30-0.50 and
  its palette darkened to wet soil; the windrow crown was raised (2.34x0.16x0.98
  base + a 0.34-tall crown, instance Y scale 0.85 -> 1.5-2.0) and its colour
  lightened to 0.46 so a finished pass reads as a bright golden ridge in a dark
  tilled lane.
- **Crop rows.** `buildWheat` adds a `sin(i*0.52)` ripple to plant height and
  `paintWheat` adds the same phase to stalk/head lightness, so the field has
  visible drill lines every ~12 units. The player lines passes up on them and
  the field stops being noise.
- **Popups and banners split.** New fixed `#banner` strip (top 152 px, 34 px,
  animated) carries CHAIN / milestone / delivery headlines so they never cover
  the machine or the HUD. World popups are smaller, brighter and clamped with a
  width-aware margin that pushes them clear of the panel and the map.
- **Toast demoted** to a 17 px pill at top 88 px with a dark background, so
  informational text stops shouting.
- **Sunset regraded**: sun 0xffc07a @1.95 (was 0xff9646 @2.75), hemisphere sky
  0xd9c3a8 / ground 0x5c5a33, fog 0xd7b795, glow 2.4 -> 1.7. Grass stays green,
  crop stays gold, sky stays warm.
- **Off-field penalty.** Outside the plot box + 7 units the machine bogs down
  (3.4/s drag), kicks up dust and toasts "OFF THE FIELD". The tilled headland
  ring and the road up to the barn are exempt so unloading is never punished.
- **Combine back end built out**: hazard-striped rear platform, chaff spreader,
  access ladder, rear mudguards, tailings deflector and red lamp pair. The cab
  was raised 0.9 units with a roof scoop so the silhouette has a tower behind
  the grain tank instead of a flat slab.
- **Live medal chase.** The HUD panel now carries two chips - "★★ 0:36 spare"
  and "★★★ 80% cut" - that flip green the moment each star is locked in, so
  there is something to chase inside a level.
- **Perf**: shadow map 2048 -> 1536. Follow camera is back to a steady 60 fps.
- `window.DBG` debug hook (st / go / win / fill / setSky / setAuto) for testing.

### Still weak (start the next round here)
- **The core loop is still straight-line driving.** One hazard (crows), no rival
  traffic, no weather, nothing that happens between barn trips except driving.
- **Auto drive is a watcher, not a rival.** It cuts a clean 16 % in 20 s and
  never chases a score, so "watch" mode has nothing to compare against.
- **The camera clips into buildings.** `clearSight` lifts it above the barn
  roof, which looks like a bug when you drive up to unload.
- **The windrow does not turn at the headland** - U-turns still leave short
  stubs where the recorded heading flips between cells.
- **Night grass is as bright as day grass.** The ground outside the fence does
  not darken with the sky, so night reads as "dim crop, bright lawn".
- **Crows are black blobs.** At distance they are unreadable silhouettes and
  there is no shadow or telegraph before they land.
- **No tutorial beat.** A new player sees 14 locked levels and a wall of wheat;
  nothing points at the first row.
- **Sound mix is still unverifiable headless.**
- **Level 1 clock (165 s) is tight** for a first-time player even with the
  new pace; consider a longer clock on levels 1-3.
