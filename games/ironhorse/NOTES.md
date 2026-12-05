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

## ROUND 9 — DIFFICULTY CURVE, GOALS, REWARDS, AND TWO ART BUGS

### The 10 worst problems, as seen in the screenshots
1. **No on-ramp.** Level 2 took two hearts off the player inside the first 130 m with the
   bot only holding W. You could lose the tutorial before learning a verb.
2. **A 2 km run had no shape.** Waves existed only in endless; a run level was one flat
   difficulty from 0 m to the gate. Nothing ever changed mid-run.
3. **Telegraph poles were glowing crosses.** The arm and a fat additive lantern sat at
   2.85 m — dead eye level — so the brightest, most repeated shape in the game was a
   Christian cross streaking through the player's face every 25 m.
4. **The canyon wall texture smeared.** One tile was 147 m x 37 m, so every stratum in the
   512 px texture became a metre-thick painted streak across the whole cliff.
5. **The results panel was a number.** No breakdown, no criteria, no rank, no "what did I
   actually fail to do", no celebration — and the copy contradicted itself (3 stars shown
   plus "beat 3226 for three stars").
6. **A hit could leave you falling forever.** Fall recovery lived inside `hurt()`, so any
   path that skipped damage (or a new warm-up branch) dropped the rider through the canyon
   with the camera trailing nothing. He was simply invisible for seconds.
7. **Shockwave rings filled the screen.** Rings grew to 2.15x their radius, so a 3.2 m hurt
   ring became a 7 m flat annulus under the lens — the bottom third of the frame turned
   salmon every time you were hit.
8. **The rider was a bolt-upright mannequin.** No bank into a strafe, no coat or head lag,
   and the deck did not react to his feet, so at 25 m/s a hard cut across the cars looked
   like a sliding doll.
9. **The "safe lane" marker was the finish-gate material** — a blazing green slab sitting on
   the planks that read as a rendering bug.
10. **The curb clamp let him walk through the handrail**, so at the deck edge he was half
    inside a metal post; and the danger was completely silent.

### What changed
- **WARM-UP ZONE.** `warmMetres(level)` = 320 m on runs 1-3, 200 m on 4-7, 110 m on 8-11,
  none after. During it a hit is a SCRAPE (+40, shove, sparks) that costs no heart, and a
  HUD chip counts the metres down. When it runs out: "NO MORE MERCY — the train starts to
  care". The curve now starts at "cannot fail" instead of "already dead".
- **FOUR STAGES IN EVERY RUN.** `STAGE_AT = [0.20, 0.42, 0.63, 0.84]` of the distance fires
  a named event from the same ladder endless uses — DOUBLE OR NOTHING, GALE HEAD-ON, POSSE
  SURGE, IRON RAIN, BULL CHARGE, plus two new ones: **THE GOLD DROP** (a scatter of gold
  bars down the next two cars — a reward stage, not a threat) and **RED LINE** (score x1.6
  and the train itself 14 % faster). Each one gets a banner with a STAGE n kicker, a HUD
  chip, +200, sparks and a shake. `updateWaves` now drives both modes.
- **RANK + SCORECARD.** The panel lists every objective as a tick or a cross — loot quota,
  three star gates, takedown target, 15 close calls, flawless, the gate itself — with an
  "OBJECTIVES n / m" header and a **rank letter S/A/B/C/D** (S needs 3 stars *and* 7 of 8
  objectives). Rank is saved and shown on the level-select card. "NEW RECORD —" is prefixed
  to the title with a fanfare and five particle bursts.
- **COMBO MILESTONES.** Every 10 chained events fires RIDICULOUS / UNSTOPPABLE / LEGEND OF
  THE IRON with a banner, a scaled bonus and a gold flash.
- **POLES REBUILT** as tall masts: 7.6 m pole, two thin cross-arms with insulators at
  6.5 m and 7.25 m, one small caged lamp at 6.2 m with a third of the old glow, pushed out
  to x = ±9.2 / -9.7 and given a slight lean. The speed cue is intact; the crosses are gone.
- **WALL UV FIXED**: the tile is now ~19 m x ~11 m instead of 147 m x 37 m, bump lowered to
  0.7. The cliff reads as banded sandstone instead of polished wood grain.
- **FALL RECOVERY EXTRACTED** into `recoverFall()` — finds solid ground ahead of the dust,
  pops the rider up with a dust burst and a beat of bullet-time, and is called from every
  fall path including the warm-up branch.
- **RINGS CAPPED** at 1.1x radius and they fade out fast now; no more screen-filling disc.
- **RIDER ANIMATION**: body banks 0.16 rad into the strafe with 0.30 rad of yaw, the head /
  bandana / hat are a new pivot that lags behind, the bandana tail trails and whips, and
  the deck throws a rooster tail of dust backwards when sprinting and sideways on a hard
  cut. The curb clamp moved in to keep him clear of the handrail (torn-deck lip widened to
  match, or the lip would have become unreachable).
- **DANGER IS AUDIBLE**: a low double thump beats from 1.15 s to 0.34 s as the dust closes.
- Safe-lane marker is now three dim painted chevrons using a new `M.lane`.
- Start screen rewritten for stages, warm-up and combo milestones.

### Verified with shot.mjs
Zero console errors on: the menu, level select (`#all`), runs 1/2/3/11/12/13/14/16/17,
9 s of sprint on each, the warm-up chip, two stage banners, the win panel with the
scorecard, and the lose panel. 12 screenshots read.

### Still weak (round 10 starts here)
- **The stage ladder is the only new depth.** There is still no new *car* or *enemy* since
  R8, and no level-specific mechanic — 16 runs differ only by mix table, width, speed and
  palette. A run should introduce something.
- **Nobody has verified the new content by hand.** The bot only holds W. Swing period,
  thrower cooldown, bull speed, the torn-deck lip and the new curb clamp are all untested
  by a thinking player; the lip in particular was moved this round and may now be too wide
  or too narrow.
- **Ranks are not visible until you finish a run**, and there is no campaign-level progress
  (total stars / total rank / a "clear all 16" reward). Nothing is unlocked by play except
  the next level.
- **The wall still smears a little at grazing angles** and casts no shadow, so there are no
  light shafts in the gorge.
- **The deck is still a flat plank ribbon**: no rivets, no per-car weathering.
- **No touch or gamepad input.** The game is keyboard-only.
- **The menu text is now three dense paragraphs** and pushes the buttons low; it wants a
  tighter rewrite or a two-column layout.
- **Endless waves and run stages share one ladder**, so a long run repeats the same five
  events in the same order. It needs a shuffle or a depth-scaled subset.
