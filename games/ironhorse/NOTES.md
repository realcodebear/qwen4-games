# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks and the SPINNING WINDMILL, jump the gun-car
burst, punch or stomp bandits, SWAT HAWKS out of the air, BOLT loose longhorns over the
side, STOMP the ironclads, hunt the WANTED riders, DRAFT a boon at every stage break,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
5 hearts on the opening runs (3 later), 3 stars, a rank letter, a time medal, a live PB,
best score in localStorage, 5 rider outfits, 24 runs + endless LONG HAUL, level select,
`#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr` / `#draft` / `#dump`,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `mills`, `air`, an optional `slick`, `ground`, `lip`
(`groundAt(z,x)`) and `pal`. Pooled Points particles + rings, pooled bullets/bombs,
Web Audio sfx + wind bed + clacks + music, chase camera, composer, `PALS[]`.
World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player; shot.mjs `auto:<ms>,<lvl>,<every>`.
`rockTri(mat,tile,strata)` patches any MeshStandardMaterial with a world-space triplanar
noise + strata + distance-detail pass. Screen-left is +x, i.e. the SHADED wall.
**applyPal() OVERWRITES light colours/intensities every level load** — tuning a light's
constructor colour does nothing. Touch `applyPal` (or `TINT[]`).

## OLD ROUNDS (compressed)
- R1-R9: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, sharpshooter,
  endless LONG HAUL; hurdle/stack/vent, NEAR MISS + bullet-time; legibility, slide, WALLX 31,
  level select; TORN DECK, SWINGING WRECK, BULL, THROWER, WAVES, results crane; WARM-UP ZONE,
  four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, wall UV retile, cliff vertex colours; SHADOWS FIXED, plank
  deck, PMREM env, motes + light shafts, brass HUD.
- R13-R16: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, runs 17-19, medal scorecard; WANTED
  RIDERS, outfit unlocks, time medals, named combo tiers; gorge layer, `DBG.auto` bot, real
  fps counter; gamepad + touch input, run rail with stage ticks, single banner queue.
- R17-R21: ART/LIGHTING PASS; THE CATTLE CAR + THE IRONCLAD, runs 20-21; camera push-back,
  crimson cape, loot outline; run rail as brass instrumentation; K.O. payout bug, camera
  deck-centred, mercy zone, HUD chips cut to 8, pause/results scrims.
- R22-R24: world-space triplanar `rockTri`, palette re-order, THE DRAFT, THE CANYON HAWK,
  THE WINDMILL CAR; THE RIDER REBUILT FROM ZERO + difficulty curve rebuilt; draft clock, live PB.
- R25: LIGHTING + GRADE PASS (totals down ~35 %, no black MIX); rider's third value.
- R26: CAMERA REFRAME (rider ~2x bigger), lateral lock, FOV clamped, DUST ECONOMY REBUILT
  (gap 30 m, danger ramp 22->4 m), the DUST GAUGE, adrenaline now throws the wall back 11 m,
  rock detail octaves at distance, bandit's back is a shirt, bounce light desaturated.

## ROUND 27 — THE FRAME STOPPED BEING SEPIA

### The 10 worst problems (shot.mjs, 9 screens, harsh review)
1. **ONE HUE, EDGE TO EDGE.** Deck, cliffs, crates and rider were all the same warm tan; the
   only cool thing was the sky. Twenty-six rounds of notes said this and nothing fixed it.
2. **THE SHADED WALL WAS PURPLE-BROWN.** Not navy any more but still a warm maroon mass in
   the left third, with a lavender patch on it.
3. **THE VANISHING POINT WAS A WHITE HOLE.** The loco carried two additive sprites plus its
   steam at the exact centre of a 300 m corridor; bloom clipped everything 80 m+ to paper
   white, so the whole depth of the level was invisible.
4. **THE RIDER WAS A SILHOUETTE** — black hat, black vest, near-black plank deck, darkest
   part of frame.
5. **THE RUN'S ONLY CLOCK WAS AN INVISIBLE BAR.** `#dustGf` grows from 0 % and the track is
   near-black on a near-black panel: at a comfortable 34 m the gauge is an empty slot.
6. **A HARD BRIGHT BAR STOOD IN THE SKY** — a 10x60 m additive light-shaft quad at 300 m is a
   35 px stripe with a hard vertical edge; bloom made it a lightsaber. The most debug-like
   object in the frame.
7. **THE NEAR TERRACES WERE TWO FLAT QUADS** in the bottom corners, the largest single masses
   in frame and the flattest.
8. **RUN 1'S ONLY OBSTACLE WAS AN ORANGE BOX ON AN ORANGE DECK** (mix: flat, flat, crate).
   No cool shape anywhere, nothing to react to at a glance.
