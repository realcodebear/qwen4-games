# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass SPIRIT LANTERN in your hand and a viewfinder. Aim, CLICK, the wisp
bursts into sparks and "+100" floats up. **12 floors, 14 wisp species** + the house throwing
furniture, per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties,
the SPIRIT STORM, star-gated RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor,
best scores saved. `#all` opens every floor.

## Rounds 0-25 (summary — all still in the build)
- **R0-R5** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; species table + endless Vigil.
- **R6-R11** per-floor palettes, real wood/wall/stone/rug textures, brass UI; MIRROR echoes, SWORN
  chained pair, floor 9 CHAPEL; per-floor CURSES with multipliers, EMBER, RELOADS, pars, robe
  geometry, torch exposure, camera recoil + muzzle light, footsteps.
- **R12-R15** cool moon fill, LEECH, THIEF, POLTERGEISTS, floor 10 BALLROOM, fifth bounty,
  pointer-lock whip fixed; THE HOUSE WAKES; telegraphy; TARGET + rank; brass win/lose/pause cards.
- **R16-R21** the TORCH view-model + gauntleted hand; `.pol` CSS collision; a real VALUE pass on
  the wisp shader; responsive-first bug pass; killed the "glowing balloon wisp" rim.
- **R22 ART DIRECTION**: point-blank dissolve, cloth drapery, lamp ramps, moon key + emissive
  partitions, ceiling plaster, sepia polaroids, the objective promoted, white "pearls" on the robe.
- **R23 NEW CONTENT**: BROODMOTHER + BROOD HARVEST, "SILENCE n BROODS" bounty, FLOOR 12 THE ASYLUM,
  "THE HATCHING" x2.2 curse, brood in the Vigil mix from wave 15.
- **R24 FUN AND DEPTH**: the SPIRIT STORM (`F`: frenzy meter, 7 s of half-speed wisps, lit house,
  double points, bounty + win-card bonus); blunt dome cowl, slanted eye slits, torn hem.
- **R25 FULL-PLAYTHROUGH POLISH**: the searchlight rebuilt as a SPIRIT LANTERN, the bottom HUD
  pile-up untangled, the floor-12 objective un-clipped, CSS tick boxes, lining figures, the danger
  vignette turned into a red RIM, wisp palette cooled, capture FX shrunk, the hand re-valued.
- **R26 BUGS / CONTROLS / CAMERA**: the per-frame eye update was erasing the slits (every wisp had
  round owl headlights for 24 rounds — now fixed); point-blank robe opacity floored; the
  view-model's "golden banana" arm rebuilt as a dark coat that exits the frame; the storm banner
  replaced with a real plate; floor clutter lifted out of black holes; floating eyes gated on the
  body; floor 1 grace; the polaroid label un-clipped.

## Round 27 — ART DIRECTION: LIGHT, MATERIALS, GROUNDING (this round)
Focus: lighting / materials / colour / composition. Read 15 PNGs (menu, floor grid, floor 1 spawn,
aim, snap, storm, window wall head-on, win card, pause, floor 12) as a hostile reviewer.

### The ten worst things, and what I changed
1. **NOTHING IN THE GAME CAST A SHADOW.** 26 rounds of "the furniture floats", "the books are
   hovering tiles", "the room is a paper model" all came down to `renderer.shadowMap` never being
   enabled. It is on now (PCFSoft) with the lantern spot casting: `mapSize 1024`, near .4 / far 26,
   `normalBias .022`, radius 2.2, and every level mesh over a size threshold casts + receives.
   Measured **60 fps** with it on, floor 1. This is the biggest single visual change of the round.
2. **EVERY LIGHT SOURCE WAS A FLAT ORANGE PAPER TRIANGLE.** 40+ candle flames, every chandelier and
   candelabra used one `MeshBasicMaterial({color:0xffa04a})`, so a flame was a hard-edged silhouette
   that bloomed as a *triangle*. Replaced with a tiny additive gradient shader: white-hot at the
   wick, amber body, dying transparent tip, hot core column. Every flame in the mansion is now a
   flame. Cheapest huge win in the file.
3. **THE WINDOW WAS A FLAT BLUE CARD WITH AN ORANGE STRIPE** — the "most unfinished asset" for ten
   rounds, sitting in the brightest corner of the frame. It is now an **arched leaded-glight window**:
   a real arch silhouette (ShapeGeometry, alpha), night sky + moon and halo, cloud banks, recursive
   bare-tree branches, a diamond leaded lattice with solder highlights, heavy stone mullions, dust,
   a warm candle smear at the sill, a stone reveal extruded into the wall, and two folded velvet
   drapes hung either side. (The drapes first came out hot MAGENTA — the shared crimson fabric under
   the 30 cd moon light — they have their own near-black oxblood material now.)
