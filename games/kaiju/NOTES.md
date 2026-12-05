# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 16 levels, 3 skies,
a panicking civilian crowd, war blimps, off-map barrage zones, 4 skins, 3 difficulty settings,
stars + best scores in localStorage, `#all` unlocks everything,
`#lv7` boots straight into level 7.

## Rounds 1-9 (kept, summarised)
- **R1** camera solver, camera-relative WASD, variable jump, slam, monster rig, trample + topple + rubble,
  leading enemy shots, HUD chips + minimap + threat arrows, pause.
- **R2** art direction: per-instance facade UV patch, podiums, roof caps, AC units, contact shadows,
  sky shader, asphalt + crosswalks, procedural hide, desaturated debris.
- **R3** ATOMIC BREATH, ROAR, artillery silos with ballistic shells, MECHA-GORILLA boss, night sky,
  camera-in-wall fix, persistent rubble, level select.
- **R4** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows, killable gunships,
  adaptive score + ambience + heartbeat, slow-mo, grid level select.
- **R5** camera rewritten as a line-of-sight solver, HUD consolidated, local tactical minimap, stars +
  end panels rebuilt, SOUND/BLOOM/SHAKE settings.
- **R6** camera re-graded (weighted sight lines), beam cam broadside, dust rebuilt, destruction slabs,
  objective arrows for MECH/SILO.
- **R7** film grade pass (split tone, vignette, grain, per-sky), city BOWL, menu diorama, sphere-swept
  tail, coloured minimap, `#endCard` result card, paved spawn plaza.
- **R8** HUNTER DRONES, levels 12-13, mech phase-2 OVERDRIVE, per-building facade variation + shopfronts,
  popup system rebuilt, score rebalance, compact level-select typescale.
- **R9** RAMPAGE meter + KAIJU FURY, three-wave army rollout, difficulty setting, camera re-grade,
  canyon escape tiers, audio motifs, drone minimap blips, popup clipping fixed.
- **R10/R11** bug + game-feel round: camera re-framed to lead the run, `lensPart` (towers between lens and
  monster sink out of the way, in play as well as on menus), neck + tapered tail, ATOMIC BREATH rebuilt
  (fat beam, impact flare, embers, scorch, rumble), FURY given an identity (molten body, aura, scorch
  rings, slow-mo), RUSH wake, SLAM crater + slabs, RAMPAGE BEACON + arrow, arrow keep-out zones.

## Round 12 (this round) — ART DIRECTION PASS
Reviewed with 11 shot.mjs passes: start screen, level select, L1 walk (3 angles), L7 Neon Night (2 runs),
plus menu diorama. Focus was purely visual: lighting, materials, colour, composition, effects, HUD.
- **R12** ART DIRECTION PASS: camera re-graded to a street-level chase (CAMH 15.5 / CAMD 46, FOV 60, lift
  scored down), `lensPart` corridor widened so the city parts instead of the camera climbing, feet weight
  0.85 in the LOS score, aerial-perspective fog inside the city, facade tile rebuilt with piers/slab bands/
  recessed glass, ground darkened so buildings sit on top of the frame, kaiju skull + jaw + brow rebuilt,
  dorsal ridge turned into standing fins, tail thinned, night windows given an emissive inset.

## Round 13 (this round) — NEW CONTENT: a living city
Focus was real content, not polish: new population, new enemy, new mechanic, three new cities.
Reviewed with shot.mjs: start, level select (16 cities), L1 walk, L14 Panic Boulevard (autopilot),
L15 Blimp Hunt (barrage + blimp), L16 Blackout Finale (run to the result card).

### The 10 worst things I saw (before the fixes)
1. **The streets were completely dead.** Four rounds of notes asked for civilians and there were none:
   the only living things were 44 cars that respawned instantly. The city was a set, not a place.
2. **Nothing in the sky was worth hunting.** Heli/drone/jet are 2-4 m specks; there was no big target
   you could see from across the map and go after, so the air felt like nuisance noise.
3. **Camping was a valid strategy.** Nothing forced the monster to move: you could stand in one corner,
   let the army come to you and farm the same three blocks for the whole 90 s.
4. **The level list plateaued after 12.** Levels 9-13 were permutations of the same six unit types; no
   level introduced an idea that the previous ones did not have.
5. **Every bonus goal was a kill count or a flatten count.** No goal was about the *city as a society*,
   so the toy-metropolis fantasy never paid out.
6. **Money and RAMPAGE only came from buildings and kills.** No crowd economy, no reward for playing
   with the things you are supposed to be protecting/terrifying.
