# Sheepdog Round-Up - round notes

## Old rounds (summarised)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R12**: the bull, golden fleece, the gale, levels 11-13, the ground
  detail FRAGMENT SHADER, `camClear()`, prize-ewe rosette, tree band.
- **R13/R14**: the magpie (steal minigame), THE RALLY, levels 14-16, dog coat pass.
- **R15/R16**: playthrough polish, THREE-QUARTER chase rig, one-press-to-play,
  THE CALL, minimap wedge, level-select tags.
- **R17**: VISUAL PASS - split-tone grade, palette, bloom, fog, chase-rig fix.
- **R18**: THE CREEK (water is a fence, the ford is the only way), levels 17-18,
  the dog rebuilt structurally, sprint streaks, win camera.
- **R19**: gate waypoint, per-sheep identity, DOG COATS, the long-run sprint,
  HURRY, the gold CALL, rebuilt level select, `window.__clock()`.
- **R20**: light rig de-blued, screen-constant text pops, crowd rig, beacon fade,
  the gateway is not blockable, THE SADDLE, tighter clocks, straw-gold palette.
- **R21**: bark light tamed, one shockwave, the chase rig leans toward the animal,
  faster `camYaw`, the dog is a solid animal, personal space 4.1 m, CHAIN WINDOW.
- **R22**: grass litter tamed, real shockwave texture, no ground marker, trees
  rebuilt with tapering trunks, gauges as recessed tracks, paper-notice cards.
- **R23**: THE FOX + its den (lurk / stalk / carry / flee), hay bales + a stone
  trough as solid props, rounds 19-22, the gold tile bug, sprint made a resource,
  the 8x3 level grid.

## Round 24 (this round) - focus: FUN AND DEPTH
Shot log: title, level select, brief, rounds 1 / 9 / 20 at rest and mid-run,
bark + sprint, a 70 s `herd:` autopilot drive, the win card, a forced win on
round 20. **Zero console errors in every pass.**

### The 10 worst problems found this round
1. **No goals during play.** The only objective was "pen them all". Stars, best
   times and three challenges existed, but two of the three were only revealed
   on the win card, so there was nothing to chase WHILE you played and no reason
   to go back to a round you had already won.
2. **The dog's coat was a red suitcase.** The R20 saddle - a 0.52 x 0.13 x 0.84
   slab across the spine, two rib flaps, cream piping - read as a lunch box
   strapped to a black cow from the only angle the game is ever seen from.
3. **The flock was one white marshmallow.** The per-sheep wool jitter was
   +/-0.015 in lightness, which quantised to ONE step, so all thirteen ewes were
   the same white.
4. **A bark was nearly silent on screen.** One thin ring and a "WOOF!", with no
   indication of which sheep answered it. The whole core verb had no feedback.
5. **Every bark painted an 11 m gold plate on the grass.** The R20 shockwave
   grew to 11 m, which is a dinner plate across the bottom third of the frame.
   The CALL rings were worse (grow 7 per sheep).
6. **The working ground was still a forest.** Eleven mid-paddock props plus
   fourteen edge trees; the chase camera kept a canopy in frame on most rounds.
7. **The windmill was a featureless pale cylinder**, the brightest object in
   half the frames and clipped by the top of the screen.
8. **The toast stack sat on top of the objective panel.** Adding anything to
   that panel pushes the banners underneath it.
9. **Toasts never seemed to expire.** The endgame CALL re-fires on every bark,
   so the same banner was effectively permanent from the last three head on.
10. **The dog vanished at dusk and night.** 0x4c4d5c ink fell to the same value
    as shaded sward; R22's lift was not enough.