4. **THE CEILING WAS A FLAT DARK GRID EATING THE TOP THIRD.** It was one colour with four straight
   lines — graph paper. `ceilTex` is now a **coffered plaster ceiling**: recessed panels with a hard
   shadow on the away-facing edges and a lit lip on the other two, a stepped moulding ring, a
   plaster rosette key-stone in every coffer, rib lines, plaster grain, water staining and hairline
   cracks. The top of the frame is architecture now, not a debug grid.
5. **THE WAINSCOT WAS A FLAT ORANGE BAND WITH A HARD TOP EDGE** running the full width of every
   wall. New `wainTex`: fielded walnut panels — recessed field, lit top-left lip, shadowed bottom
   edge, stiles and a moulded cap — tinted from the floor palette per theme.
6. **THE SEVEN PORTRAITS WERE PALE EGGS WITH TWO DOTS** on mauve (a cartoon face at 3 m). Rewritten
   as oil portraits: a dark varnished ground, a rim-lit bust in a dark coat, hollow eyes with one
   glint, a pale collar, craquelure, grime and a varnish vignette. 80% black, as they should be.
7. **THE MOON FLOOR DECAL WAS A FLOODLIGHT.** The additive blue pool under each window (opacity
   .28) washed the boards into a flat blue-grey sheet and killed the wood read. Now .13 — a hint.
8. **OFF-SCREEN WISP LABELS PARKED ON TOP OF THE HUD.** The distance chips were clamped to the
   screen but not to the panels, so "19m" printed over the bounty list. The safe box now keeps
   clear of both top panels and the bottom bar cluster (MX 92 / TOP 208 / BOT -168).
9. **NO CONTACT GROUNDING.** Real shadow maps go soft past ~10 m, so every prop also gets a baked
   radial contact-shadow decal (one InstancedMesh over every partition box and prop spot), which is
   what actually sells "it is resting on the boards" at 20 m.
10. **THE NEAR FIELD AND MID DISTANCE HAD NO PRACTICALS.** Wall sconces exist in the build and read
    beautifully once the flames were fixed (brass bracket + candle + bloom at 6-14 m), and they now
    carry the middle distance instead of a global ambient lift.

11. (bonus, found on the last pass) **THE PARTITION SLABS WERE FLAT BLUE CARDS.** A `.22` emissive
    tinted 35% toward the moon colour made every free-standing wall in the room glow like a light
    panel — the last "unfinished asset" read left. It is a barely-there floor value now (.07 / 10%).

### Verified this round
Zero console errors on: the menu, the floor grid, floor 1 (spawn, walk, aim, snap, chain x2, bounty
chip, polaroid strip, storm bar), the window wall head-on, the win card, pause, floor 12 THE ASYLUM,
and **60 fps** with shadow maps on.

## Still weak (start the next round here)
- **THE WISP IS STILL A PALE BLOB.** This is now the #1 problem in the game. The body reads as a
  bright pale-blue inflatable with two dark slits, and **the hem is a hard-cut tube hanging in the
  air** — the lathe ends at a flat rim with no fade, so at 8-15 m it looks like a plastic bag on a
  stick. Fix: (a) ramp the robe alpha to zero over the last .35 m of the profile so it dissolves
  into mist, (b) drop the body value at hunting distance and let a cool RIM light carry the
  silhouette instead of a flat fill, (c) add a soft floor pool / shadow under each wisp so it is
  anchored, (d) the "captured" wisp that rises to the ceiling renders as a big dark navy egg.
- **THE FLOOR STILL READS FLAT WHEN THE TORCH IS ON A WALL.** The boards only show grain inside the
  beam; anywhere else the bottom third is a smooth grey-purple gradient. A cheap floor sheen /
  roughness map (the specular streak from the candles) would fix it without more light.
- **FLOOR 12 IS STILL THE FOYER IN A WARMER TINT.** `buildLevel` is ONE shared generator; per-floor
  set dressing (asylum tile + iron bedframes + caged bulbs; nursery cribs; cellar barrels; crypt
  sarcophagi; ballroom dance floor) is still the biggest missing FEATURE in the game.
- **THE DRAPES ARE NOW FLAT DARK SLABS.** They lost the crimson and the fold shading reads as two
  black boards. They need a lighter oxblood with a stronger fold normal (or a bump map).
- **THE LANTERN FIST IS STILL A SHAPE** at the corner of the frame, and the sleeve is a black
  diagonal stripe.
- **THE STORM IS UNBALANCED** (fill rate is not scaled by floor size) and **THE DIFFICULTY CURVE IS
  LINEAR IN COUNT** — no pressure ramp WITHIN a floor.
- **THE SCREECH, VEIL AND SEANCE TABLE ARE STILL UNVERIFIED** visually in play.
- **AUDIO IS ALL STINGS.** The procedural score (`musicTick`) has never been heard in a review.