7. **The only fail pressure was HP and the clock.** Mid-level there were no tension spikes at all.
8. **New content had no read anywhere.** Anything added needs a level-select line, a goal label, a
   popup and a test hook, otherwise the player (and I) cannot see it exist.
9. **The blimp first draft was invisible** — pale grey envelope against a dusk sky, a 26 m fog-wedge
   searchlight and four big fins; it read as a smudge, not an enemy.
10. **No way to test any of it.** DBG had no probes for crowd/blimp/barrage and no autopilot, so every
   check had to be driven by hand with key holds.

### What changed
- **CIVILIANS (new system).** 110 citizens (170 on crowd levels) as two InstancedMeshes (body capsule +
  head sphere, per-instance shirt/skin colour) walking the sidewalks of every level, including all 13
  old cities. They panic within 36 m of the kaiju (scream sfx, sprint down the avenue at 9.5 m/s, arms-up
  lean, hop cycle), de-panic and calm down when you move 95 m away, and get **bowled over** by a fast
  trample: tumble, dust, +$45 SCATTERED, +RAMPAGE, +chain. They also keep moving on the menu diorama.
- **NEW BONUS GOAL `panic`** — SCATTER THE CIVILIANS INTO PANIC (n citizens), wired into the objective
  list, level-select goals and result card; "THE CITY IS IN A PANIC!" milestone messages at 12/30/60.
- **WAR BLIMP (new enemy).** 30 m zeppelin (dark gunmetal envelope, red bands, nose cone, four fins,
  gondola with lit windows, two spinning props, bomb-bay glow, blinking beacon, street searchlight pool).
  It crawls a slow circuit 30-50 m out at 24 m altitude and drops **CLUSTER BOMBS** that split into three
  bomblets at 19 m. 430×hpMul HP; killed by ATOMIC BREATH (fat 13 m hit band) or ROAR, and it can be
  **SKY SLAMMED** by leaping into the envelope (150 dmg, knock-back, popup, 5 self-damage). Death is a
  spinning, smoking wreck that crashes into the city for a 26 m blast that topples buildings.
- **OFF-MAP BARRAGE (new mechanic).** Levels with `barrage:N` paint a pulsing red zone on the street
  every N seconds, sound a klaxon and a MOVE! banner for 3.4 s, then drop five arcing shells into it.
  Pooled zone rings, pooled tracer shells with trails, scorch + craters on impact.
- **THREE NEW CITIES (13 → 16):** 14 **Panic Boulevard** (crowd 1.6, panic + traffic goals),
  15 **Blimp Hunt** (2 blimps, 2 drones, barrage 22 s, dusk), 16 **Blackout Finale** (mech + blimp +
  3 drones + 2 silos + barrage 17 s + crowd, night, three goals). Waves, level select meta
  (`×blimp`, `CROWD`, `BARRAGE`), NL, unlock chain and `#all` all extended; old levels untouched.
- **Test hooks:** `DBG.auto(on)` autopilot (picks the nearest silo/blimp/tank/heli/mech/building,
  dashes, breathes, leaps), `DBG.civ()`, `DBG.blimp()`, `DBG.blimpWarp()`, `DBG.barrageNow()`,
  `DBG.heli2()`, `DBG.fps()`. Start screen copy rewritten to teach the crowd, blimp and barrage.

Verified: start → select (16 cities) → L1 → L14 (autopilot, 20/45 civilians panicked, breath, $3k) →
L15 (barrage zone + blimp visible, no errors) → L16 (full run to the result card, all 3 goals listed).
**Zero console errors** in every pass.

## Still weak (round 14 starts here)
- **The crowd is visually dumb**: a capsule and a ball. No arms, no legs, no shadows variety, and they
  run in a single file down the avenue. A 2-segment rig (torso + swinging legs) with 3-4 body types
  would sell it, plus a "cower in a plaza" behaviour instead of only running.
- **The blimp has one answer**: breath or a leap. There is no ground-based way to hurt it, so on a level
  with no charge it is a stopwatch. Give it a weak point (engine pod) or let tank shells reach it.
- **Barrage zones are a plain ring** — no hatched fill, no countdown number, no shadow of incoming
  shells, and they can spawn under the camera where you cannot see them.
- **No new MODE yet.** An ENDLESS RAMPAGE (escalating waves, score attack, best score in localStorage,
  unlocked by stars) is still the biggest missing piece of content.
- **Rooftops are still bare** and shopfronts are still flat boxes (R12 carry-over).
- **Camera still climbs** on the densest levels; the discrete 12-angle search needs hysteresis.
- **Palette is still candy-chaos** and the **minimap is still confetti** (R12 carry-over).
- **No touch or gamepad support**; no combo that links goals together.
