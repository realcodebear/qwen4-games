# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **14 foe kinds**, **19 beaches** + an **Endless Tide**
bonus mode, 5 bonus goals per beach, 3-card tide gift draft, 2 tide powers, 6 towers,
and (R19) a **PEARLS meta shop** with 6 permanent upgrades.
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, draft, zoom, pearls, buy, ups, ...).

## Rounds before R18 (summary)
- **R00-R02** built: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop; camera rig,
  ghost footprint, art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome).
- **R03-R06** content + camera: shellback, sandworm, sun ray, crab trap, beaches 9-12, unlock curve,
  score/medals/GOLD, mission strip, ambience, real terrain, end screens, camera rewrite.
- **R07-R08** coast wobble, dunes, tide jelly, reef medic, beaches 13-15, ENDLESS TIDE, decor.
- **R09-R10** tide powers, 3-card gift draft (12 perks), wave escalation, camera refit, damage
  numbers, castle damage state; enemy models rebuilt into real crabs/worms/jellies.
- **R11-R12** shared geometry cache, combat feedback, lighting contrast, SVG draft icons; ART
  DIRECTION pass: ocean shader rewritten, surf ribbons on the real coastline, grading, HUD.
- **R13-R14** spitter goo / broodmother / sandhopper + AI; camera pitch, beaches 16/17, 5 bonus
  objectives with live HUD chips, king boss bar, streak as a shell multiplier.
- **R15-R16** full-run polish: coastline-fit camera, toast column, end-card side panel, no fake
  frame-one objective toasts, burrow TELEGRAPH before every wave, wider zoom, firmer separation.
- **R17-R18** sea shader retuned twice, torn surf edge, tower pennants, contact shadows, poster
  menu; then INKSQUID (jams a tower 5 s), LEECH (drinks shells), WARDEN (shield bubble),
  beaches 18/19, honest amber/green goal chips, restyled build pads.

## Round 19 (this round) — FUN + DEPTH: a meta layer, readable threats, readable sand
### The 10 worst things seen at the start of the round (screenshots: menu, board, build,
### combat, draft, win, lose, beaches 18/19)
1. **Build pads were invisible.** Pale amber at .2-.4 opacity on pale tan. You could not see
   where a tower would go, so placement was guesswork.
2. **Only 3 pads for a 25-unit beach**, and they vanished after the first tower — so half the
   run had no placement feedback at all.
3. **The wave chip said "Wave 1/3" on every beach** until the first wave fired. Beach 19
   announced itself as a 3-wave beach for 14 seconds.
4. **Nothing in the game spent your progress.** GOLD was a 0/1 badge, stars were a number.
   Clearing beach 4 for the third time had no reward at all — no unlock, no upgrade, no shop.
5. **The rule-breaking foes were unidentifiable blobs.** At fit distance an INKSQUID (which
   switches your guns OFF) and a red crab looked the same. The R18 models read as coloured
   lumps and had no ground marker.
6. **The tide gift draft blacked the island out** to near-black olive, so the reward moment
   looked like a failure screen.
7. **Large square grid artefacts in the water** at grazing angles (visible on the win screen
   and the end camera) — an old hash plus un-faded high-frequency noise.
8. **The beach board was a wall of 19 identical cream cards.** No star thresholds, no locked
   state that read, no sense of where the run was going. Back button fell off-screen at 720p.
9. **The lose card lied**: "reached wave 1 of 19 beaches" mixes waves with beaches.
10. **Beach select had no reason to revisit** an old beach; the only pull was a star.

### What changed
- **PEARLS + TIDE SHOP (new meta layer).** Every run pays pearls (`score/260 + stars`, min 1,
  win or lose) shown on the end card. A **TIDE SHOP** panel on the beach board sells six
  permanent upgrades in 1-3 ranks: DEEP PURSE (+12% start shells), REEF RAMPART (-8% castle
  damage), BARGAIN (-7% tower cost), TIDE SURGE (-14% power cooldown), SHELL DIVE (+20% kill
  shells), MOON TIDE (unlock Endless immediately). All of them are hooked into the real rules
  (`startLevel`, `damageCastle`, `costOf`, kill reward, `resetPowers`, `endlessUnlocked`) and
  persist in `sandcastle.save.v2` (padded, old saves keep their stars). Rank pips, MAXED and
  "can't afford" states, buy toast + sfx. `DBG.pearls(n) / DBG.buy(id) / DBG.ups()`.
- **Build pads rebuilt**: 8 pads on a full ring at r=7.9 instead of 3, dark-teal outline under
  a bright amber rim so they read on any sand value, and they now stay for the WHOLE run
  (bright while a card is picked, dimmer otherwise) with a taken pad hiding.
- **THREAT AURAS**: every foe that breaks a rule (spitter, brood, medic, squid, leech, warden,
  king) gets a pulsing coloured ground ring in its own colour, hidden while burrowed. Plus
  squid/warden scaled 1.14 -> 1.42 and leech -> 1.30 so their silhouettes read at d=30.
- **Sea shader fixed**: hash replaced with the well-tested fract/dot triplanar hash, and every
  high-frequency octave (`fine`, part of `rip`) fades out past d=20-86 so grazing angles no
  longer moire into square blocks.
- **Tide gift draft** backdrop is a thin warm scrim with a halo behind the cards instead of a
  black curtain — the beach you just held stays visible and lit.
- **Board reworked to fit 720p with the shop**: tighter beach cards, star thresholds moved into
  the header ("★★★ castle 92%+ · ★★ 60%+"), endless card and Back button on screen.
- Wave chip set correctly in `startLevel`; lose-card hook text says "fell on wave N of M".
- Verified headless: menu, board+shop, buys, beaches 1/5/19, pads, combat with all three R18
  foes + auras, draft, win card with pearls, lose card, pause — **zero console errors**, 58-60 fps.

### Still weak (honest list for round 20)
- **Draw calls 380-510, still nothing instanced** (open since R11). Beach 19 with a full pack
  measured 507. Foe/tower merge and instanced decor are both still undone.
- **The squid and leech models are still crude.** The aura ring tells you WHAT they do, but the
  bodies are still lumps: the squid needs a real mantle + tentacle trail, the leech a segment
  body and a wet trail decal on the sand.
- **The sand is still one flat tan value.** Large-scale colour breaks (shell hash, seaweed
  litter, damp patches) proposed in R17 have never been done.
- **Pearls are new and untested for balance** — 6 upgrades x 3 ranks at 18-110 pearls; nobody
  has played 20 runs, so the curve is guesswork. MOON TIDE at 70 may be too cheap/expensive.
- **No hover highlight on an existing tower, no keyboard placement**, and the ink jam still has
  no countdown ring on the tower itself (only drips).
- **Draft icons are still gradient circles with line glyphs**; the cards have no rarity and no
  "what this changes" line.
- **Difficulty is still hand-tuned per beach only.** Endless scales HP linearly; there is no
  adaptive or optional-hard mode, so a strong build faces no ceiling.
- **Hermit crabs and jellies are still pale-on-pale** against dry sand.
- The end card still pops in while the camera is sliding, and the ambience never changes with
  the fight.
