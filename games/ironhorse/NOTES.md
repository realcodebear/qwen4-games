# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge
crates and steam vents, time the swinging wrecks, punch or stomp bandits, hit the loot
quota, beat the three score gates, reach the green gate. 3 hearts, 3 stars, a rank letter,
best score in localStorage, level select, `#all` / `#lvlN` / `#win` / `#lose` / `#dump`,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, an optional `slick`, `ground` (trestle) and `lip` (torn deck, x-aware —
`groundAt(z,x)`). Pooled Points particles + rings, pooled bullets / bombs / grenades,
Web Audio sfx + wind bed + wheel clacks + a music bed, chase camera, EffectComposer.
Per-level `PALS[]` re-tints everything. `pickFoe(L)` reads a level's cumulative `foes`.
World spans Z0=-300..Z1=3050.

## OLD ROUNDS (compressed)
- R1 camera re-centred; NaN vx; rearGap; curb; underframes; speed streaks; telegraph; pause;
  jump buffer, coyote, squash/stretch.
- R2 art pass: canyon ribbon, river, sky dome, palettes, 2048 shadows, bloom+grade, rebuilt
  characters, plank/rock/wall textures.
- R3 content: coal/oil/drum/box/trestle cars, SHARPSHOOTER, whiskey+dyno, 6 runs (14),
  endless LONG HAUL, 5 palettes, level-select tips.
- R4 HURDLE/STACK/STEAM VENT, NEAR MISS + AIR risk engine with bullet-time, live star gates,
  FLAWLESS +2500, clack + boot audio, dithered grade.
- R5 legibility: wall tint, halo/bloom pull-back, hazard density, pop-up anchors,
  clack-sequenced music, star curve, menu framing.
- R6 dust-chase sign fixed, slide rebuilt, camera rig rewritten, jump juice, oil slick rework,
  scripted opening cars 2-5, HUD star pips + goal bar.
- R7 art direction: WALLX 64 -> 27, cap-rock terraces, two rock tints, sandstone texture,
  split-tone grade, rim flicker, level select.
- R8 content: THE TORN DECK (x-aware `lip`), THE SWINGING WRECK, THE BULL, THE THROWER,
  endless WAVES, camera crane over tall props, results crane.
- R9 WARM-UP ZONE, FOUR STAGES per run, RANK + scorecard, combo milestones, poles rebuilt as
  masts, `recoverFall()`, rings capped, rider banks/lags, danger thump audio.
- R10 wall UV retiled to ~13 m, gorge relit, scorecard count-up, start screen rebuilt,
  menu camera on the centreline, mast brackets, level select fits 720p.
- R11 fog 32-212 m, vertical rock staining, Z1 -> 3050, camera pulled back and lateral follow
  raised, the run starts with a whistle + dust rooster tail, opening cars carry a bag,
  pop-ups capped at 3, HUD FLAWLESS chip hides, ladder 13-16 fixed.

## ROUND 12 — VISUAL QUALITY AND ART DIRECTION

### The 10 worst problems, as seen in the screenshots
1. **THE GAME HAD NEVER HAD A SHADOW.** Eleven rounds of `castShadow` flags and a 2048 map
   produced literally nothing. `sun.shadow.camera` was sized (near/far/left/right/top/bottom)
   but three.js never calls `updateProjectionMatrix()` on a light's shadow camera, so it kept
   the OrthographicCamera defaults — a 2x2 unit box floating at the light. Every object in
   the game was ambient-flat and floated off its surface. This was the single biggest reason
   every screenshot looked like a placeholder.
2. **THE DECK WAS A FLAT COLOUR.** The surface the player looks at 90 % of the time was one
   solid orange fill with no planks, no nails, no weathering, no per-car variation.
3. **THE DECK WAS THE SAME ORANGE AS THE CLIFFS** — one hue from edge to edge, so the cream
   coat barely separated from the planks.
4. **EVERY METAL WAS FLAT.** Gold, tank bands, coal, the oil slick, wheels and chains had
   metalness 0.25-0.9 with no environment to reflect, so they rendered as dead matte slabs.
5. **THE CLIFFS READ AS BRUSHED WOOD VENEER.** Seen from the deck at a grazing angle the v
   axis is squashed, so every horizontal bed in the wall tile collapsed into a long thin
   streak. R11 cut the band count but not the cause.
6. **THE AIR WAS EMPTY.** No floating grit, no shafts of light, nothing between the lens and
   the cliffs — every frame was two flat surfaces with a train on them.
7. **THE SKY WAS AN EMPTY PALE WEDGE.** Between the walls the only thing in frame was a bare
   gradient: no horizon, no depth at the vanishing point.
8. **THE LOUDEST REPEATING SHAPES WERE THE WRONG COLOURS.** Bright cream curb stripes ran the
   whole consist and pulled the eye off the action; the telegraph masts were bright red
   crosses every 25 m.
