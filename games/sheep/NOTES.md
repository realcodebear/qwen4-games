# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save. Neutral
  tone mapping, collie rebuild, ground rewrites, warm wool palette, real night,
  camera pull-back, rbox on every animal, five tree species, HUD panels.
- **R8 - R10**: the **bull**, golden fleece pickups, **the gale** (wind, rain,
  lightning), levels 11-13. Shake + hit-stop on penning, danger rings, last-15 s
  tension audio. Sward grass, pen-floor decals, contact blobs, countable stars.
- **R11 - R12**: ground detail in the FRAGMENT SHADER, `camClear()` boom walk,
  warm reticle + chevron, prize-ewe rosette. Trees pushed to a 13 m band, two new
  species, time-of-day-aware grass lift, HUD recoloured to warm timber glass.
- **R13**: the **magpie** (circle -> dive -> carry -> flee, steal minigame),
  **the RALLY**, levels 14-16, a 16-round level select.
- **R14**: dog tail / coat pass, balance.
- **R15**: full playthrough polish - the farm track can no longer enter the
  paddock, night rebalanced, toasts capped and moved, warning-banner markup
  fixed, the trail softened, challenge chips made readable, dev helpers
  (`__ray`, `__look`, `__free`) kept for the harness.

## Round 16 (this round) - focus: BUGS, CONTROLS, CAMERA, GAME FEEL
Shot log: title, brief, 8 play passes (run / sprint / turn / bark x2 / three-
quarter inspect), a full 80 s `herd:` autopilot to the win card, the level
select before and after the tile fix. **Zero console errors in every pass.**

### The 10 worst problems found this round
1. **The dog read as a horse**, fourth round running. Root cause was structural,
   not colour: a 2.7-unit-long body with the head barely above the backline, so
   from a dead-behind camera you saw one long slab with two pricks on top.
2. **The coat was warm chocolate - the same value as the trodden dirt trail** -
   so the dog vanished exactly when it stood on the path it had worn.
3. **The camera was a survey rig** (13.9 back / 9.9 up, eye 8.2 ahead): the dog
   was 150 px, its own body blocked the middle of the frame, everything felt
   floaty and unresponsive.
4. **Two presses before you could play**: Enter on the title opened the round
   brief, Enter again started it. The first 10 seconds were menus.
5. **The bark had no weight.** Two 0.2 s additive rings that were invisible on
   sunlit green (the fade was quadratic AND additive), a WOOF sprite that faded
   in a quarter second, and a 17 m reach that stopped dead in front of a 20 m
   flock. Pressing the core verb produced nothing you could see.
6. **The last-sheep stall** - measured, not guessed: an autopilot run penned 5
   of 6 by t=30 s and then spent **45 s** watching the last ewe drift away from
   the gate. The rally ramped at 0.5/s and pulled at 4.3, and *slowed* the sheep.
7. **Tree shadows were near-black scorch patches** on the saturated sward
   (sun 3.9 vs hemi 0.62), which read as rendering artifacts.
8. **The minimap dog marker rendered as the letter "A"** at 26 px.
9. **The flock edge marker landed on top of the stamina / bark HUD** and read as
   a stray glyph clipped by the bottom of the screen.
10. **Level-select tiles were ragged** - the hazard tag wrapped to four lines.

### What changed
- **The dog was rebuilt from the render, not the code.** Compact deep-chested
  border collie: short body, HIGH head on a real neck, a wide white RUFF ring at
  the neck, a white blaze up the whole face, white socks on all four legs, a
  slim tail carried UP in a hook above the backline, and a **near-black coat**
  (0x26262f) instead of chocolate. Black on green is the highest contrast the
  meadow allows and it no longer matches the dirt. DOG_S 1.42 -> 1.28 (it was
  cow-sized, which is half of why it read as cattle).
- **THREE-QUARTER chase rig.** `CAM_OFF = 0.36` rad: the camera trails 20 deg
  off the dog's back instead of dead behind. Movement stays exactly
  camera-relative (camYaw IS the movement basis) so W is still "up screen", but
  you now see the side, head, muzzle, socks and tail every frame. This single
  change did more for "does it read as a dog" than four rounds of model tweaks.
- **Camera pulled in and down**: 13.9/9.9 -> 11.8/7.7, eye 8.2 -> 6.6 ahead,
  look-at y 1.0 -> 1.25. The dog is a character on screen now, not a chess piece.
- **One press to play.** Enter / Space on the title starts the round directly
  (`briefIdx` remembers the brief's level); Enter on the brief starts it.
- **The bark is loud now**: four shockwaves out to its real 21 m reach with a
  LINEAR alpha fade (the quadratic one made every big ring invisible), a pooled
  flash point-light, a harder camera kick, a longer WOOF, and the sheep reach
  raised 17 -> 21 m so a bark lands on a flock you can actually see.
- **THE CALL** - new mechanic that kills the stall: with three or fewer loose, a
  bark overrides every other steering force and the loose flock trots straight
  to the dog, with a blue ring, "COME ON!" pops and a chime. The rally was also
  strengthened (starts at 3 loose, ramps 0.5 -> 1.4/s, pulls 4.3 -> 8.6, and now
  *speeds the sheep up* instead of slowing them). Result: the same autopilot now
  **finishes the round in 74.8 s** instead of failing to finish in 80 s.
- **Lighting**: sky bounce x1.45 and fill x1.35. Shade is a cool blue-green
  again instead of a burnt hole; lit faces still separate.
- **Minimap marker** is a solid wedge (no notch to misread as an A).
- **Edge markers** clamp to a taller rim ellipse pushed up the screen, clear of
  every HUD panel.
- **Level-select tags** are a fixed two-line clamped box: the grid is even.

### Still weak (honest list for round 17)
- **The endgame is still slow.** The autopilot finishes, but the last two ewes
  mill around the dog for 30-40 s before the gate funnel catches them. The CALL
  helps a human (who barks) but the automatic rally still only works when the
  sheep happen to be roughly aligned with the gateway. The gateway funnel needs
  to pull from ANY angle, not just when `gl[0] < -PEN.hw + 2`.
- **No music**, still. The bed is birds + wind + an occasional baa.
- **The white tail tip still projects onto the rump** when the dog runs
  straight away from the camera. It reads at the 3/4 angle but not dead-behind.
- **Sprint has almost no feedback**: 17 stamina/s from 100 is invisible in one
  second, and there are no speed lines or a real FOV punch.
- **Sheep are one silhouette family** (five rounds on this list): no shorn /
  heavy-fleece variants, no size range, faces never visible from the chase cam.
- **Occluder fade covers trees only** - a bush still eats the dog.
- **The pen's "PEN" board has a stray teal glyph** on its right edge (R15, still
  there).
- **Bark shockwaves are pure additive gold**, so on a bright day they read as a
  white swoosh rather than a shout; a saturated non-additive ring would be
  better.
- Difficulty is still "more hazards"; only the rally and the CALL change a rule.
