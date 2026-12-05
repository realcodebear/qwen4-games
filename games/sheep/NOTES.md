# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save. Neutral
  tone mapping, collie rebuild, ground rewrites, warm wool palette, real night,
  camera pull-back, rbox on every animal, five tree species, HUD panels.
- **R8 - R10**: the **bull** (rear tell -> charge, bark to swerve), **golden
  fleece** pickups, the **gale** (wind, rain, lightning), levels 11-13. Juice:
  shake + hit-stop on penning, bulls pick a victim, danger rings, last-15 s
  tension audio. Sward grass, pen-floor decals, contact blobs, countable stars.
- **R11 - R12**: ground detail moved into the FRAGMENT SHADER, chase camera
  raised with a `camClear()` boom walk, warm reticle + chevron, prize-ewe
  rosette. Art direction: the dog rebuilt for the back view, trees pushed to a
  13 m band, two new species, time-of-day-aware grass lift, HUD recoloured to
  warm timber glass.
- **R13 - new content**: the **magpie** (circle -> dive -> carry -> flee, red
  ground pulse, steal minigame, +250 for a bark-off), **the RALLY** (flock goes
  home with <= 2 loose), levels 14-16, a 16-round level select.
- **R14**: dog tail / coat pass, balance. (Round 14's notes were folded into 13.)

## Round 15 (this round) - focus: FULL PLAYTHROUGH POLISH
Shot log (41 PNGs): title, brief, level select (16 rounds), the first seconds of
round 1, a full `herd:` autopilot playthrough to the win card, level 16 (night,
storm, bulls, magpies), the fail card, pause, a close inspect of the dog and of
the ground, and six level-swaps back to back. **Zero console errors in every
pass**, 60 fps held throughout (`__dbg().fps` = 60 while sprinting).

### The 10 worst problems found this round
1. **A 10 m wide brown slab lay across the meadow.** The decorative "winding
   farm track" is an arc at radius 56 m shifted -10 in z, which swung a whole
   stretch of it INSIDE the 38 m paddock. From the chase camera it filled a
   quarter of the screen with a staircased brown boardwalk. (Hunted this one
   down with a raycaster + material-swap probe: not the dirt shader, not the
   vertex colours, not shadows, not the texture - it was an InstancedMesh, which
   the raycaster was not reporting.)
2. **Literal HTML on screen.** `warn()` is `textContent`, but the bolting-sheep
   warning passed `<b>...</b> &mdash; ...`, so the banner printed
   `<B> A SHEEP IS BOLTING </B> &MDASH; CLOSE IN...` in caps across the top of
   the play area. (The same bug class was "fixed" in R13 for the magpie
   warning only.)
3. **The night rounds were unplayable.** sunI 0.62 / hemiI 0.52 / fillI 0.26 on
   top of a 1.24 exposure: the fence, the mud, the bulls and the ground were a
   black hole with floating white bricks in it.
4. **The dog was the hardest thing on the field to find** - a small dark blob in
   a heap of white sheep, 14 m back and 10 m up, with a 0.30-opacity ground ring.
5. **Toasts collided with the warning banner** and each other (4 deep, unbounded
   width, `white-space:nowrap`), covering the round-up panel and the timer.
6. **The trodden trail was a hard-edged ribbon** with a saw-tooth border that
   read as a plank walkway rather than a worn path.
7. **Unearned challenges were invisible**: 42% opacity tan text on a cream card.
8. **The level-select hazard tags** wrap to four lines, so the tiles are ragged.
9. **The last-sheep stall is still the weak spot** of the core loop: in the
   autopilot run 5 sheep went in 20 s and then the round took another 30 s
   chasing one sheep that stood still 25 m away.
10. **Sheep are still one silhouette family** (four rounds on this list).

### What changed
- **The farm track can no longer enter the paddock**: any instance inside
  `|x| < FENCE+8 || |z| < FENCE+8` is skipped. The meadow is clean again and the
  chase camera no longer stares at a brown slab.
- **Night rebalanced** (sunI 0.92, hemiI 0.86, fillI 0.46, exposure 1.30, warmer
  sky/fog/cloud). Still unmistakably night, but every hazard keeps a silhouette.
- **The dog reads**: DOG_S 1.26 -> 1.42, the coat lifted from 0x7a5636 to
  0x94663c, and the ground marker rebuilt as a 2.9 m bright gold collar at 0.52
  opacity (was a 2.05 m ghost at 0.30). You now find your own animal instantly.
- **Toasts**: capped at 3, moved to `top:198px` under the round panel, wrapped
  instead of running off screen. **Warning banner markup fixed** (plain text).
- **The trail** is now a soft 6 m falloff at 0.42 strength - a worn path, not a
  plank bridge.
- **Challenge chips** on the brief and win cards are readable (0.78 opacity,
  warm ink, a faint tile behind each).
- Dev helpers kept for the harness: `window.__ray(nx,ny)`, `window.__look()`,
  `window.__free()` (they cost nothing and made this round's diagnosis possible).

### Still weak (honest list for round 16)
- **The dog still does not read as a collie from the chase camera.** It is a
  brown-and-cream quadruped that reads closer to a calf. The rebuild needs to
  happen from the actual render, not from the code: use `__look()` to frame the
  dog from the real camera distance and iterate on the SILHOUETTE (rump, tail
  carry, ear set) until it reads at 20 m. The R12/R14 note has been on this list
  for three rounds.
- **No music**, still. The bed is birds + wind + an occasional baa.
- **The last-sheep stall.** The rally helps at <= 2 loose but does nothing for
  the 30 s where one sheep stands 25 m away. It needs a visible tall beacon and
  a "call the flock" bark, not just ground rings.
- **Sheep are one silhouette family** - no shorn / heavy-fleece variants, no
  size range, faces never visible from the chase camera.
- **Level-select tiles are ragged** because the hazard tag wraps to four lines;
  they need a fixed height and a truncated tag.
- **Occluder fade covers trees only.** A bush in front of the dog still eats it
  (seen in the round-1 shot at the gate).
- The pen's "PEN" board has a stray teal glyph artifact on its right edge.
- Difficulty is still "more hazards"; only the rally changes a rule.
