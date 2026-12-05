# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **17 foe kinds**, **21 beaches** + an **Endless Tide**
bonus mode + a **STORM SURGE** modifier, 5 bonus goals per beach, 3-card tide gift draft,
2 tide powers, **7 towers**, a **PEARLS meta shop** (6 permanent upgrades).
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, paths, draft, pick, zoom,
  pearls, buy, ups, surf, ...). Harness: `node shot.mjs games/sandcastle/index.html ... eval:...`.

## Rounds before R23 (summary)
- **R00-R06** built the whole skeleton: 6 towers, wall-blocking AI, predictive lobs, pooled
  particles/chunks/rings/floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake,
  hit-stop, camera rig, art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome),
  unlock curve, score/medals/GOLD, mission strip, ambience, end screens.
- **R07-R12** coast wobble, dunes, tide jelly, reef medic, beaches 9-15, ENDLESS TIDE, decor,
  tide powers, 3-card gift draft (12 perks), wave escalation, damage numbers, castle damage
  state; enemy models rebuilt; shared geometry cache; ART pass (ocean rewrite, surf ribbons).
- **R13-R18** spitter goo / broodmother / sandhopper, camera pitch, beaches 16-19, bonus
  objectives with live HUD chips, king boss bar, streak multiplier, toast column, end-card side
  panel, burrow TELEGRAPH, INKSQUID / LEECH / WARDEN, honest goal chips.
- **R19-R22** PEARLS + TIDE SHOP (6 upgrades), threat auras, sea rewrite as a tessellated ring
  disc with footprint AA, seamless `tileNoise`, sand large-scale breaks, WORN SAND CRAB LANES
  (instanced), pad snapping + keyboard placement, HUD stack, coastline-fit camera, warm/cool
  grade, per-instance decor colour, softer surf lace.

## Round 23 (summary)
Three new foe mechanics (SURF RIPPER + wet slick, CORAL NEST hatchling pump, GHOST CRAB
veil/solid), the 7th tower (URCHIN SNARE crowd control), beaches 20-21, seamless sand
(checkerboard gone), pads toned down, float stacking, build bar refit for 7 cards.

## Round 24 (this round) — FUN + DEPTH: a replay mode, a real curve, more board
### The 10 worst things I saw at the start of the round
1. **No reason to replay a cleared beach.** 23 rounds in and the only loop after a win was
   "get another star". No mode, no modifier, no score chase, no daily anything.
2. **The level board ran off the bottom of the screen.** 5-across x 5-deep cards + shop +
   endless card + Back button = the Back button and the mode description were below the fold
   at 1280x720, and the island was completely hidden behind the wall of cards.
3. **The in-beach difficulty curve was flat.** `waveHpMul = 1 + i*.075` meant a 6-wave beach
   was the same fight six times, and the jump between beaches was hand-tuned and spiky.
4. **Eight build pads on a 25 m beach.** Most of the island was empty sand, every layout was
   the same eight squares, and "wall the spawn" — the oldest idea in the genre — was
   impossible because no pad was within reach of a burrow.
5. **Burrows were still the loudest thing on the beach**: a flat unlit gradient quad pointing
   up = an ellipse of near-black with a hot rim, ten of them on the late beaches.
6. **Tower pedestals were brighter than the sand** (0xf2d79c vs a ~0xe8cf9a beach), so the eye
   caught eight pale coins instead of eight towers, and nothing was planted in the sand.
7. **Endless HP scaled linearly forever** with no shaping; nothing told the player how strong
   the wave about to land actually was.
8. **Draw calls unbounded** — 800-1100 in a heavy wave; every foe is mesh + shadow + aura +
   bubbles, and every shadow/aura allocates a fresh material per spawn.
9. **Surge/streak/score feedback was thin**: score was a single number on the end card, and a
   run that broke your best told you nothing while you were playing it.
10. **No post-processing at all** (fourth round in a row on this list).

### What changed
- **STORM SURGE (new mode / replay hook).** A toggle card next to Endless Tide on the beach
  board. Arm it and ANY beach becomes a scored run: castle damage **x2.1**, foes **+50% HP and
  +10% speed**, kills pay **+30% shells**, and **score x2**. It has its own per-beach best,
  shown as an orange `⚡ surge N` line on the level card and on the level-select surge card;
  the win panel gets a STORM SURGE medal, the level name chip turns orange-red, a gold toast
  and a screen shake announce the run, and `save.surge[]` is persisted with the old save
  (padded, so old saves still load).
- **Difficulty curve.** In-beach ramp is now `1 + i*.075 + i*i*.016` — waves 1-2 teach, wave 3
  kicks in, the last two are genuinely harder — and SURGE multiplies on top of it. Endless and
  the hand-tuned wave tables are untouched, so no old beach got harder or broke.
- **A SECOND, OUTER PAD RING.** Pads are now laid out from two rings (8 at r=7.9, 10 at r=11)
  with anything on a burrow, off the island, or inside a palm trunk skipped. The outer ring
  makes walling the burrow mouths a real tactic and finally uses the empty outer sand; the
  snap/hover/keyboard placement code picks the new pads up with no changes.
- **Board rebuilt as 7 x 3.** 21 beaches divide exactly into seven columns, so the whole
  board + tide shop + both mode cards + the description + Back now fit 720p with the island
  visible behind them.
- **Burrows rebuilt as shaded shafts.** The flat black quad is gone: the shaft is a lit tapering
  cone of sand wall with a small standard-material floor at the bottom, an overhanging shaded
  lip and a damp shade patch under the mound, so it reads as depth in the sand instead of a
  hole punched in the render.
- **Towers are planted.** Pedestal sand darkened to 0xc79c60 (darker than the beach), the dark
  base material to 0xa8834c, and every new tower drops a damp contact patch under itself.
- Debug: `DBG.pick(i)` (draft), `DBG.spots` layout is now data-driven.

### Still weak (honest list for round 25)
- **STORM SURGE is a modifier, not a mode.** It reuses the beach tables, so the *shape* of a
  surge run is identical to the normal one. It wants its own wave table (or a mutator pool:
  "double burrows", "no mortars", "foes regen"), and there is no surge leaderboard beyond the
  per-beach number.
- **The outer pad ring made the beach busier, not necessarily better.** With 10-11 burrows on
  the late beaches the ring is mostly filtered out, and on mid beaches the pads + burrow rims
  now compete for attention. It needs a second look at contrast, and the pads still do not
  look raked.
- **Burrows are better but still read as doughnuts**: a bright sand rim around a dark centre.
  They should be mounds with a slit, lit from one side only.
- **Draw calls are still unbounded** (771 on Nest Cove wave 1). Foe shadows and threat auras are
  individual meshes with a fresh material each spawn; they want one InstancedMesh each.
- **No post-processing.** Fourth round on the list: no bloom on the sun beam, sea glitter or
  the urchin glow.
- **The Sun Ray is still a gold hoop on a stick** and the Crab Trap a red ball on a cone; those
  two silhouettes are the weakest reads on the board.
- **Endless HP still scales linearly** (`1 + i*.17`) with no ceiling or shaping.
- **The wave threat is only shown as a list of foe icons.** A number ("threat 340") or a
  pressure meter would let the player plan around the next wave instead of guessing.
