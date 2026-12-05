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

## Rounds before marathon-sandcastle-R09 (summary)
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

## Round 8 (summary) — new content
TIDE JELLY (spawns from the waterline, `float:true`, drifts over walls, foam telegraph), REEF MEDIC
(heals everything within 5.6 for 7.5% max HP every 1.7 s), beaches 13-15, **ENDLESS TIDE** mode with
`genWave(i)` + saved best tide/score, instanced boulders / sea grass / driftwood, Crab Trap warning
stakes, 5x3 level grid, `airOf(e)` replacing every `e.def.fly` special case.

## Round 9 (this round) — FUN AND DEPTH: powers, perks, escalation
### The 10 worst problems I saw (screenshots + code) at the start of the round
1. **Zero player agency during a wave.** Once you pressed "call wave" you watched towers shoot.
   Nothing to click, no skill, no decision under pressure — the single biggest fun gap.
2. **No build variety / no rewards between waves.** Shells just arrived; the only choice was which
   tower to buy. Two runs of the same beach were identical. Nothing to chase, nothing to iterate.
3. **Waves were flat**: `waveHpMul` was 1 for every wave of every beach, every wave looked the same,
   no final-wave tension, no boss moment, no endless milestone.
4. **The camera sat too far out** (fit ellipse 15.3 x 13.2/9.6): the island floated in a sea of
   nothing, ~120 px of empty ocean at the top, and crabs were 8 px blobs.
5. **No hit feedback** — no damage numbers, no crit, nothing that tells you a shot connected until
   an enemy dies or an HP bar appears.
6. **A king crab just walked in** with no sting, no flash, no sound.
7. **The castle never reacted to damage** — 100% or 1% looked identical apart from the bar.
8. **Endless "BEST RUN" read 0 until you died** and there was no milestone beat at all.
9. **Level select looked dead**: locked stars were `#cfdde3` on cream (invisible), so 9 of 15 cards
   showed a blank row and no progress.
10. The title screen never mentioned that the game has any depth beyond "place towers".

### What changed
- **TIDE POWERS — two active abilities, the agency that was missing** (`Q` / `E`, or the two buttons
  bottom-left with a cooldown wipe + countdown number).
  * **TIDAL WAVE** (`tidalWave()`): foam rings roll out of the castle, everything alive is shoved
    outward (clamped to `BUILD_MAX+.6` so it never vanishes behind the build bar), stunned 1.25 s
    (`e.stun`, handled in `updateEnemies` — dazed foes do not walk or bite), and take wave-scaled
    damage. Shake .55, hit-stop .07, flash, `WASHED BACK` float, sub-bass sweep + noise.
  * **SAND MEND**: +28% castle HP, heals every damaged tower 55%, gold ring, rising sparkles, good
    vignette. Both start **ready** at level start so the first wave teaches them; cooldown 42 s / 52 s.
- **TIDE GIFTS — a 3-card draft after every wave** (openDraft/pickDraft, keys 1-3 or click, or
  "take 60 shells instead"). 12 perks in `PERKS`, all of which really change the numbers:
  `P.dmg/P.rate/P.range` feed `tStats`, `P.income` feeds the kill reward, `P.crit` rolls a 2.2x crit
  with its own float + spark, `P.tough` reduces castle damage, `P.cheap` feeds `costOf`/`upCost`
  (card prices update live), `P.regen` trickles the castle back up in the loop, `castle` raises
  `castleMax` and refills, `armour` raises tower max HP now and for future builds, `tidal`/`mend`
  cut the power cooldowns. Caps stop crit/toughness/power-spam running away. Taken gifts show as
  chips in the HUD ("GIFTS") and on the end card.
- **Escalation**: every wave of a beach is now `1+waveIdx*.075` HP; **FINAL WAVE** banner + red ring
  + double horn + a pulsing wave chip; **KING CRAB** boss sting (flash, shake, hit-stop, two rings,
  boom + 70 Hz sweep); endless **milestone every 5th tide** with a bonus-shell payout; endless
  mission chip now shows the LIVE tide and a green `RECORD!` tag.
- **Camera refit**: fit ellipse 14.0 x 12.4/8.8 with vertical bounds .54/-.88 — the island now fills
  the frame, the beach reads at a glance and crabs are legible.
- **Hit feedback**: floating damage numbers on hits, big gold `N!` floats and sparks on crits.
- **Castle damage state**: below 80% HP it sheds dust, below 35% smoke and embers curl off the
  ramparts every frame (pooled `burst`, no allocation).
- Level select: locked stars are visible now; menu copy explains gifts + powers.

### Still weak (honest list for round 10)
- **Enemy models are still the cheapest thing in the game** and now the *most* obvious problem: at
  gameplay zoom every crab/hermit/king is a red plush blob, and a crowd hides the castle completely.
  Bake each foe into one merged mesh (also kills the 400-800 draw calls) and give the types distinct
  silhouettes/colours. This is the biggest remaining win, art and perf.
- **The draft is not tuned**: I never played a full 15-beach run with it, so the power curve of the
  perks (esp. `castle` +30% and `armour` stacking) is a guess. Beaches 1-4 may now be too easy and
  13-15 still untested at real time.
- **Powers are shallow**: no upgrade path, no third power (e.g. a build-time "SUN FLARE" nuke or a
  decoy shell pile), and the buttons give no hint of what they do until you press them — no tooltip.
- **Jelly telegraph is still at a random coast angle**, not the angle the jelly will use.
- Medic and jelly are both pink-ish; the medic needs a stronger silhouette.
- Endless ramp numbers (`1.19^i` count, `+.17` HP) are still guesses, and now gifts make late tides
  easier than they should be — it needs a re-tune pass, not new features.
- Lighting is still one soft value range; nothing in the scene reacts to the wave intensity.
- Dunes are still smooth gaussian blobs and read as dough.
