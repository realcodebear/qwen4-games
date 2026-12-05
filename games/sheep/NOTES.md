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
- **R17**: VISUAL PASS - split-tone grade, palette, bloom, fog, chase-rig axis fix.
- **R18**: THE CREEK (sheep will not cross water, the ford is the only way),
  levels 17-18, the dog rebuilt structurally, sprint streaks, win camera.
- **R19**: FUN AND DEPTH - the gate waypoint (no more ewes wedged in the pen
  wall), per-sheep identity (ear tag / flank / tail flag / face colour), DOG
  COATS bought with stars, the long-run sprint, HURRY, the gold CALL, a rebuilt
  level select, `window.__clock()`.

## Round 20 (this round) - focus: full playthrough polish
Shot log: title, four autopilot playthroughs of round 1 (start to win card),
the pause card, the win card, the fail card, the level select, a close-up of the
flock, a bark in the open, the gateway endgame, the Grand Final at night.
**Zero console errors in every pass.**

### The 10 worst problems found this round
1. **Blue paint on the sheep.** The fill light was `0x9fd0ff` and the hemi sky
   `0xa8d8ff`, so every soft-shadowed patch of fleece went cyan. From the chase
   camera the flock looked like it had been sprayed - the single ugliest thing
   in the game, and it was on every ewe, every frame.
2. **"COME ON!" covered the screen.** Pop sprites were scaled by their canvas
   aspect, so a long shout became a 7 m wide billboard that hid the whole round
   for a second (`shots/sheep-03-p3.png` from the review pass). The `WOOF!`
   caption's `scale.multiplyScalar(0.46)` was dead code - `updatePops` rewrites
   the scale every frame - so the bark text sat on the dog's head at full size.
3. **The camera ended up inside the flock.** Working a tight group put a sheep
   2 m from the lens: a wall of wool across the middle of the frame, the dog
   half off the bottom edge.
4. **The gateway washed the screen orange.** Driving the last sheep in put the
   chase camera INSIDE the beacon's additive gold column: the right half of the
   frame went flat orange with a hard vertical seam.
5. **The endgame still died.** Two runs in a row ended with one ewe parked 2.5 m
   from the gateway at speed 0.3 - the dog standing on her back, flee force
   against rally force. The round was unwinnable without a bark.
6. **The dog was an anonymous black blob** and a coat unlock was invisible: the
   only coloured thing on the animal was a kerchief at its throat, under the
   body, where the camera never looks.
7. **Round 1 was free.** A bot penned 6 in 17.5 s (R19) against a 72 s par; the
   clock was 140 s. Nothing in the first four rounds was a decision.
8. **16 head is not one flock.** Cohesion was a fixed 0.45 pull with a 14 m
   radius, so the big rounds shattered into four corners.
9. **Off-palette blue everywhere else**: the off-screen flock marker, the
   "nearest loose sheep" chevron and the flock pill were ice blue in a
   gold-and-cream world; the Bark bar label sat half under its icon.
10. **The bark read as a debug overlay**: four solid 17 m rings painted on the
    grass, plus a light flash and a caption on the dog.

### What changed
- **LIGHT RIG (fix 1).** The fill is now a pale grass bounce (`0xd2e2cf`,
  golden hour `0xffd7a4`, dusk `0xd79a86`) and every time of day lost its
  saturated blue; a small warm ambient (`0xfff0da`) floors the shade so a
  shadow keeps straw warmth instead of collapsing to blue-black. The flock is
  cream again.
- **TEXT POPS ARE SCREEN-CONSTANT (fix 2).** `updatePops` derives the sprite
  scale from the camera distance and clamps the aspect, so a shout is always
  readable and never a wall; `WOOF!` is a small caption up and BEHIND the dog.
- **CROWD RIG + LENS CULL (fix 3).** The boom measures how much animal is
  packed within 7.5 m of the dog and pulls back / up (up to +3.1 m, +2.1 m);
  any sheep within 2.4 m of the lens is culled with hysteresis.
- **BEACON FADE (fix 4).** The gate shaft, halo, ground ring and the rally
  column all fade to nothing inside 9 m of the gateway, so the goal reads from
  the field and disappears the moment you stand in it.
- **THE GATEWAY IS NOT BLOCKABLE (fix 5).** Two new rules: a rallied ewe BENDS
  around the dog when it is squarely on the way (perpendicular steering), and
  inside 9 m of the gate a rallied ewe stops negotiating and walks in
  (the flee force is damped). Autopilot runs now finish; the last three metres
  are the player's job, not a stalemate.
- **THE SADDLE (fix 6).** The coat colour now also rides on the dog's back: a
  saddle seat over the spine, two rib flaps and a withers roll, all inside the
  silhouette. Finding yourself in a heap of sheep is instant, and every coat
  unlock is visible from the chase camera.
- **TUNING (fix 7).** Clocks are 26% tighter on round 1 and 16-20% after it,
  pars sit at ~0.80 of the old value, and rounds 1-2 carry two golden fleeces
  so the walk to the pen is an option with a prize.
- **COHESION SCALES (fix 8).** Neighbour radius and pull both grow with head
  count (up to +180 m^2 and +0.55), and the loose-flock pull starts at 7 m
  instead of 9 m.
- **PALETTE + HUD (fix 9).** The chevron, the off-screen marker and the flock
  pill are straw gold; the bar labels are clear of their icons.
- **BARK (fix 10).** Two thin waves instead of four painted ribbons, plus the
  existing dust collar and grass spray.

### Still weak (honest list for round 21)
- **The autopilot is still a mediocre player.** It pens 3-6 of 6 on round 1 and
  occasionally times out at 104 s. That is probably correct difficulty for a
  human, but it has NOT been verified by a good player: the pars need one more
  play-test pass by hand (start the round, drive it properly) before they can be
  called fair.
- **Night still reads as an overcast day.** The Grand Final is dark in the sky
  and bright on the ground. The moon needs to actually own the frame: darker
  sward, a real pool of lantern light at the gate, a cool rim on the sheep.
- **No combo meter.** The chain is still text only; there is no decaying
  multiplier bar, so the score loop has no visible tension.
- **The bull is still a dark blue-black box** and the trees are still five
  species of green broccoli.
- **Trees in the open paddock** block sight lines and the camera boom; they are
  collidable but they clutter the middle of the field where the action is.
- **The win card's challenge chips can light up on an empty round** (a win with
  0 penned still ticks "Flawless"), and the card never says the head count.
