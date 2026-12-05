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
- **R19**: FUN AND DEPTH - gate waypoint, per-sheep identity, DOG COATS, the
  long-run sprint, HURRY, the gold CALL, rebuilt level select, `window.__clock()`.
- **R20**: light rig de-blued, screen-constant text pops, crowd rig + lens cull,
  beacon fade, the gateway is not blockable, THE SADDLE, tighter clocks, cohesion
  scales with head count, straw-gold palette, thinner bark waves.

## Round 21 (this round) - focus: bugs, controls, camera, game feel
Shot log: title screen (x3 framings), the first 2 s of play, a bark, a run, a
turn, a 55 s autopilot round (6 shots), the pause card, an off-axis frame.
**Zero console errors in every pass.**

### The 10 worst problems found this round
1. **A bark blew the dog out to a flat salmon blob.** `barkLight` was a
   90-intensity point light 1.6 m above a 1 m animal - a bare bulb on the spine.
   The core verb made the player character look broken for a fifth of a second,
   every bark, for the whole game.
2. **A bark threw SIX ground rings, not two.** R20 "fixed" the debug-overlay look
   in `bark()` but `popWoof()` - which `bark()` calls first - still painted four
   additive ribbons out to 17.5 m, and `updatePops` overwrote the opacity the
   caller set with a flat `0.95 * (1-k)`. Six painted arcs, one usually cropped
   by the frame edge.
3. **The camera had no subject.** It looked 5.9 m straight ahead of the dog, so
   any time the flock was off to one side the entire frame was empty grass with
   two little chevrons on the edge. This was the most common frame in the game.
4. **Camera lag read as input latency.** `camYaw` followed the dog at 6.5 rad/s
   while the dog itself snapped round instantly; the world kept swinging for half
   a second after every turn.
5. **The dog and the sheep occupied the same space.** A tired ewe's top speed
   drops to 1.6 m/s, so the dog ran straight THROUGH it - measured, sheep spent
   whole seconds inside the dog's barrel and at the gateway the two merged into
   one lump of wool and ink.
6. **Sheep interpenetrated each other.** A 3.5 m soft spring at force 14 let a
   heap at the gateway stack head to tail, inside each other's wool.
7. **The title screen was a bad first impression, twice over.** The orbit put the
   flock clipped by the right edge behind the card, and on the other half of the
   orbit parked the lens INSIDE a meadow tree (the outer tree band is not an
   occluder, so it never faded) - a canopy across the bottom of the frame.
8. **The default coat was a plastic crate.** `0xe8452f` saddle at full saturation
   in full sun was the single most saturated object on screen, on the player.
9. **The chain had no visible clock.** `comboT` decayed in 7 s and nothing on
   screen said so; the score loop had no tension and no reason to hurry.
10. **The crowd rig under-compensated.** +0.62 m of boom per head still let the
    flock swallow the dog at the gateway (R20's own screenshot shows the dog
    completely invisible under a wool heap).

### What changed
- **BARK LIGHT (1).** Intensity 90 -> 34, and the light is now parked 3.4 m up
  and 1.4 m BEHIND the animal, so it lights the ground the shout crosses instead
  of the dog's back. The coat stays black and white through a bark.
- **ONE SHOCKWAVE (2).** `popWoof` no longer draws rings at all (it keeps the
  WOOF caption, the dust collar, the cut-grass spray and the camera kick);
  `bark()` owns the two waves. Rings can now request a peak opacity
  (`p.op0`) with a slightly faster tail, so the waves are 0.46 / 0.34 hints
  instead of 0.95 ribbons.
- **THE FRAME HAS A SUBJECT (3, 10).** The chase rig now finds the animal being
  worked (or the gateway in the rally) and does three things with it: a small
  clamped lean of the look-at anchor toward it (max 0.78 m - W must stay "up the
  screen", so a big lean just throws the dog into a corner: measured at 4.8 m of
  lean the dog sat on the bottom edge), +1.6 m of boom and +1.0 m of height when
  it is far, and +3.2 m / +2.0 m when it is more than ~30 degrees off the
  heading. The crowd rig went from +0.62 to +1.05 m per head (+0.72 to +0.72...
  now 0.72 height per head).
- **CAMERA RESPONSE (4).** `camYaw` 6.5 -> 10.5 rad/s. Still has weight, no
  longer drags behind the input.
- **THE DOG IS A SOLID ANIMAL (5).** Every loose head inside 1.55 m of the dog is
  pushed out positionally and given a shove, so contact reads as contact.
- **PERSONAL SPACE (6).** Separation is now 4.1 m at force 20, and anything
  inside 1.9 m is also pushed apart positionally - two ewes can never share wool.
- **THE MENU SHOT (7).** The orbit is anchored on the one side of the flock that
  is guaranteed clear (the yard the pen sits in) with a slow sway, the flock is
  offset perpendicular to the VIEW so it lands beside the card in screen space
  instead of under it, and the occluder proximity fade went 3.2 -> 6.5 m so a
  canopy near the lens always dissolves.
- **COAT (8).** The default trial-dog red is now a working leather
  (`0xa8352c` / `0xd1553f`) instead of fire-engine orange.
- **CHAIN BAR (9).** A decaying gold bar under the score reads CHAIN WINDOW and
  fills the 7 s of the chain, labelled with what to do next.
- Verified: the 55 s autopilot round now pens **5 of 6** on round 1 (R20 managed
  3 of 6) with the last ewe standing at the dog's shoulder under the CALL.

### Still weak (honest list for round 22)
- **The last head still dies in a CORNER.** Round 1 ended 5/6 with one ewe pinned
  at (34,-29) against the fence, the dog on her back, the round timing out. The
  rally, the CALL and the go-around-the-dog rule all work in the open; none of
  them work when the fence is behind the sheep. This is now THE endgame bug.
- **The camera still cannot show a subject that is behind you.** The lean and the
  pull-back only help within ~30 degrees. A "flock is behind you" cue (a soft
  arc on the horizon, or a brief auto-swing when you stop moving) is missing.
- **The dog is still small and dark on screen at rest.** The resting rig is
  11.3 m / 9.3 m and the animal is a black shape with a red slab; it needs one
  more rim-light or a lighter underbelly to read at 20 m.
- **Bark waves still read as painted arcs** when they cross the frame edge. The
  opacity is right now; the GEOMETRY (a 7% thick annulus scaled to 17 m) is not.
- **Trees are still five species of green broccoli** and the mid-paddock ones are
  still there (R12 kept the middle clear, but the "young saplings" are 9 m slim
  firs and they still cap the top of the frame).
- **Night still reads as an overcast day** (R20 note, untouched).
- **The pause card still covers the dog**, and the win card's challenge chips can
  still light up on an empty round (R20 notes, untouched).
- **Stamina is almost never spent**: the autopilot never dropped below 84 in 55 s
  because it only sprints at distance. Sprint may be too cheap to matter.