### What changed
- **BONUS GOALS (new system - the depth and replay hook).** Every round now
  carries **three named side objectives**, chosen from the level's own hazards by
  `buildGoals()` and shown LIVE in the HUD under the score, with a tick box and
  a running counter (`Drive off 3 pests 1/3`, `Chain x4 3/4`). Each one is worth
  **+400** with a toast, a chime, a flash, a `GOAL!` pop and a burst of gold
  bits; failures grey out and strike through the moment they become impossible
  (`Lose no sheep` dies with the first sheep, `First 3 in 40s` at 40 s, `Half
  penned` at 40% of the clock). The goals are listed as green chips on the round
  brief BEFORE you start, tallied as `BONUS GOALS n/3` on the win card, and
  stored per level in `save.gb` as a bit mask with a count on the level tile.
  Nine goal types: lose no sheep, beat par, first 3 in 40s, half penned with 40%
  left, grab every fleece, chain x4, drive off 3 pests, score 2500, pen 6 in the
  first half. `par` and `clean` are `end:true` - they are judged at the whistle
  only (evaluated live they ticked over on frame one).
- **THE SADDLE IS GONE (2).** The coat colour now rides where an animal wears
  it: two small haunch caps inside the body outline, a low croup patch, a thin
  yoke behind the withers, and the ear flaps. The tail went back to ink-and-cream
  (a coloured tail read as a red bandage). All four dog coats are still visible
  as load-out choices, and now they read as markings instead of luggage.
- **THE FLOCK HAS INDIVIDUALS (3).** Wool jitter widened to cross two quantise
  steps (cream / chalk / fawn / dusk grey) and the size spread went from
  0.70-1.04 to 0.66-1.10, so a flock has a front rank and a back rank.
- **BARK JUICE (4).** Every sheep the bark actually catches now kicks up a dust
  puff, throws a tuft of its own wool, gets a `!` pop and does a squash-and-
  stretch bounce; sheep that are running throw dust and a blade of sward. You
  can SEE which head answered.
- **THE GOLD PLATE IS GONE (5).** The bark shockwave grows to 5.6 m at 0.40
  alpha (was 11 m at 0.52) and the CALL rings to 3.6-4.4 m. It still reads as a
  pulse; it no longer reads as a decal.
- **THE MIDDLE IS OPEN (6).** Mid-paddock props cut from 11 to 6, low kinds only.
- **THE MILL IS A MILL (7).** Stone plinth, tapered ocher body, three dark
  hoop bands, a gallery deck with eight posts, shorter blades in a duller cream.
- **HUD (8, 9).** The toast stack moved to `top:258px`, clear of the taller
  panel; identical toasts inside 4 s are dropped; the CHAIN WINDOW label is now
  dark-on-gold instead of white-on-gold, which is what made it look garbled.
- **THE DOG READS AT DUSK (10).** INK 0x4c4d5c -> 0x5d5f70, SOOT 0x2b2c36 ->
  0x363848.
- **Dead weight removed.** The old "Challenges" row (lose no sheep / beat par /
  score 2600) is gone from the brief and the win card - it is a subset of the
  bonus goals now, and the brief was tall enough to push the Start button down.
  The `save.ch` mask still drives the tick row on the level tiles.

### Still weak (honest list for round 25)
- **The endgame fence-pin is STILL untouched** (R19-R23). `gateAim` does not
  prefer the short way round for a rallied sheep that is OUTSIDE the pen box,
  so the last three head can still park between the pen's back wall and the
  paddock fence. This is the single biggest gameplay bug left.
- **The heap is better but not solved.** Tonal and size variety helps, but 13
  sheep at the gateway still interpenetrate into one mass. Separation is still
  a 1.9 m positional push with no lane / queue behaviour at the gate.
- **The dog is still not a beautiful animal.** It reads as a dog now and the
  markings are right, but the head is small relative to the body, there is no
  neck articulation while running, and the gait is a leg-swing with no
  shoulder/hind quarter counter-rotation.
- **The pen-floor straw apron still spills** outside the pen with a hard
  polygon edge (visible as a tan slab on the grass near the pen on rounds where
  the camera looks across it), and the mud is still a hard-edged brown disc.
- **No aerial perspective**: the paddock, the tree line and the hills are three
  flat bands with no haze gradient between them.
- **The bonus goals are not tuned.** `Score 2500` and `Chain x4` are trivially
  easy on small rounds and near-impossible on 18-head rounds; the pool should
  scale with `headCount(L)`.
- **No sound for the new goal tick** beyond the shared chime, and the fox still
  has no call of its own.
- **`boltersEscaped` was removed** but the bolter mechanic itself still has no
  counter, so "settle a bolter" is not a goal you can chase.
