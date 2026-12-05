# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - content**: 13 levels with a curve, rams, crows, wolves, lambs, prize
  sheep, mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R4 - R7**: neutral tone mapping, collie rebuild, ground cover rewrites,
  warm wool palette, herding fixes, real night, camera pull-back, rbox on every
  animal, five tree species, HUD panels.
- **R8 - new content**: the **bull** (rear tell -> charge, bark to swerve),
  **golden fleece** pickups, the **gale** (wind, rain, lightning), levels 11-13.
- **R9 - juice / readability**: grass rebuilt as tapered blades, dog scaled up,
  grass kick-up when running, shake + hit-stop on penning, bulls pick a victim,
  orange danger ring, rain retuned, last-15 s tension audio.
- **R10 - full playthrough polish**: 13 levels verified error-free, sward grass,
  pen-floor decals, contact blobs, countable stars, round-name minimap label.
- **R11 - bugs / camera / feel**: ground detail in the FRAGMENT SHADER, chase
  camera raised with a `camClear()` boom walk, tight warm reticle + chevron,
  prize ewe gold rosette, grass colour lift toned down.
- **R12 - art direction**: the dog rebuilt for the back view (no more office
  chair), trees pushed to a 13 m band at the fence, two new species (fir,
  bramble), time-of-day-aware grass self-lift, sun/hemi/fill contrast, softer
  trail, low cloud banks, HUD recoloured to warm timber glass, night rebalanced.

## Round 13 (this round) - focus: NEW CONTENT (a new enemy, three new levels, a new late-round mechanic)
Shot log: title, level select (16 rounds), brief, first seconds, run, sprint,
bark, turn, magpie carry x2, the final night round, the blackout, level 1 again,
win panel. **Zero console errors in every pass** (one caught and fixed: the
magpie's wing array was never pushed to, so `updateMagpies` threw on frame 1).

### The 10 worst problems at the start of the round
1. **No new content since R8.** Five rounds of polish on the same four hazards;
   the game had not added an idea in a long time.
2. **The last-sheep stall** (carried from R11, untouched three rounds): the
   final two head outrun the dog into a far corner and the round dies there.
3. **Stealing needs an answer.** Nothing in the game could take a sheep away
   from the player, so the last minute had no tension at all.
4. **16 levels did not fit the level-select card**: at 13 rounds the grid was
   already tight; the new rounds pushed the title off the top and the Title
   button off the bottom of a 720 px screen.
5. **The magpie had no fair warning.** First test run: two sheep stolen in ten
   seconds while the player stood still - the bird dived the instant the round
   started, from 20 m up, with no ground cue.
6. **The dog is still the worst-drawn object in the frame** (R12's own list):
   from the only camera the player ever sees it is a dark box with two pale
   patches; the tail does not read.
7. **Sheep are still one silhouette family** - the same sphere cluster at three
   sizes; no shorn sheep, no heavy fleece, no size range beyond the lamb.
8. **Difficulty is still only "more hazards"**: no round changes a rule.
9. **No music.** The bed is birds + wind + an occasional baa.
10. **Fences / props are still 1-tone brown boxes** and the ground texture
    tiles at ~110x, so it aliases into fine noise at distance.

### What changed (this round)
- **NEW ENEMY: the magpie.** A black-and-white bird with a long tail, white
  belly and wing bars, 1.7x scale so it reads at 30 m. State machine:
  `circle` (20 m up, orbiting the flock) -> `dive` (a red ground pulse under it
  so the threat is visible from behind) -> `carry` -> `flee`. It always takes
  the sheep **furthest from the dog**, which makes the threat legible.
- **The steal minigame.** On a grab the bird **struggles in place for 3.2 s**,
  climbing a few metres with the sheep dangling and its legs kicking, then flies
  for the nearest stretch of fence. Bark within 19 m (or walk within 6.5 m) and
  it drops the sheep where it stands: **+250**, a gold ring, wool tufts, a
  chime. Let it over the fence and the head is gone (`loseSheep`).
- **Balanced so a round cannot be stolen from you while you are playing**: an
  8-20 s first approach, 16 s cooldown after a successful steal, 5.4 m/s escape
  speed, red warning toasts ("Magpie diving - BARK it off!", "STEAL!"), pulsing
  ground rings under both the diving bird and the carried sheep.
- **NEW MECHANIC: the RALLY.** With two head or fewer loose the flock breaks up
  and goes home: flight radius -40 %, top speed -30 %, a steady walk toward the
  gate that ramps in over ~3 s, gold ground pulses under every rally sheep, and
  a "LAST 2 - follow the gold beacon" toast. This is the first real answer to
  the stall that has been on the list since R11.
- **THREE NEW LEVELS (14, 15, 16)**, all built around the thief:
  14 *Thieves at Noon* (2 magpies, 13 head, race walls, mud),
  15 *The Thieving Dusk* (3 magpies, bull, wolf, 16 head),
  16 *The Long Night Watch* (the new finale: 18 head, gale, 2 bulls, 2 wolves,
  3 magpies, 5 fleeces, 270 s). Magpies also added to 13, so every late round
  now has a thief. Star total is 48.
- **Level select rebuilt for 16 rounds**: six columns, tighter tiles, a
  scrollable card capped at 94 vh, and a `THIEVES` hazard tag. Everything now
  fits a 1280x720 screen without scrolling.
- Onboarding toasts for the magpie, hazard chips in the brief, `magpies` in
  `__dbg` and `window.__game` for the test harness.
- Two bugs found by looking at the PNGs and fixed: the magpie's wing array was
  never filled (a hard crash on frame 1 of any thief round) and the steal
  warning went through `warn()`, which is `textContent`, so the banner printed
  literal `<b>STEAL!</b>`. Magpies now also stay out of the chase camera's near
  field, like the crow.

### Still weak (honest list for round 14)
- **The magpie is not verified in play yet.** It runs clean and the states
  cycle, but I never got a screenshot with a carrying magpie inside the camera
  frustum, and I have not played a full round against it. Its silhouette, its
  shadow (it has none - it is 9 m up with no ground blob) and the "is that a
  bird or a crow?" read all need a look. Its dive also still uses the crow's
  near-camera push, which the magpie does not have: **it can fly through the
  chase camera.**
- **The dog is still bad.** Untouched this round. It needs the R12 list
  executed: a bigger, higher, more vertical tail brush and a warm tan saddle so
  the silhouette has a bright anchor.
- **Sheep are still one silhouette family** - no shorn / heavy-fleece variants,
  no size range, faces never visible from the chase camera.
- **The rally is untested at scale.** I verified it does not throw, but not that
  it actually finishes a stalled round; the beacon is ground rings only, which
  are easy to miss at 40 m. A tall gold beam would be much stronger.
- **Difficulty is still "more hazards"** - the rally is the only rule change,
  and it helps rather than challenges.
- **No music**, still.
- **Fences / hay bales are still 1-tone brown boxes**; the ground texture still
  tiles at ~110x.
- Crows still occasionally fly through the camera at the top of the frame.
