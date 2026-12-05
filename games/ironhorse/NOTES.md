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
World spans Z0=-300..Z1=3050 (long enough for the whole campaign, see R11).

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
- R10 wall UV retiled to ~13 m, gorge relit (fill/fill2, albedo, AO floor), scorecard with a
  count-up score + rank medal, start screen rebuilt as two cards + campaign strip, menu
  camera back on the centreline, mast brackets, camera crane now sees whole cars, level
  select fits 720p.

## ROUND 11 — BUGS, CAMERA, THE FIRST TEN SECONDS

### The 10 worst problems, as seen in the screenshots
1. **The gorge had no air in it.** `scene.fog` started at 110 m — *behind* a 27 m wide
   canyon — so every cliff rendered at full contrast right up to the lens and the whole
   background read as flat striped wallpaper glued to the camera.
2. **The cliffs were horizontal stripes.** Every term in the wall shading varied with height
   (20 hard-edged texture bands per 13 m tile at 0.28 alpha, plus a sine `cr` band term).
   Nothing in the frame varied vertically, which is exactly what striped wallpaper is.
3. **The canyon physically ended at z=1900** while the treadmill runs the rider the full
   level distance: runs 12 and 16 (2000 m, 2.7 km) ran off the end of the cliff into sky.
4. **The camera hid the deck.** 4.85 m back, 2.86 m high, aimed 13.5 m ahead — the rider's
   own coat covered the next 15 m, and you could not read what was coming.
5. **A crash could delete the rider from the frame.** The lens followed only 78 % of a
   lateral shove, so a hit that threw him 2 m sideways pushed him off-screen (visible in
   the dynamite screenshot: player gone, explosion alone).
6. **The first ten seconds were inert.** No whistle, no banner, camera easing over from the
   menu, first bag on car 2, first bandit on car 6 — ~4 s of empty runway on every run.
7. **The loot quota meant nothing.** The item roll could only ever return gold or loot, so
   *every* car carried a bag: 8/5 collected by 176 m and the run's headline objective was
   already done a third of the way in.
8. **Pop-ups buried the action.** Up to seven half-transparent pills stacked across the
   middle of the screen, live for 0.95 s, clamped to the vertical middle.
9. **Dead HUD furniture.** "FLAWLESS LOST" stayed in the top-left corner for the rest of
   the run; a 2.6 m shockwave ring at the rider's feet read as a giant beige disc on the
   planks.
10. **The win panel printed a ghost title through itself** — the NEW RECORD banner fired
    0.7 s *after* the panel opened. And the level ladder regressed: run 13 (1750 m) was
    shorter and worth less than run 12 (2000 m).

### What changed
- **ATMOSPHERE**: fog now 32-212 m by day (26-168 at night). The gorge recedes into
  coloured air, the far consist dissolves instead of popping in, and the cliffs finally
  have distance. Biggest single change to how the world reads.
- **VERTICAL ROCK**: three new vertex-colour terms that depend almost entirely on z —
  broad water stains, a fine stain frequency and a per-column bleach — multiplied into the
  cliff shading; horizontal bed contrast cut from 20 hard bands at 0.28 alpha to 13 soft
  bands at 0.15; nine bold dark water-stain columns painted into the tile; gullies deepened
  2.9 -> 4.6 m; WALLX 27 -> 31 for a slice more sky.
- **WORLD LENGTH**: Z1 1900 -> 3050. No level can run off the end of the canyon any more.
- **CAMERA REWRITTEN AGAIN**: 5.55 m back, 3.12 m up, aimed 18 m ahead, lateral follow
  0.78 -> 0.94 (camera) and 0.86 -> 0.97 (look-at) with a 6x faster time constant. The
  rider sits low-centre, 30 m of deck is readable in front of him, and a shove can no
  longer throw him out of frame.
- **THE RUN NOW STARTS WITH A BANG**: the rig snaps behind the rider instead of easing over
  from the menu, a new two-tone loco `whistle` fires, the deck throws a dust rooster tail
  and sparks, and `GO!` + the run name are banner-shouted.
- **FIRST TEN SECONDS HAVE CONTENT**: the opening cars are guaranteed to carry a bag, and
  the bandit cadence starts at car 3 instead of car 6.
- **THE LOOT QUOTA IS AN OBJECTIVE AGAIN**: only the first two cars are guaranteed; after
  that a bag spawns on ~60 % of cars.
- **POP-UPS**: max 3 (was 7), 0.78 s life (was 0.95), tighter stack.
- **HUD**: the FLAWLESS chip flashes LOST once and then hides (and is restored on the next
  run); the oversized start-of-run ring is gone.
- **PANELS**: `endPanel()` kills any live banner/hint, and the NEW RECORD chime no longer
  fires a banner over the panel headline.
- **LADDER FIXED**: runs 13-16 are now 2120 / 2280 / 2450 / 2700 m at 25.5-27.5 m/s with
  19-25 loot — monotonic with run 12 and a real finale.

### Verified with shot.mjs
Zero console errors on: the menu, RIDE, 0-8 s of sprint + strafe + jump + punch + slide +
dynamite, the pause screen, `#win`, `#lose`, the level list (`#all`). 14 new screenshots read.

### Still weak (round 12 starts here)
- **Nobody has played it by hand.** Still no thinking-player pass: swing period, thrower
  cooldown, bull speed, the torn-deck lip and the curb clamp are all untested. The bot only
  holds W, so no level past 3 has ever been completed end to end.
- **Loot density is now a guess.** 60 % of cars is untuned; the quota may be too hard on
  the long runs (25 bags over 2.7 km) or still too easy on run 1. Needs a measured pass.
- **The cliffs are better but still one tile.** The vertical staining broke the stripe read,
  but the same ~13 m tile still repeats down 3 km. It needs a second, larger-scale layer.
- **No light shafts / no cliff shadows**: the gorge has no god rays and the walls cast none,
  so height is still carried by the sky slice alone.
- **The deck is a flat plank ribbon** — no rivets, rust streaks or per-car weathering.
- **No new mechanics since R8** and no per-level mechanic: 17 runs differ only by mix table,
  width, speed and palette.
- **Still no touch or gamepad input**; keyboard only.
- **The menu scene is static** and the results panel is still an 8-row wall of objectives.
- **Perf unmeasured** after the world got 60 % longer (wall verts ~1.6x). Check `DBG.stats()`.
