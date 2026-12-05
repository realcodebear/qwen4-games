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
Lights: sun (shadowed, follows the player), `hemi`, `fill` (cool, from -x), `rim` (warm,
follows), `fill2` (warm bounce, added R10), `pLamp` (night).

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
- R6 dust-chase sign fixed (sprint opens the gap), slide rebuilt, camera rig rewritten,
  jump juice, oil slick rework, scripted opening cars 2-5, HUD star pips + goal bar.
- R7 art direction: WALLX 64 to 27 (a real gorge), cap-rock terraces, two rock tints,
  sandstone texture, split-tone grade, rim flicker instead of a red lamp, level select.
- R8 content: THE TORN DECK (x-aware `lip`), THE SWINGING WRECK (real pendulum),
  THE BULL, THE THROWER, endless WAVES, camera crane over tall props, results crane.
- R9 WARM-UP ZONE (hits free for the first N m), FOUR STAGES in every run, RANK + full
  scorecard, combo milestones, poles rebuilt as masts, fall recovery extracted into
  `recoverFall()`, rings capped, rider banks/lags, danger thump audio.

## ROUND 10 — FULL-PASS POLISH: THE GORGE, THE SCREENS, THE SCORECARD

### The 10 worst problems, as seen in the screenshots
1. **The canyon walls were still smeared paint.** R9 believed the UV was fixed; it was not.
   `t*72` over 2200 m and `q*3.1` over ~80 m of cliff = one tile of rock **30 m x 26 m**.
   Every stratum was a metre-thick streak, so both cliffs read as polished wood grain.
2. **The shaded cliff was a black slab.** The +x wall filled 40% of the frame at near-zero
   luminance in every daylight palette. One cool fill from -x plus a 0.70 albedo scalar and
   a 0.42 AO floor made it a void you could not read depth from.
3. **The results panel never showed your score.** It listed three thresholds and eight
   objectives, and the number you actually earned appeared nowhere. "3550" was only ever a
   target. No time, no count-up, no rank badge — rank was 14 px green text under the stars.
4. **The start screen was three dense paragraphs** that pushed the buttons to the bottom edge
   of a 720p frame, with no hierarchy and nothing to read at a glance.
5. **The menu camera put the rider half off the right edge** (cam x=7.2 aiming at x=4.6 =
   36 deg off axis) so the key art was a cropped shoulder in a dark corner on every screen.
6. **Play unlocked nothing you could see.** No total stars, no runs cleared, no campaign
   rank; the level cards only showed a letter after you had already finished the run.
7. **The telegraph masts still read as crosses.** R9 moved the arms up but left two centred
   cross-arms with insulators at both ends — a vertical bar with a horizontal bar through it,
   repeated every 25 m down the gorge.
8. **A water tank could fill the bottom half of the frame and hide the rider.** The camera
   crane only knew about `obs`; whole-car silhouettes (tank, boxcar, coal) were invisible to
   it, so entering a tank car put a teal cylinder between the lens and the player.
9. **The level select clipped its own heading** once the campaign strip was added, and the
   grid had no progress context at all.
10. **The pause/lose/win backdrops were framed by whatever happened to be there**, and the
   lose panel gave no sense of how far you got beyond one row of the objective list.

### What changed
- **WALL UV FIXED FOR REAL**: `t*169` / `q*6.4` — a ~13 m square tile. Bump raised to 1.5 so
  the strata catch the sun. This single change is most of the round's visual improvement.
- **THE GORGE IS LIT**: `fill` 0.78 -> 1.25 cool, a new warm `fill2` bounce from the -x side
  that tracks the player in both the play and idle rigs, wall albedo scalars 0.74/0.70 ->
  0.95/0.92, cool lerp 0.44 -> 0.26, AO floor 0.42 -> 0.66 with a softer curve. Both cliffs
  now read as banded sandstone in every palette; the shade side is cool but not a hole.
- **SCORECARD HEADLINE**: big score with a 0.7 s eased count-up, a 56 px rank **medal badge**
  tinted by rank, and a meta line (run time / loot / K.O. / best or NEW RECORD). `S.runT`
  is tracked in `update()` and reset in `startLevel()`.
- **START SCREEN REWRITTEN**: title + one line, then two compact cards (CONTROLS / HOW A RUN
  GOES) with key caps and icon rows, then a campaign strip, then the buttons. `#start` is
  pinned to the top so the bottom third of the frame is free for the 3D scene.
- **MENU CAMERA**: back on the near centreline, lower and further back (7.8 / 2.85 / 10.4,
  aim 2.8 / 1.25), fov 62. The rider is now a clean full-body silhouette on the deck in the
  right third with the whole consist running away behind him.
- **CAMPAIGN PROGRESS**: `campaign()` + `campHTML()` — stars banked / 48, runs cleared / 16,
  an averaged campaign rank letter with its colour, and the best single run. Shown on the
  start screen and above the level grid, refreshed whenever the menu or level list opens.
- **MASTS REBUILT (again)**: one cantilevered bracketed arm to ONE side, a diagonal stay, a
  second short arm below, lamp on the bracket. No centred cross-bar anywhere.
- **CAMERA CRANE SEES CARS**: `CAR_TALL = {tank, box, coal, drum}` is now part of the same
  occlusion test as `obs`, so the lens cranes over a whole water tank instead of staring at
  its end cap.
- **LEVEL SELECT FITS 720p** with the new strip: heading 25 px, tighter cards and tips.

### Verified with shot.mjs
Zero console errors on: the menu, level select (`#all`), runs 2 / 9 / 11 / 13 / 16, 3-11 s of
sprint + strafe + jump + punch + dynamite + restart, the pause screen, the warm-up chip,
stage banners, the win panel with the scorecard and the lose panel. 23 screenshots read.

### Still weak (round 11 starts here)
- **Nobody has verified the new content by hand.** Still no thinking-player pass: swing
  period, thrower cooldown, bull speed, the torn-deck lip and the curb clamp are all untested,
  and the bot only holds W. Every automated run still loses 2-3 hearts by 250 m.
- **The wall tiling now repeats visibly** at mid distance (the same 13 m tile down 2 km of
  cliff). It needs a second, larger-scale detail layer or per-level texture variation.
- **No light shafts / no wall shadows**: the gorge has no god rays and the cliffs cast none,
  so the sense of height is carried entirely by the sky slice.
- **The deck is still a flat plank ribbon**: no rivets, no per-car weathering, no rust
  streaks. Cars are distinguished by three deck skins and nothing else.
- **The stage ladder is still the only new depth** — no new car or enemy since R8, and no
  level-specific mechanic. 17 runs differ only by mix table, width, speed and palette.
- **Endless waves and run stages share one ladder**, so a long run repeats the same events in
  the same order.
- **No touch or gamepad input**; keyboard only.
- **The menu scene is static**: the rider idles, the train scrolls, but nothing happens —
  a slow dolly or a bandit walking past would sell it.