9. **THE HUD RAIL WAS A BARE ORANGE STRIP** with no marks, so you could not see how much of
   the run was left or which of the four stages you were in.
10. **THE MENU WAS BLACK.** The `.screen` scrim was dark enough that the entire 3D key-art
    behind it was invisible, and the menu camera hid the rider under the LEVEls button.
    (Bonus: the results scorecard was eight rows of text floating over the running train.)

### What changed
- **SHADOWS EXIST NOW** (`sc.updateProjectionMatrix()`), frustum widened to 60x72 m at
  near 1 / far 170, target pushed to z+13 so the shadows of everything ahead are on screen.
  Bias/normalBias/radius retuned for the larger map. Every wagon, crate, tank, bandit and
  the rider himself now sit on the planks.
- **A REAL PLANK DECK**: new 512 px `deckTex()` — six crosswise boards, grain streaks, butt
  joints, nail heads, splits, sun-bleached crown, tar and rust bleed. `uvPlane()` bakes
  world-scale UVs into a cached PlaneGeometry, and every wagon lays a `deckPlate()` on top
  plus one or two `stainTex()` grime decals, so no two wagons look identical.
- **PALETTE SEPARATION**: wagon bodies darkened and cooled (0x8a5a3c / 0x6d4229 / 0x9a6a42)
  so the sunlit sandstone, the gold loot and the cream coat all read forward.
- **ENVIRONMENT REFLECTIONS**: a PMREM'd `RoomEnvironment` at `environmentIntensity` 0.32
  (0.16 at night) gives every metal, the glass flask and the oil slick something to bounce.
- **CLIFF REWRITE**: beds cut 13 -> 7 at alpha 0.03-0.075, a new set of 11 bold vertical
  bleached/stained columns painted into the tile, fractures doubled and darkened, and on the
  geometry the horizontal `cr` band term cut to a whisper in favour of a new z-only
  `core` buttress term. The cliffs finally read as rock at a grazing angle.
- **ATMOSPHERE**: `updateMotes()` — 520 pooled sunlit dust motes recycled in a box around
  the lens; `updateShafts()` — seven additive light shafts raking down the gorge.
- **HORIZON**: `buildSky()` now lays three rings of hazy butte silhouettes at increasing
  radius and decreasing wash above the horizon line.
- **COLOUR DISCIPLINE**: curb trim 0xf2dcab -> 0xd0a86a, masts 0x9c4520 -> 0x6e3a24,
  hazard chevrons desaturated.
- **HUD**: the run rail is taller, bevelled and carries three brass stage-gate ticks at
  25 / 50 / 75 %.
- **PANELS**: the scorecard sits in a real card so the train no longer shows through the
  numbers; the `.screen` scrim is much lighter so the 3D backdrop is visible.
- **MENU CAMERA**: moved to the -x side and lowered, so the rider stands clear in the
  lower-left third instead of behind a button.
- **POP-UPS**: clamp band moved from 40-58 % to 24-40 % of screen height — they were landing
  on the deck the player was trying to read.
- **THE HAT RING**: a loot beacon whose fade only started 3 m out put a full-strength additive
  halo a metre from the lens, blooming into a yellow ring around the rider's hat. The fade now
  starts 13 m out and the halo is hidden entirely inside it.

### Verified with shot.mjs
Zero console errors on: the menu, RIDE, 0-10 s of sprint + strafe + jump + slide + punch,
`#lose`, the scorecard. 16 screenshots read.

### Still weak (round 13 starts here)
- **The menu camera is still wrong.** The rider is clear of the buttons but the deck now runs
  diagonally across the frame and the lens is at an odd roll relative to the consist. It
  needs one more framing pass, ideally the rider in the left third with the deck receding
  parallel to the frame.
- **The trestle decks are still flat `M.tie` planks** — no plank overlay, so a trestle car
  reads as a pale beige patch in the middle of a textured consist.
- **The results panel is still an 8-row wall of objectives.** It needs to be a compact
  medal card, not a spreadsheet.
- **Nobody has played it by hand.** No thinking-player pass: swing period, thrower cooldown,
  bull speed, the torn-deck lip and the curb clamp are all untested; no level past 3 has ever
  been completed end to end by a bot that only holds W.
- **Loot density is still a guess** (60 % of cars, untuned).
- **The cliffs are one tile** repeated over 3 km; there is still no second large-scale layer
  and the walls cast no shadows into the gorge.
- **No per-level mechanic**: 17 runs differ only by mix table, width, speed and palette.
- **No touch or gamepad input**; keyboard only.
- **Perf unmeasured** after the shadow map, the env map, the motes and the shafts all landed.
  Check `DBG.stats()` and a frame time before adding anything else.
