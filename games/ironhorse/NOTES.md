# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks, jump the gun-car burst, punch or stomp
bandits, BOLT loose longhorns over the side, STOMP the ironclads, hunt the WANTED riders,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
3 hearts, 3 stars, a rank letter, a time medal, best score in localStorage, 5 rider
outfits, 21 runs + endless LONG HAUL, level select, `#all` / `#lvlN` / `#win` / `#lose` /
`#lvlN+kind` / `#adr`, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `crit` (steers), an optional `slick`, `ground`, `lip`
(`groundAt(z,x)`) and `pal`. Pooled Points particles + rings, pooled bullets/bombs/
grenades, Web Audio sfx + wind bed + clacks + music, chase camera, composer, `PALS[]`.
World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player; shot.mjs `auto:<ms>,<lvl>,<every>`.
**Rock shading**: `rockTri(mat,tile,strata)` patches any MeshStandardMaterial with a
world-space triplanar noise + strata pass (see below). Used by `M.grock`, `M.rock`, the
canyon walls, the scree ribbons and the canyon floor.

## OLD ROUNDS (compressed)
- R1-R5: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, SHARPESHOOTER,
  endless LONG HAUL; HURDLE/STACK/VENT, NEAR MISS + bullet-time, live star gates.
- R6-R9: legibility, dust-chase sign, slide, camera rig; WALLX 31, level select; TORN DECK,
  SWINGING WRECK, BULL, THROWER, WAVES, results crane; WARM-UP ZONE, four STAGES per run,
  RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, wall UV retile, cliff vertex colours; SHADOWS FIXED, plank
  deck, PMREM env, motes + light shafts, brass HUD.
- R13: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, runs 17-19, medal scorecard.
- R14: WANTED RIDERS (bounty board), outfit unlocks, time medals, named combo tiers.
- R15: gorge mid-distance layer, `DBG.auto` bot, real fps counter, distance-spaced bounty riders.
- R16: gamepad + touch input, run rail with stage ticks, single banner queue.
- R17: ART/LIGHTING PASS — metric rock tiles, sun-dominant lighting, dust fog, speed lines.
- R18: THE CATTLE CAR (BOLT / BULL-DOGGE), THE IRONCLAD (punch rings off), runs 20-21.
- R19: camera push-back for 45 m of readable deck; car ENDS legible; crimson cape; loot outline.
- R20: run rail rebuilt as brass instrumentation with true stage flags; banner ribbon; level
  select scrolls; results panel scrim; menu next-run hook; crate bands; abutments pushed back.
- R21: K.O. payout bug fixed (score actually moved); camera deck-centred; mercy zone tuned;
  HUD chips cut from 11 to 8; feed repeat merging; pause/results scrims; scree ribbon rebuilt.

## ROUND 22 — VISUAL QUALITY AND ART DIRECTION

