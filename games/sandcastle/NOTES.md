# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **17 foe kinds**, **21 beaches** + an **Endless Tide**
bonus mode, 5 bonus goals per beach, 3-card tide gift draft, 2 tide powers, **7 towers**,
a **PEARLS meta shop** (6 permanent upgrades).
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, paths, draft, zoom,
  pearls, buy, ups, surf, ...).

## Rounds before R22 (summary)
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
- **R19** PEARLS + TIDE SHOP (6 permanent upgrades), 8 build pads on a full ring, THREAT AURAS,
  sea hash fix, draft scrim, board refit to 720p.
- **R20** SEA rewritten as a real tessellated ring disc with `fwidth` footprint AA; SAND got
  large-scale colour breaks; end camera + win eruption rebuilt.
- **R21** RESPONSIVENESS: worn-sand crab lanes (instanced), pads rebuilt as sand not bullseyes,
  pad snapping + hover rings, keyboard placement (arrows + Enter), HUD stack de-overlapped,
  bigger damage numbers, camera "glance" at the burrows a wave is leaving from, money-denial
  shake on the shell counter, menu poster no longer touching the island.
- **R22** ART DIRECTION: aerial-perspective sea haze, sand texture repeat 52 -> 13 with stronger
  low-frequency layers, warm/cool light grade, castle re-sanded, burrows de-donuted, dune belt
  made to wander, one cream HUD palette (chips + shop + locked cards), per-instance decor colour,
  softer surf lace and vignette.

## Round 23 (this round) — NEW CONTENT: three new foe mechanics, a 7th tower, two beaches
### The 10 worst things I saw at the start of the round
1. **No new content since R18.** 19 beaches, 14 foes, 6 towers, and every mechanic (jam, acid,
   heal, shield, steal, tunnel, fly, float, hatch) had already been shipped — the last three
   rounds were paint on a board that had stopped growing.
2. **Seven-card build bar does not fit.** Adding the 7th tower overflowed into the "Call now"
   pill at 1280px (had to be fixed mid-round).
3. **The sand had a visible CHECKERBOARD.** `tileNoise()` stamped each blob once, so every blob
   crossing a texture edge was cut; tiled 13x that printed a grid of square patches over the
   whole island. The single loudest "this is a texture" artefact in the frame.
4. **Build pads were eight bright cream coins** — brighter than the sand, louder than the castle,
   and they pulled the eye off the thing you are defending.
5. **Damage numbers still collide** (two guns on one foe print on the same pixel = one smear).
6. **Towers are still small props on pale discs** and the Sun Ray reads as a gold hoop on a stick.
7. **The burrows still read as black craters** with a bright rim — highest contrast on the beach.
8. **Draw calls are unbounded** (755 in a busy wave; every foe is mesh+shadow+aura+bub).
9. **No post-processing**: no bloom on sun glitter, beams or the new urchin glow.
10. **Endless HP still scales linearly forever** and difficulty is hand-tuned per beach.

### What changed (content first)
- **SURF RIPPER** (foe, beach 20). Fast teal rider with a foil fin. Drops a **WET SLICK** pool
  every 1.1s where it walks (pooled, seamless radial texture). Any tower standing in a slick
  reloads **45% slower** (beam guns -45% dps). The first foe that degrades your guns by *where*
  it walks, so a layout gets chewed up as the pack crosses it.
- **CORAL NEST** (foe, beach 21). New model: a rock wrapped in tube coral with a wet pink throat
  that dilates before it spits. It barely walks and **keeps pumping out hatchlings every 3.6s**
  (capped at 8) until killed — pressure that grows while you fight everything else.
- **GHOST CRAB** (foe, beach 21). Cycles **VEILED / SOLID**: veiled it eats **85%** of all damage
  (beam ignores it) and runs 40% faster; the surfacing beat is your window. Hits print "glance",
  the state change prints VEILED / SOLID with its own ring and sound.
- **URCHIN SNARE** (7th tower, 75 shells). A spiked urchin in a driftwood cradle that lobs a net:
  **roots everything in a 2.7m burst for 2s** for chip damage. First tower whose whole job is
  crowd control; cluster-targeting AI like the mortar. Card, ghost, hotkey 7, tower panel text
  and CSS icon all added; `ORDER` drives cards/ghost/hotkey so the bar stays in sync.
- **Two new beaches**: **20 Ripper Run** (6 waves) and **21 Nest Cove** (7 waves), each introducing
  one mechanic and combining it with the old ones; both feed Endless (`genWave` pools ripper/veil/
  nest at tide 14/15/17) and the menu counters now read 21 beaches / 17 foes / 7 towers.
### What changed (the other nine)
- **Build bar refit**: cards 106 -> 94px, gap 10 -> 7, smaller type — 7 cards now clear the
  wave pill and the tower panel at 1280x720.
- **`tileNoise()` now stamps every blob nine times (wrapped)**: the sand, lagoon and decor maps
  are genuinely seamless and the checkerboard is gone.
- **Pads are damp imprints, not coins**: darker centre, ring opacity .62 -> .16 idle and only
  flaring amber when a card is in hand or the pad is hovered.
- **`floatText` stacks**: a new float is pushed up to 3 steps past the ones already alive near
  the same spot, so a burst reads as a burst instead of a smear.
- Menu/shop strings, level-select tags (SLICK / NEST) and the INCOMING chip list all updated for
  the new kinds and tower count.

### Still weak (honest list for round 24)
- **The new foes are mechanically real but visually thin.** The ripper is a recoloured crab with a
  fin, the ghost crab is a pale crab, and the nest's throat pulse is easy to miss at fit zoom.
  They need silhouette work, not more code.
- **Towers are still small props.** At the fit distance the sun ray is a gold hoop and the urchin
  is a purple ball; pedestals are still paler than the sand. Every tower needs a taller, more
  readable read (and the pads under them deserve a raked-sand look).
- **Burrows are still black craters** with a hot rim; the brightest thing on the beach after the
  foam. They should be shaded mounds with a slit.
- **Draw calls unbounded** (750+ in a heavy wave): foe bodies, shadows, auras and bubbles are all
  individual meshes. Shadows and auras could be one InstancedMesh each.
- **No post-processing at all** — no bloom on the sun beam, sea glitter or urchin glow.
- **Damage numbers still spam** the screen during a mortar + beam + snare combo; stacking helps
  but the count needs a cap per foe.
- **Difficulty is still hand-tuned**; Nest Cove wave 1 dropped a bare 5-tower board to 62% fast.
  Endless HP still scales linearly with no ceiling.
- **No new mode this round.** A "STORM SURGE" variant (double burrows, faster tide, one life) or
  a nightly mutation would be the obvious next content beat now that the foe pool is deep.
