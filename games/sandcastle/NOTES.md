# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls, armoured **shellbacks**,
tunnelling **sandworms**, floating **tide jellies** and healing **reef medics** attack your sandcastle;
you place sand walls, bucket cannons, beachball mortars, shade parasols, sun ray lenses and crab traps.
Fixed self-framing orbit camera over a fully 3D island. 15 beaches + an **Endless Tide** bonus mode.

- Core loop: 15 beaches (3-6 waves), shell economy, 3 tower upgrades, 1-3 stars by castle HP,
  gold badge at 100%, Endless mode with a saved best tide + score.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start(i,isEndless), give, place, spawn, skip, win, lose, state, towers, foes, beam, sx, setel).

## Rounds before marathon-sandcastle-R08 (summary)
- **R00-R02** built the game: 6 tower types, wall-blocking AI, predictive lobs, pooled particles /
  chunks / rings / floats / HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop;
  then camera rig, ghost footprint + keep-out, art direction (shader ocean, sand + bump map, PMREM
  env, ACES, sky dome, signboard HUD).
- **R03-R04** content: shellback + sandworm, sun ray beam + crab trap, beaches 9-12, tower unlock
  curve, score + medals + GOLD badge, mission strip, ambience bed.
- **R05-R06** real terrain mesh, sea depth ramp, end screens, beach 1 retune, camera rewrite
  (ellipse fit + `setLift` view offset), HUD declutter, title screen rebuilt.
- **R07** island stopped being a flat coin: `coastR()` sine-wobble coastline shared with the sea
  shader through a `uCoast` DataTexture, dune blobs, islets moved into the visible band, fog made
  islet-only (15..58 fogged the whole beach — one whole iteration lost to that), palms placed from
  the coastline, terrain vertex colours follow the coast, menu backdrop-blur removed.

## Round 8 (this round) — NEW CONTENT
### The 10 problems I saw in the screenshots at the start of the round
1. **No new content since R03** — the same 5 foes and 12 beaches for five rounds.
2. **The beach is barren**: no rocks, no grass, no driftwood, only 7 starfish and 12 shells.
3. **Crab Trap looks exactly like a burrow** (dark hole in a sand ring) — carried over since R07.
4. **Level select broke at 12+ levels**: with 15 beaches the "CHOOSE A BEACH" title was pushed off
   the top of the screen and the grid needed 4 rows.
5. **No mode with replay value** — every beach ends after 3-6 waves; nothing to chase afterwards.
6. **Nothing threatens the shoreline**: every foe walks out of a burrow at r=11.7, so the outer
   half of the island is dead space and outer-ring towers are wasted.
7. **Nothing protects the enemies** — no healer, no reason to prioritise targets.
8. The build hint "Click the sand…" stayed on screen for the whole wave, nagging during combat.
9. Flying-only special cases (`e.def.fly`) meant any new airborne foe would get ground HP-bar,
   marker and projectile heights.
10. Menu copy still advertised "12 beaches" and four enemy types.

### What changed
- **New foe: TIDE JELLY** (`jelly`). Spawns from the **waterline** (`coastR(a)-.5`) instead of a
  burrow, hovers at y≈1.2 and is `float:true` so it drifts over walls, is ignored by crab traps and
  separates from ground foes. Announced by rolling foam + a water ring, not a rumbling hole.
  Model: translucent pulsing bell + glowing core + 4 oral arms + 8 swaying tentacles + a wet glow
  decal on the sand. armour .3 so water drops glance off it.
- **New foe: REEF MEDIC** (`medic`). Pale shrimp with a glowing lantern bulb; every 1.7 s it heals
  everything within 5.6 units for 7.5% max HP — green sparkle burst on each patient, a ground ring,
  a "HEAL" float and a two-note chime. Spot the bulb and snipe it first.
- **3 new beaches**: 13 *Jelly Shore* (FLOATERS), 14 *Reef Medic* (HEALERS), 15 *The Long Night*
  (FINALE: jellies + medics + 4 kings, 6 waves). All old beaches untouched.
- **ENDLESS TIDE mode** — a card under the beach grid (unlocked by winning any beach). `genWave(i)`
  builds every wave from a growing enemy pool (shell@3, medic@4, worm@6, jelly@7, a king every 5th
  tide), the count grows as `8+3*1.19^i`, HP as `1+.17*i`. No win condition; the end card reports
  the tide reached and saves `sandcastle.endless.v1` (best tide + score). HUD swaps to "Tide n",
  hides the wave dots and shows ENDLESS / BEST RUN chips.
- **Beach decor**: 30 instanced boulders, 72 instanced sea-grass tufts and 6 driftwood logs, all
  deterministic (seeded RNG) and placed from `coastR` / `terrainY` — three draw calls, the island
  finally has texture outside the build ring.
- **Crab Trap no longer reads as a burrow**: three red/white warning stakes with orange pennants
  around the rim, and the steel pincers stay visible (raised when armed, folded flat when spent).
- **Level select rebuilt for 15 beaches**: 5×3 grid at 146 px, smaller cards, smaller title, so the
  header, the whole board and the Endless card fit on one screen.
- **`airOf(e)` helper** replaces every `e.def.fly` special case (HP bar, occlusion marker, marker
  height, projectile aim point, death burst/float heights) so floaters behave like fliers.
- Build hint now only shows during the build phase; menu copy updated.

### Still weak (honest list for round 9)
- **Enemy models are still the cheapest thing in the game** — the crab is a plush blob with googly
  eyes, the shellback a steel dome, the worm a brown caterpillar. Merging each into one baked mesh
  would also kill most of the 400-800 draw calls. Biggest remaining art win.
- **Endless has no escalation beat**: no boss sting, no music/wave intensity change, no milestone
  popup every 5 tides, and the "BEST RUN" chip reads 0 until you die (it should track the live run).
- **Jellies are under-telegraphed in play**: the foam ripple appears at a random coast angle, not
  at the angle the jelly will actually use, so it looks unrelated. Spawn the warning at the real
  angle (store it on the queue entry).
- **Medic/jelly colour clash** — both are pink; the medic needs a stronger silhouette or colour.
- Balance of beaches 13-15 is **completely untested at real time** (I only ran them with DBG
  spawns and forced wins). Endless ramp numbers are guesses: `1.19^i` count and `+.17` HP may be
  far too soft by tide 15 or impossible by tide 8.
- Lighting is still one soft value range (sun 2.15 + hemi .80 + four fills); no wave-intensity FX.
- Dunes are smooth gaussian blobs and still read as dough; the camera fit still uses hardcoded
  15.3/13.2/9.6 instead of deriving from `coastR`.
