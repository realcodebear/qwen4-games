# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **14 foe kinds**, **19 beaches** + an **Endless Tide**
bonus mode, 5 bonus goals per beach, 3-card tide gift draft, 2 tide powers, 6 towers,
a **PEARLS meta shop** (6 permanent upgrades).
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, draft, zoom, pearls, buy, ups, surf, ...).

## Rounds before R19 (summary)
- **R00-R06** built: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop, camera rig,
  art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome); content, unlock curve,
  score/medals/GOLD, mission strip, ambience, real terrain, end screens.
- **R07-R12** coast wobble, dunes, tide jelly, reef medic, beaches 9-15, ENDLESS TIDE, decor,
  tide powers, 3-card gift draft (12 perks), wave escalation, damage numbers, castle damage state;
  enemy models rebuilt; shared geometry cache; ART pass (ocean rewrite, surf ribbons, grading).
- **R13-R18** spitter goo / broodmother / sandhopper, camera pitch, beaches 16-19, bonus objectives
  with live HUD chips, king boss bar, streak multiplier, coastline-fit camera, toast column,
  end-card side panel, burrow TELEGRAPH, INKSQUID / LEECH / WARDEN, honest goal chips.

## Round 19 — FUN + DEPTH: pearls meta layer, readable threats, readable sand
- PEARLS + TIDE SHOP (6 permanent upgrades, 1-3 ranks, `sandcastle.save.v2`), 8 build pads on a
  full ring that stay all run, THREAT AURAS on every rule-breaking foe, sea hash fix,
  draft scrim instead of a black curtain, board refit to 720p, lose-card wording.

## Round 20 (this round) — full-run polish: the sea artifact, flat sand, dead end screens
### The 10 worst things seen at the start of the round
1. **Big soft SQUARE patches on the open water.** The single ugliest thing in the game; it sat on
   the menu poster and every win/lose card. Blamed (and "fixed") as a shader-hash bug in R18 and
   R19 — it was never the hash.
2. **The sea mesh was a CircleGeometry fan**: 110 triangles all sharing the island centre, so far
   water pixels lived inside 200-unit triangles.
3. **Every high-frequency water term was faded by a guessed world distance**, not by the real pixel
   footprint, so grazing angles still under-sampled the chop into blocky moire.
4. **The sand was one flat tan value** (open since R17): no shell hash, no damp patches, no litter —
   the beach read as a paper cut-out under nice lighting.
5. **Burrow telegraph rings froze lit on the win/lose card**, pulsing orange over the end screen —
   it looked like the beach was still being attacked after the run ended.
6. **The end camera framed a postage-stamp island** in the corner with a wall of empty ocean under
   it (which is also exactly where the sea artifact showed).
7. **The win celebration was invisible**: a few 8-chunk puffs 10 units up read as four specks in
   the top corner of the frame.
8. **Build pads still read as faint pencil ellipses** on tan sand (R19's dark outline sat at the
   same radius as the amber rim, so it added contrast on two hairlines only).
9. **The draft could say "WAVE 0 CLEARED"** and its title had leftover float text bleeding through.
10. **Nothing in the loop was verified end to end**: nobody had played menu -> build -> 3 waves ->
    draft -> win -> Next/Retry in one sitting this round.

### What changed
- **SEA: real tessellation + footprint AA.** The fan was replaced by a proper ring disc
  (132 x 60, power-spaced so the surf stays dense). The shader now measures the pixel footprint
  with `fwidth(vXZ)` and derives `detFine` / `detMid`, which fade the chop, whitecaps, glitter,
  sparkles, caustics and foam lace by ACTUAL pixel size instead of a hard-coded distance. The
  blocky lattice is gone from the play view and the end view.
- **SAND: large-scale colour breaks.** Three deterministic low-frequency terms now move the value
  around the island: broad warm/cool blotches, a pale crushed-shell hash on the dry side, damp
  hollows and a seaweed-litter band under the dune line. The beach finally has value structure.
- **End screen fixed**: burrow glows are zeroed in `showEnd`, and the end camera moved from
  d=43/el .46/lift -18 to d=35/el .40/lift -6 — the held beach fills the right half instead of
  floating in ocean.
- **Win celebration rebuilt**: a 2.6 s eruption around the castle — 14 staggered volleys of
  chunks + a big particle burst + a sand kick + shockwave rings every third volley, with a flash,
  shake and zoom punch on entry.
- **Build pads**: wide dark halo under a brighter amber rim, idle opacity floor raised .60 -> .82.
  They now read on any sand value without a card selected.
- Verified headless with real input: menu -> beach board -> beach 1 build (mouse clicks place on
  pads) -> 3 waves at 2x with damage numbers -> gift draft -> **BEACH HELD, 3 stars, GOLD, +15
  pearls** -> Retry restarts a clean run; plus the lose card, beach 19 with all seven rule-breaking
  foes, and the pause/HUD states. **Zero console errors, 60 fps, 205-390 draw calls.**

### Still weak (honest list for round 21)
- **The sea still shows pale streaks** in the near-mid water at grazing angles. Much weaker than
  before but not clean; the two crossing sine crest trains (`pow(s1,18)`) are the last suspect and
  they are NOT yet footprint-faded.
- **The win confetti still reads small** at the end camera: the bursts are centred on the castle
  but the chunks are 0.24-unit boxes seen from 35 units. Needs bigger sprites or a screen-space
  confetti layer, not more 3D chunks.
- **Nothing is instanced** (open since R11): 205-390 draw calls. Decor (grass, rocks, shells,
  starfish) and the foe/tower bodies are all individual meshes.
- **The squid and leech are still lumps.** Auras tell you what they do; the bodies do not look
  like a mantle+tentacles or a segmented leech, and there is no wet trail decal.
- **No tower hover highlight, no keyboard placement, and the ink jam still has no countdown ring
  on the tower itself** (only drips).
- **Draft cards have no rarity and no stack count**; picking the same perk twice gives no hint.
- **Pearl economy is still untested** (nobody has run 20 clears); MOON TIDE at 70 is a guess.
- **Difficulty is hand-tuned per beach only**; Endless scales HP linearly, so a strong build faces
  no ceiling and there is no optional-hard mode.
- The locked beach cards still put the lock glyph on its own cramped line, and the ambience never
  changes with the fight.
