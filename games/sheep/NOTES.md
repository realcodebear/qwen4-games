# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R10**: the **bull**, golden fleece pickups, **the gale** (wind, rain,
  lightning), levels 11-13. Shake + hit-stop, danger rings, sward grass, decals.
- **R11 - R12**: ground detail in the FRAGMENT SHADER, `camClear()` boom walk,
  warm reticle + chevron, prize-ewe rosette, trees pushed to a 13 m band.
- **R13**: the **magpie** (steal minigame), **the RALLY**, levels 14-16.
- **R14**: dog tail / coat pass, balance.
- **R15**: playthrough polish, farm track can no longer enter the paddock, night
  rebalanced, dev helpers (`__ray`, `__look`, `__free`) kept for the harness.
- **R16**: dog rebuilt (short body, high head, red bandana), THREE-QUARTER chase
  rig, one-press-to-play, **THE CALL** endgame mechanic, sky bounce lifted,
  minimap wedge, level-select tags fixed.
- **R17**: VISUAL PASS. Split-tone colour grade ShaderPass, palette desaturated,
  bloom 0.26/1.05, fog pulled in to 85-105 m, the chase-rig axis bug FIXED (the
  dog finally faces away from the lens), sheep marks moved off the back, grass
  emissive cut, HUD icons to inline SVG, minimap survey grid, night darkened.

## Round 18 (this round) - focus: NEW CONTENT + the dog
Shot log: menu, brief, 3 play passes, sprint, bark, freecam dog studies
(front / side / three-quarter), levels 13 / 14 / 17 / 18, the creek from two
angles, ford + wade probes via `eval`, the win card, the fail card, the level
select. **Zero console errors in every pass.**

### The 10 worst problems found this round
1. **The dog was a COW, not a dog.** Verified in a freecam close-up: two fat
   cream slabs pinned to the FLANKS, a cream belly bar, a cream chest plate and
   a 1.30 m cream ruff ring on a 0.94 m chest - so from the always-above chase
   camera it was a black-and-white pied bull with white boots.
2. **The ruff floated.** The ring was wider than the shoulders and its puffs were
   randomly rotated, so a cream box hung in mid-air next to the dog.
3. **The tail detached.** A 0.24 m stub, then a gap, then the cream brush.
4. **The head was a 0.68 m cube** on a 0.52 m neck with cream blobs on the sides
   instead of a muzzle - it read as a brick with ears.
5. **No new content in six rounds.** Every level is the same square paddock with
   "one more hazard". Difficulty never changes a RULE.
6. **The flock is one white blob.** Every ewe is the same scale, the same wool
   and the same white, so twelve of them read as a single popcorn mass and you
   cannot tell which head you have already driven.
7. **Sprint feedback was invisible** (R17 note, unfixed): the `#speed` wash was
   masked almost to nothing.
8. **The win camera framed half an empty meadow** with the pen at the edge.
9. **Level-select chips truncate** ("BULLS·STORM…") and never mention the new
   mechanic.
10. **The dog's legs were stubby blocks** with cream boots as big as the thighs,
    so it stood on four chair legs.

### What changed
- **NEW CONTENT - THE CREEK.** A real stream through the paddock, and a real
  herding rule, not scenery:
  - `CREEK` / `FORDS` are parsed in `buildWorldFor` BEFORE the ground is built,
    because the channel is cut into the heightfield (`terrainH` dishes it).
  - **Sheep will not cross moving water.** `creekPush()` is a soft wall for the
    flock (rams, wolves and bulls too) exactly like a race fence, and they are
    also steered clear of the bank 3 m out so the flock flows ALONG a creek
    instead of grinding to a halt against it. A splash and a droplet pop when one
    refuses.
  - **The FORD is the only way across.** A gravel bar with stepping stones; sheep
    may cross it but at 55% speed, so a crossing is a slow, exposed operation.
  - **The dog can wade** at 70% speed: white spray, a ripple ring on the surface
    and a new `sfxSplash()` (band-passed noise + chirp) on every pawfall.
  - Trees, rocks, reeds and every spawned entity keep out of the channel
    (`nearCreek()`), the creek is drawn on the minimap in blue with a white ford
    dot, and the level-select chip says "a wall for the flock - cross only at
    the ford".
  - **Feedback**: the first sheep that refuses the water fires a one-per-round
    toast ("THE FLOCK WON'T CROSS THE CREEK - drive them to the FORD") plus a
    baa, so the new rule is taught by the world instead of by a wall of text.
- **TWO NEW LEVELS** (18 total): **17 The Crossing** (one creek, one ford, rams +
  crows + mud) and **18 Two Branches** (a long diagonal creek with TWO fords,
  a bull, a wolf, magpies, storm-free golden hour). Both are routing puzzles:
  the pen is on the far side of the water, so the whole round is "which ford".
- **THE DOG IS REBUILT (3rd time, and this time structurally).** The body is one
  continuous dark mass (chest / barrel / haunches, no bright patch on a flank
  ever); cream only where a collie has it - a narrow chest bib, a tight neck ruff
  (0.74 m, puffs at radius 0.34, strictly inside the shoulder line), narrow socks
  and a tail tip; a narrower skull with an occiput taper, cheek taper and a long
  tapered muzzle; a two-link tapered tail that visibly leaves the hip; hind
  thighs; longer legs so it stands on legs instead of a loaf.
- **Level select** now tags the creek rounds "CREEK · …" and the brief lists the
  ford count, so the new mechanic is advertised before the player pays for it.
- **Sprint** streaks are now driven by the real speed with a wider mask.
- **Win camera** frames the midpoint of the dog and the gate from 17 m / 11 m
  instead of 23 m on the pen centre.

### Still weak (honest list for round 19)
- **The creek is one idea and two levels.** It should be in the mid-game too (a
  ford on 8 or 9), and the water is a flat ribbon: no current lines, no reflection
  of the sky, and the ribbon shows visible cross-section steps where it bends.
- **The dog still only half-reads.** The silhouette is finally dog-shaped, but it
  is still 20 interpenetrating boxes with hard seams and no taper between the
  rump, barrel and chest. It needs fewer, larger, overlapping forms.
- **The flock is still one white blob** (problem 6 - NOT fixed this round): no
  per-sheep identity, no size/wool variation beyond one random scale.
- **Trees are still five species of green broccoli** with flat Lambert canopies:
  the largest objects in frame and the least considered.
- **The endgame is still slow** and only the RALLY / CALL change the rules there.
- **No music.** The bed is birds + wind + an occasional baa.
- **Difficulty is still "more hazards"** everywhere except the creek, the rally
  and the CALL.