9. **THE FILL LIGHT COLOUR WAS SET IN THE WRONG PLACE.** R26 "fixed" the cornflower bounce by
   editing the light constructor; `applyPal` overwrites it with `pal.hemiSky`, and pal 3's
   hemiSky is 0xd8c8e8 — lavender. Two rounds of tuning did nothing.
10. **THE RIM SPIRES WERE CREAM AGAINST THE SKY**, so the horizon line had no silhouette.

### What I changed
1. **A REAL COMPLEMENTARY SPLIT.** Buttresses, rim spires and near terraces now branch on
   `lit`: the sunlit side keeps the ochre albedo, the shaded side is COOL SLATE
   (`q*0.86, q*0.94, q*1.06`). `pal.wallShade` goes 48 % toward 0x8ea6b8 instead of 26 %.
2. **THE BOUNCE LIGHT IS ACTUALLY COOL NOW** — fixed in `applyPal`: hemiSky desaturated 62 %
   toward 0x8fb0c4, intensity 1.05. The warm back-bounce `fill2` is cut 0.52 -> 0.26, the hemi
   ground colour from a saturated brown to a cool slate, so nothing drags the shadow warm.
3. **THE VANISHING POINT HAS ITS VALUE BACK.** Fog pulled to 0.58 and pushed cool; the loco's
   lamp glow 0.9 -> 0.42 and shrunk to 3.2 m, its body wash 0.32 -> 0.13. You can now see
   200 m of consist, the WANTED poster and the far cliffs.
4. **THE HERO LIGHT.** A tight 5 m PointLight welded 2.5 m above and 1.4 m behind the rider
   (brighter while invulnerable, +40 % during adrenaline). He lifts off the planks without
   flattening the lighting anywhere else.
5. **THE DUST GAUGE IS AN INSTRUMENT.** 11 px brass track with an inset highlight, a hard red
   danger notch at the 80 % ramp line, a min-width fill so it is never empty, and the metre
   readout in its own bordered pill.
6. **THE SHAFTS ARE HAZE, NOT SABRES.** Wider (16-30 m), a third of the opacity, still soft.
7. **THE TERRACES ARE RUBBLE.** Another value step down (they sit in the gorge's own shadow,
   which is right) and every one gets a hue roll: cool shale or iron-stained rust.
8. **CRATES ARE VERDIGRIS** (0x3f6f68 / 0x27443f) — the same painted-steel family as the water
   tanks. The thing you must dodge is now a cool shape against warm wood in every palette.
9. **THE RIM SPIRES ON THE UNSUN SIDE ARE NEAR-BLACK SLATE**, so the horizon has a real
   silhouette line against the sky.

### Verified with shot.mjs (zero console errors on every shot)
Menu; a full 12 s bot run of RUN 1 with 8 screens of play; `#win`; `#lose`; the results panel.

### Still weak — round 28 starts here (honest)
- **THE CLIFFS ARE STILL CRUMPLED PAPER.** Big flat facets, no silhouette relief on the top
  edge, no contact AO where the wall meets the deck. The albedo split helped a lot but the
  GEOMETRY is the problem now — it needs displaced vertices or a normal map, not more colour.
- **THE PICTURE IS STILL WARM-DOMINANT.** The right cliff is a large cream wall. The cool
  accent exists but it is on props, not on any big surface. A cool mid-value on the DECK
  (the largest surface in frame) is the next obvious lever and I did not have time for it.
- **THE LOOT HALO STILL BLOOMS A GOLD DOME OVER THE RIDER'S HAT.** The `near` gate is still
  measured from the LENS, not the rider. Third round this has been on the list. It is a
  one-line fix I keep not doing.
- **THE HERO LIGHT IS A BLUNT INSTRUMENT.** It lifts the rider but also lifts the two metres
  of deck under him, which slightly flattens the plank grain. A back-rim spot would be better.
- **THE MENU BACKGROUND IS NOW DARKER AND MUDDIER** than the gameplay — the fog cut carries
  into the menu scrim. It wants its own brighter palette or a lighter scrim.
- **THE HAWK AND THE WINDMILL HAVE STILL NEVER BEEN SEEN ON CAMERA.** `#lvl23+wind` keeps
  landing on an empty deck. Needs a `DBG.mk` that freezes the rider and lights the car.
- **LEVEL LENGTHS ARE STILL NOT MONOTONIC** (run 19 is 2900 m, run 20 is 2100 m).
- **ADRENALINE STILL FILLS IN ~6 s** and the bot never spends it; the gain rates have never
  been tuned, only the payout.
- **NO UNLOCK IS TIED TO THE HEART TANK**; the 5-heart opening runs may still be too easy.
- **THE HUD IS STILL EIGHT CHIPS IN TWO COLUMNS OF DIFFERENT HEIGHTS** with seven accent
  colours between them (red hearts, green loot, gold bounty, blue ADR, cyan clean, orange
  pace). It works, but it is a rack of parts, not one instrument.
