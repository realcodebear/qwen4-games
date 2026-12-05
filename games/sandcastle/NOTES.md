# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **17 foe kinds**, **21 beaches** + an **Endless Tide**
bonus mode + a **STORM SURGE** modifier, 5 bonus goals per beach, 3-card tide gift draft,
2 tide powers, **7 towers**, a **PEARLS meta shop** (6 permanent upgrades).
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, spots, draft, pick, zoom, …).
  Harness: `node shot.mjs games/sandcastle/index.html … eval:… shot:name`.

## Rounds before R26 (summary)
- **R00-R06** skeleton: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop, camera rig,
  art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome), unlock curve, end screens.
- **R07-R12** coast wobble, dunes, tide jelly, reef medic, beaches 9-15, ENDLESS TIDE, decor,
  tide powers, 3-card gift draft (12 perks), wave escalation, damage numbers, castle damage state.
- **R13-R18** spitter goo / broodmother / sandhopper, camera pitch, beaches 16-19, bonus objectives
  with live HUD chips, king boss bar, streak multiplier, toast column, end-card side panel,
  INKSQUID / LEECH / WARDEN, honest goal chips.
- **R19-R22** PEARLS + TIDE SHOP, threat auras, sea as a tessellated ring disc, seamless `tileNoise`,
  worn crab lanes, pad snapping + keyboard placement, HUD stack, coastline-fit camera, colour grade.
- **R23** SURF RIPPER + wet slick, CORAL NEST, GHOST CRAB veil, 7th tower (URCHIN SNARE), beaches
  20-21, float stacking, build bar refit for 7 cards.
- **R24** STORM SURGE replay modifier, in-beach difficulty ramp, second outer pad ring, HUD board
  rebuilt 7x3 so everything fits 720p.
- **R25** burrows baked to 5 draws, pads rebuilt as one raked decal, foe contrast pass, critical-HP
  vignette retuned, HP bars tied to bodies, THREAT METER, bloom + auto-off, `DBG.place` hardening.

## Round 26 (this round) — BUGS, LEGIBILITY, THE FIRST TEN SECONDS
### The 10 worst things I saw (16 screenshots: menu, level select, beach 1 build, beach 1
### wave, beach 17 wave 1, draft, win card, lose card, plus zoomed-in pad inspection)
1. **THE BUILD PADS WERE RENDERING INSIDE-OUT — A REAL BUG.** `padTexture()` returned a raw
   `THREE.CanvasTexture` with no `colorSpace`, so three treated the canvas as LINEAR and pushed
   every value out to sRGB. The "dark damp imprint" came out **paler than the sand**. 21 rounds of
   "I can't see where to build" was one missing line. `bangTexture()` had the same bug.
2. **Floating text was a word salad.** ~90 numbers plus a word per mechanic ('SNAP!', 'glance',
   'clank', 'VEILED', 'SPAWN', 'JAMMED', …) at 24px with a 3x pop and a 2.3 s life. Beach 17 was
   unreadable; numbers lingered over empty sand for seconds after the foe was gone.
3. **The threat chip shouted SUICIDE on the first screen of the first beach** — it compared the wave
   against a DPS of nothing and told a new player to kill themselves before they placed anything.
4. **The coaching line sat dead centre over the castle and the far beach** (`#sub` at top:160), the
   two things you must see when a wave arrives; `#msg` (top:84) overlapped `#foes` (top:58).
5. **STREAK x9 was bare orange letters straight onto the sky** — unreadable against sea and sand.
6. **Foes were smaller than the towers they attacked.** Walkers had been scaled down to 1.14 in R19
   and at fit distance a crab was ~30 px; you watched the HUD instead of the beach.
7. **The intro camera flew in from 38 units over 1.2 s**, so for the first second every pad the
   player aimed at slid out from under the cursor.
8. **The ghost range ring painted a flat .15 green disc across half the island** — it read as a
   rendering artefact, not as reach.
9. **The end card cropped the island bottom-right with a dead band of flat grey grazing sea** on the
   left third, and the win confetti launched at y=10-14 hung in the sky like floating debris.
10. **Nothing marked a free pad at a glance.** With a card in hand the highlight was a .5 amber ring
    that vanished into the sand; the only way to learn the build spots was to sweep the mouse.

### What changed
- **THE PAD BUG IS FIXED** (`padTexture`, `bangTexture`): both canvas textures now declare
  `SRGBColorSpace`. Pads render as mid-brown raked discs with a bold cream dashed rim — plainly
  darker than dry sand but not black, so they still cannot be mistaken for a burrow hole.
- **PINS**: every free pad grows a small amber down-cone that bobs while a card is in hand (1.45x on
  the hovered pad). The build spots are now findable from across the island at a glance.
- **FLOAT DISCIPLINE**: `chat(key,…)` rate-limits every flavour word per key (1.4-3 s) and draws it
  small; `dmgNum(e,…)` rolls damage up per foe over a 0.43 s window so three guns on one crab print
  ONE number, not three overlapping smears; hard cap of 11 small floats in the air; base size
  24px -> 19px, pop 3.2x -> 2.4x, life 2.3 s -> 0.95 s, rise 2.4 -> 1.75.
- **THREAT WORDS**: `TRIVIAL / MANAGEABLE / HEAVY / BRUTAL / OVERRUN`, and **BUILD NOW** when you own
  no towers at all.
- **HUD DE-COLLISION**: `#sub` moved to a bottom strip above the build bar, `#msg` to top:96,
  `#bossbar` to top:142, and the streak is now a real gold chip (top-right) instead of bare letters.
- **FOE SCALE** back up (walker 1.14 -> 1.28, hermit .98 -> 1.06, gull 1.0 -> 1.12, king 1.26):
  still under the R19 value that "swallowed the castle", but the foe is no longer smaller than its
  own counter.
- **CAMERA**: intro shortened (1.0 -> .55, start dist 31) so the first click lands where you aimed.
  End camera steepened (el .40 -> .62), pulled to d=34 and shifted less sideways: the whole island
  now fits the right half with no grey sea band.
- **Ghost range** disc .15 -> .05 with a weaker inner edge — reach reads as an outline.
- **Win confetti** launches at y=6.5-9 over the castle instead of y=10-14 in the sky.
- Verified end to end with ZERO console errors: menu -> level select -> beach 1 -> real mouse build
  (card + pad click, shells deducted, tower snapped to the pad) -> wave -> draft -> win card ->
  lose card -> beach 17 wave 1. 60 fps throughout.

### Still weak (honest list for round 27)
- **Tower silhouettes are STILL the weakest read on the board** (fourth round on this list). The
  Bucket Cannon is a blue bucket, the Crab Trap a yellow cone with a red cap, the Sun Ray a gold
  hoop. They need real shapes, a dark base plate and a per-tower pennant so they read at fit distance.
- **Wave pacing on the early beaches is flat**: beach 1 is 5 crabs that cross in ~12 s with nothing
  to do. The build phase is longer than the wave.
- **Draw calls are still unbounded** (~970 with 16 foes before bloom). Foe shadows, threat auras,
  bubbles and now the pad pins are individual meshes; they want one InstancedMesh each.
- **The start screen still crops the island at the bottom** under a wall of nine control chips —
  it reads as a manual page, not a title screen.
- **STORM SURGE is still a modifier, not a mode** — same wave tables as the normal run.
- **Endless HP still scales linearly** with no ceiling or shaping.
- **No music variation**; one ambient loop for all 21 beaches.
- **The pads are now dark; the risk is the opposite one** — on the wet near-shore sand they can
  read as shallow pools. If round 27 sees confusion, warm the interior rather than the rim.
