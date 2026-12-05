# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge
crates and steam vents, time the swinging wrecks, punch or stomp bandits, hit the loot
quota, beat the three score gates, reach the green gate. 3 hearts, 3 stars, best score in
localStorage, level select, `#all` / `#lvlN` / `#win` / `#lose` / `#dump` hash routes,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, an optional `slick`, `ground` (trestle) and `lip` (torn deck, x-aware —
`groundAt(z,x)`). Pooled Points particles + rings, pooled bullets / bombs / grenades,
Web Audio sfx + wind bed + wheel clacks + a music bed, chase camera, EffectComposer.
Per-level `PALS[]` re-tints everything. `pickFoe(L)` reads a level's cumulative `foes` table.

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
- R7 art direction: WALLX 64 to 27 (a real gorge), cap-rock terraces, two rock tints (lit
  sandstone / shaded slate), sandstone texture at 150x55 m, split-tone grade, the red
  invuln lamp replaced by a rim flicker, contact shadow, brass score pills, poles moved to
  the shoulder, level select compacted.

## ROUND 8 — NEW CONTENT: swings, torn decks, two new enemies, waves, 3 new runs

### The 10 worst problems, as seen in the screenshots
1. A coal heap three metres behind the rider filled the bottom third of the frame with a
   black slab; the player was invisible. The lens sat at 2.86 m and nothing ever moved it.
2. The results panel was framed by whatever prop stood beside the rider — a tank and two
   bandits sat behind "THROWN FROM THE TRAIN".
3. The game had no new idea since R3: the same 11 car kinds and 3 enemy behaviours.
4. Endless was a generator plus a speed ramp — no reason to play it twice.
5. A torn deck needs x-aware ground; a z-only groundAt would have made the walkway lips a
   lie and dropped the player onto solid air.
6. The swinging wreck's collider has to follow the pendulum, not sit at a fixed x.
7. A punch that does nothing reads as a bug — the BULL needed an explicit tell.
8. The thrower needed a floor telegraph or the grenade is unavoidable damage.
9. The start screen said "14 runs", and `<b>` inside the copy is caught by the `.keyz b`
   rule and renders as a key cap, so the new content read as UI chrome.
10. The level grid had to absorb 3 more runs without clipping 720p.

### What changed
- NEW CAR — THE TORN DECK (`hole`). A 4 m rectangle of planks is gone: black void, splintered
  plank ends, a bent iron rib, hazard chevrons on both lips, and a narrow walkway plank down
  each curb. `groundAt(z,x)` is now x-aware through `c.lip`, so the lips are real ground and
  the middle is not. Jump it, or thread the lip at your own risk.
- NEW CAR — THE SWINGING WRECK (`swing`). A gantry, a chain and a spiked lump on a real
  pendulum (`amax` scales with deck width so it always sweeps the whole deck). Slow at the
  ends, fast in the middle; `o.x` is rewritten every frame from the arm angle, so it inherits
  the existing collision, near-miss scoring and punch systems for free. Sparks trail the ball.
- NEW ENEMY — THE BULL. 1.28x scale, oxblood leather, iron shoulder plates, horned hat,
  orange threat marker, 1.55x approach speed and a longer wind-up. A punch only staggers him
  ("STAGGERED +60", 1.9 s stun); land on his hat for 480xcombo and a 0.11 s hit-stop.
- NEW ENEMY — THE THROWER. Stands his ground, the chest fuse flares for 0.7 s, then he lobs
  dynamite along a solved arc at where you are going. A pulsing red ring paints the landing
  spot for the whole flight; you get ~0.9 s to leave it. Caught in the blast = damage,
  dodged = +120.
- 3 NEW RUNS (13 Hangman's Sway, 14 The Broken Line, 15 Dynamite Gang), each built around one
  new idea, with `foes` tables; The Last Drop now mixes everything. 17 cards, grid still fits
  1280x720 with no scroll.
- ENDLESS WAVES. Every 14-19 s a named modifier fires with a banner, a HUD chip and +150:
  DOUBLE OR NOTHING (score x2), GALE HEAD-ON, POSSE SURGE, IRON RAIN, BULL CHARGE. Spawns are
  dropped onto the next car the player has not reached.
- CAMERA CRANE. The lens measures tall obstacles between it and the rider and lifts up to
  1.75 m (and 0.5 m back) while they pass, easing back after — the black slab is gone and the
  props finally read as tall.
- RESULTS CAMERA. On win/lose the lens cranes to 8.4 m and 15.5 m back over the consist, so
  the panel always sits on clean canyon.
- Start screen rewritten for 17 runs and the new verbs.

### Verified with shot.mjs
Zero console errors on: the menu, level select (`#all`, all 17 cards), runs 1/13/14/15/17
(endless), 8 s of sprint on each, and both the win and lose panels. 15 screenshots read.

### Still weak (round 9 starts here)
- Nobody has seen the new content actually played. The bot only holds W, so I have never
  watched a swing, a torn deck, a bull or a thrower inside a real run — only that they spawn
  without errors. Swing period, thrower cooldown and bull speed are unverified by hand.
- The torn-deck lip is 0.5 m wide and unforgiving; it may read as "fall" rather than "skill".
- The wall texture still smears at grazing angles — one 150 m tile, no detail layer.
- The canyon walls still cast no shadows, so there are no light shafts in the gorge.
- The deck is still a flat plank ribbon: no rivets, no per-car weathering, blob shadow.
- The player is still a paper doll: no lean into the strafe, no coat physics.
- The thrower's ring is the only telegraph; at night over a dark deck it may be too quiet.
- Waves only exist in endless — the run levels never change shape once they start.
- No touch or gamepad input.