### The 10 problems I saw, and what I did about each
1. **THE ENTIRE NEAR FIELD WAS FLAT SHADED, UNTEXTURED COLOURED TRIANGLES.** Every rock mass
   in the gorge (buttresses, rim spires, near terraces, bridges, abutments) is an InstancedMesh
   sharing one UV set; R15 gave up on the map ("flat shading plus per-instance value does the
   work instead") and that is literally what twenty-one rounds of screenshots showed: two or
   three huge flat triangles filling the left and right thirds at 12 m from the lens. There is
   now a **world-space triplanar rock pass** (`rockTri`, ~70 lines): the detail is sampled in
   the fragment shader from world position, blended by the TRUE geometric face normal taken
   from `dFdx/dFdy` (so it is correct on flat-shaded AND instanced geometry), three decorrelated
   noise channels from a procedurally generated tileable noise texture, plus world-Y sandstone
   beds and a contact-darkening term. Every face of every slab now has sandstone grain at a
   fixed scale. This is the biggest single change in the round.
2. **THE WHOLE FIRST ACT WAS ONE ORANGE COLOUR.** The palette was `i % PALS.length`, so runs
   1-6 were dawn gold, noon, hot ochre and THREE MORE AMBER runs back to back. The first six
   runs now walk dawn -> noon -> ochre -> **JADE GORGE** (a cool green morning, the deliberate
   contrast beat) -> dust-storm teal -> late amber. Level 4 in particular is now a cool/warm
   split picture instead of orange on orange.
3. **THE NEAR TERRACES WERE A SLAB OF FLAT COLOUR IN YOUR FACE.** At x = 10.5-18 m with tops up
   to y = +5 they stood 5 m ABOVE the deck 12 m from the lens and ate both thirds of the frame.
   They are now x = 13-23 m with tops held at y = -13..-1.5, denser (230) and shallower: the
   lane and the horizon stay open and the speed reads from silhouette parallax instead of mass.
4. **THE SHADED HALF OF THE GORGE WAS A BLACK HOLE.** R17's "cut the bounces to a whisper"
   overshot badly: the -x cliff and every ledge on that side rendered near 0.08 luminance — a
   featureless black mass with a hard straight top edge, which draws the eye worse than flat.
   Sky bounce 0.52 -> 0.95 (day) / 0.92 -> 1.05 (night), warm bounce 0.36 -> 0.52, environment
   0.32 -> 0.36, and the shader's contact term floor 0.62 -> 0.74. The shaded rock keeps its
   grain and its hue again.
5. **THE ROCK BRIDGES WERE SMOOTH BEIGE PIPES GLUED ACROSS THE SKY.** A squashed icosahedron
   reads as plastic plumbing at the vanishing point. They are angular jittered slabs now with
   four broken rock lumps hanging under each span, lifted from y = 21-29 to 27-34 and thinned —
   at the old height a 70 m span was a CEILING that roofed over the top fifth of the frame and
   killed the sky.
6. **THE SKY HAD A HARD VERTICAL SEAM** straight up the middle, in every shot: the far ridge
   rings were profiled by `fbm(i*0.09)` over the segment INDEX, so the last vertex never matched
   the first. The profile is now driven by cos/sin of the angle, which is periodic by
   construction.
7. **THE MID-DISTANCE HAZED OUT TO ONE EMPTY PALE SHAPE.** The far buttes were tinted to the
   same value as the sky, so the vanishing point had no silhouette at all. They are pulled down
   in value and toward the rock hue (`haze lerp rock 0.42 -> 0.62`, x0.84 day / x0.62 night).
8. **THE CLIFF STILL READ AS TIMBER BOARDING.** Not the tile this time — the BUMP. `bumpScale`
   1.5 at a grazing angle turned the tile's vertical fractures into carved planks. 1.5 -> 0.7,
   with the world-space strata doing the surface work instead.
9. **TWO HIGHLIGHTER LINES AND A PALE BAND RAN THE WHOLE CONSIST.** The curb stripe was
   0xd0a86a (near cream), so the loudest thing in every frame was the paint, not the hazards,
   and every car end flashed a bright band across the deck. It is rusty ochre 0x9c6330 now.
10. **THE FEED PRINTED AN UNLABELLED "+120".** Every other pickup names itself; the loot bag
    paid a bare number in the corner. It is "LOOT +120" now.

### Iteration inside the round (found by looking at my own shots)
- First triplanar pass used a 0.74-1.20 mottle range at 4 m tiles: every cliff turned into
  **camouflage / mould blotches**. Mottle cut to 0.89-1.10 and the BEDS pushed up instead.
- Second pass used one 4 m bed period with a 9-radian noise warp: the cliffs turned into
  **bacon stripes**. Warp cut to 2.2 rad and a second slow 11 m bed frequency added on top, so
  the courses are irregular rather than a stripe pattern.
- `roughnessFactor` is not in scope at `<map_fragment>` — the bed/roughness link had to move to
  `<roughnessmap_fragment>` or the whole rock shader failed to compile (four shader errors).

### Verified with shot.mjs (zero console errors on every shot)
Menu; first 10 s of run 1 with W/A/D; a 26 s bot run of run 1 (dies at 432/820 m, **59-60 fps
held throughout**, 9 480 points); level 4 on the new jade palette; the lose panel.

### Still weak (round 23 starts here)
- **THE BOT STILL DOES NOT FINISH RUN 1** (432/820 m this round, 535 last). Nobody has watched
  a full run and the ironclad / cattle car are still unplayed by anything but `DBG.mk`. This is
  still the biggest hole in the game and it is a GAMEPLAY hole, not an art hole.
- **THE STRATA ARE STILL A TOUCH TOO GRAPHIC.** Two bed frequencies fixed the bacon stripes but
  on the shaded cliff the courses are still regular enough to read as painted bands at 40 m.
  The next step is a per-instance / per-region phase offset so no two stretches of cliff share
  a bed pattern, and possibly breaking the bed line with a second noise on Z.
- **THE RIDER IS STILL A RED BLOB FROM BEHIND.** The crimson shawl does its job (he is readable
  on every palette) but at 20 m he is a hat, a red band and a cream sack. He needs a real
  silhouette: narrower shoulders, a visible leg cycle, and the shawl broken up.
- **THE LOOT BAG IS A GLOSSY ORANGE SPHERE** with a black outline. R19 darkened it and it is
  still the most blown-out object on the deck at 15-25 m.
- **THE PLAYER CLIPS THROUGH CRATE STACKS AT THE CURB.** A STACK car's crates sit in the lane
  edge and the rider walks into them during warm-up instead of being pushed out.
- **NO NEW VERB.** A boon draft at each STAGE break (+1 heart / double dyn / x2 loot value /
  faster adrenaline) is still the obvious missing system; medals are still only shown, never
  spent.
- **THE FEED AND THE WORLD POP-UPS ARE STILL TWO SYSTEMS** saying the same thing, and the
  "GO!" banner still lands over the vanishing point.
