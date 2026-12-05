# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **17 foe kinds**, **21 beaches** + an **Endless Tide**
bonus mode + a **STORM SURGE** modifier, 5 bonus goals per beach, 3-card tide gift draft,
2 tide powers, **7 towers**, a **PEARLS meta shop** (6 permanent upgrades).
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, spots, draft, pick,
  zoom, pearls, buy, ups, surf, ...). Harness: `node shot.mjs games/sandcastle/index.html ... eval:...`.

## Rounds before R25 (summary)
- **R00-R06** skeleton: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop, camera rig,
  art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome), unlock curve, end screens.
- **R07-R12** coast wobble, dunes, tide jelly, reef medic, beaches 9-15, ENDLESS TIDE, decor,
  tide powers, 3-card gift draft (12 perks), wave escalation, damage numbers, castle damage state;
  enemy models rebuilt; shared geometry cache; ART pass (ocean rewrite, surf ribbons).
- **R13-R18** spitter goo / broodmother / sandhopper, camera pitch, beaches 16-19, bonus objectives
  with live HUD chips, king boss bar, streak multiplier, toast column, end-card side panel,
  burrow telegraph, INKSQUID / LEECH / WARDEN, honest goal chips.
- **R19-R22** PEARLS + TIDE SHOP, threat auras, sea rewrite as a tessellated ring disc, seamless
  `tileNoise`, sand large-scale breaks, worn crab lanes (instanced), pad snapping + keyboard
  placement, HUD stack, coastline-fit camera, warm/cool grade, per-instance decor colour.
- **R23** SURF RIPPER + wet slick, CORAL NEST hatchling pump, GHOST CRAB veil, 7th tower
  (URCHIN SNARE), beaches 20-21, float stacking, build bar refit for 7 cards.
- **R24** STORM SURGE replay modifier (x2.1 castle damage, +50% foe HP, +30% shells, x2 score,
  per-beach best), in-beach difficulty ramp `1+i*.075+i*i*.016`, a second outer pad ring, board
  rebuilt 7x3 so everything fits 720p, burrows shaded, towers planted in darker sand.

## Round 25 (this round) — FULL PLAYTHROUGH POLISH
### The 10 worst things I saw (16 screenshots: menu, board, beach 1 build + wave, beach 17
### wave 1 with 36 foes, win card, lose card, re-shoots after each fix)
1. **Burrows and build pads were the same shape.** Both were a pale ring around a dark centre,
   so on the late beaches you could not tell "a foe comes out of there" from "build here".
2. **A burrow was 15 separate meshes** (dome, funnel, floor, lip, rim, collar, 9 clods), each
   with its own material and shadow — ~330 of the 1150 draw calls in a late wave.
3. **Late-beach foes were beige on beige.** Sandhoppers `0xffe27a` and worms `0xe8b877` on a
   `0xe8cf9a` beach: beach 17 filled the screen with pale blobs that were the sand's own value.
4. **The critical-HP pulse turned the whole game pink.** A 110px/30px red inset vignette washed
   sky, sand and sea rose at 30% castle — it read as a rendering bug, not as urgency.
5. **HP bars hung over empty sand.** A tunnelling worm's bar stayed on screen with no body, and
   every bar was a 1.5x-scaled white stick detached from anything.
6. **No wave threat information at all.** The incoming chip listed icons only; the only way to
   know if the next wave needed two more guns or six was to remember the HP table.
7. **No post-processing** (fifth round in a row on this list) — sun beam, sea glitter and the
   urchin glow were clipped flat colour.
8. **Pads were 5 stacked discs plus a floating shell torus** = 90 draws and a pale ring with a
   white dot in the middle (the "white coin" that kept showing up on the sand).
9. **`DBG.place('cannon',…)` threw** and left `selected` set to a bad key, which then crashed the
   render loop on `TYPES[selected].name` — a debug helper that can brick the game.
10. **The end card crops the island off the right edge** and the start screen crops the island at
    the bottom; the win/lose buttons are plain yellow rectangles unlike every other button.

### What changed
- **Burrows rebuilt as mounds with a slit and BAKED** (`buildBurrows`): one sand dome, one darker
  asymmetric berm + clods, one dark slit lens, one contact shade, one warn ring — 5 draws instead
  of 15 (+shadow). No torus rim, no pale collar, so a burrow can no longer be mistaken for a pad.
- **Build pads rebuilt as ONE raked decal** (`padTexture()`): damp imprint, parallel rake tines
  clipped to the circle (concentric rings read as an archery target), and a DASHED rim. 3 draws
  instead of 5, the floating shell is gone, and amber now only appears when a card is in hand or
  the pad is hovered (base highlight 0.30 -> 0).
- **Foe contrast pass**: sandhopper `0xffa41f/0xa8520c`, worm `0xc05a34/0x7a3a1e` (mesh + icon +
  particle colours) — a flood of hatchlings now reads as one moving mass.
- **Critical-HP vignette retuned** to a tight 46-74px deep crimson rim; the frame keeps its colour.
- **HP bars**: follow the body height, shrink to 0.62-1.15, and hide while the foe is tunnelling
  or dying (no more orphan sticks over empty sand).
- **THREAT METER**: the incoming chip now shows `threat N · CALM/RISING/HEAVY/BRUTAL/SUICIDE` plus
  a five-notch bar. Threat = sum(count x hp x waveMul x speed); the notch compares it with the
  real DPS of the towers you own, so it tells you whether to build or to bank.
- **Bloom**: `EffectComposer` + `RenderPass` + `UnrealBloomPass(.34,.60,1.35)` + `OutputPass`
  (tone mapping moved into the output pass, as the composer requires). Threshold is high so only
  genuinely hot pixels bloom, and it **switches itself off for the session if fps stays under 46**.
- **`DBG.place` validates the tower key now** and clears `selected` in a `finally`, so a wrong
  debug call can no longer leave a bogus key that throws in the render loop every frame.
- Verified end to end: menu -> board -> beach 1 build -> wave -> beach 17 wave 1 (36 foes) ->
  win card -> lose card, plus a fresh-save run with locked towers greyed out. Zero console
  errors on every run, 60 fps reported throughout.

### Still weak (honest list for round 26)
- **Tower silhouettes are still the weakest read on the board.** Bucket Cannon is a blue bucket on
  a beige cylinder, Sun Ray is a gold hoop on a stick, Crab Trap a red ball on a cone. They are
  small, pale and easy to lose against the sand. This is the single biggest remaining art job.
- **Draw calls are lower but still unbounded**: ~970 with 16 foes before bloom. Foe shadows,
  threat auras and bubbles are individual meshes with a fresh material per spawn; they want one
  InstancedMesh each. Burrows/pads are fixed, foes are not.
- **Late beaches ship 24-36 foes in one wave.** Readable now, but it is a lot of individual
  meshes and the screen does get busy; a wave-shape pass (fewer, tougher) may be better than
  instancing alone.
- **The end card still crops the island** to the right and the start screen crops it at the bottom;
  the end-card buttons are unstyled rectangles.
- **STORM SURGE is still a modifier, not a mode** — same wave tables as the normal run.
- **Endless HP still scales linearly** with no ceiling or shaping.
- **No music variation**; one ambient loop for all 21 beaches.
