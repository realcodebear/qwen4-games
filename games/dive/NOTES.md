# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x), BURN the jet pack for 2x points, grab gold coins to refill
the jet, ride updrafts, dodge crows / storms / whirlwinds, pop the chute, stick the bullseye on the
beacon pad. 10 drops + endless SKY RUN, 1-3 stars + S/A/B/C rank, 4 suits, endless top-3 leaderboard,
`#all` unlocks all.

## Round 7 — focus was art direction: lighting, materials, colour, composition

### The 10 worst things I saw (start screen, first 10 s, mid-fall, finale)

1. **EVERY OBJECT WAS BACKLIT.** The chase camera always sits at −z looking toward +z; the sun was
   at **+z**. So the ground, the trees, the turbines and the balloons all showed their shaded side.
   This is why six rounds of "the world looks flat and muddy" never went away — it was never the
   palette, it was the key light being on the wrong side of the lens.
2. **Fog was a white wall in the middle of the frame.** `far = 1050+1.15y`, `near = 10% of far`, so
   anything past ~400 m dissolved into one pale wash. Round 6 read "fog must bite" correctly and
   then over-did it: the entire mid-ground was grey-green soup and the sky/ground join was a seam.
3. **The ground was a green spreadsheet.** Axis-aligned rectangles, near-identical value, every crop
   stripe horizontal, 1 km texture tiles (so close-up the fields were 250 m slabs), and flat
   pale-blue ellipses for ponds that read as spilled paint.
4. **The gates were 18 m orange doughnuts.** Fat tube, five of them rendered at full strength, all
   of them stacked in the bottom of the frame; the next gate was not distinguishable from the pile.
5. **Four cream cones on the gate rim** read at 40 m as loose scraps of paper floating in the sky.
6. **The hot-air balloons were dark muddy eggs** — a real bug (see below) that made every palette
   round since round 1 pointless, because the colour never reached the screen.
7. **A 14 m additive halo around the character** (two rim sprites at .2/.1 opacity, 6 units wide on
   a 2.3-scaled kid) made a glowing BUBBLE around him. Round 6's "findability" fix over-shot.
8. **Zero depth cue between the kid and the ground.** With the fog wall gone (and before that, with
   everything fogged) there was no way to tell how high he was.
9. **The finale camera looked 45° straight down.** The most important eight seconds of every run
   were a top-down view of grass: no sky, no horizon, no pad in frame.
10. **Turbines were 78 m grey tubes with the rotor out of frame** — two of them stood next to the
    drop and read as chimneys. Plus HUD collisions (OFF-LINE chip on the ALTITUDE caption, bare
    "JET PACK" text unreadable over bright fields) and a combo chip parked exactly on the canopy.

### What I changed

- **Sun moved over the camera's shoulder** (`-110,+300,-120`), cloud shader `sunDir` matched,
  hemisphere light re-tuned (`.82`, lighter ground bounce). Everything is lit from the side we see.
  **This one change is 60% of the round's improvement.**
- **Fog: `far = 3000+1.9y`, `near = 52% of far`.** Only the last stretch before the horizon hazes.
  Sky shader got a wide soft horizon haze band (`pow(1-h*3.4, 2.6)`) so the join is a gradient.
- **Ground texture rewritten.** Value-ranged palette (deep woodland → pasture → straw → ploughed
  soil), 135 ROTATED rounded fields with furrows that follow each field's own angle, hedgerow TREE
  CLUMPS instead of a 5 px line, canopy-textured woodland blocks, pale farm tracks, a river with a
  sandy bank + deep water + current, 3 dark low-contrast ponds. `repeat 9 → 14`, anisotropy 16.
- **Far hills rebuilt with vertex colours** (horizon colour at the base, ridge tint at the crest)
  and lowered to 60-190 m at 1.7-3.6 km. Round 7's first attempt made them 470 m tall — a white
  paper wall across the top of the frame. Now they are three layers of real aerial perspective.
- **Gates**: radius 9.0/8.3/7.7/7.2/6.8 → **7.6/7.2/6.9/6.6/6.3**, tube .115 → .075, a cyan inner
  lip, no nubs, only **four** exist and gates 3-4 are at 45% opacity. The column now recedes.
- **BALLOON BUG FIXED**: the lathe profile was ordered bottom→top, which winds the faces
  inside-out — the envelope rendered as a dark muddy egg whatever colour it was given. Profile is
  now top→bottom AND onion-shaped (narrow mouth, full shoulders) instead of an egg that is wider
  at the bottom. Scale 2.1-3.4 → 5.2-8.6, basket is bigger and hangs lower, light gore palette.
  They finally read as balloons.
- **Player**: two tight offset warm/cyan rim sprites instead of one giant bubble; **plus a contact
  shadow on the grass** that shrinks and fades with altitude — the single best depth cue in the game.
- **Shadow rig fixed**: the box was ±110 m, which clipped out the shadow of a player 260 m up, so
  the one shadow that mattered never rendered. Now ±175, and **gate hoops no longer cast** (they
  were painting black ellipse outlines on the grass 150 m from anything).
- **Finale rig**: 45°-down → shallow again, and it aims 34% of the way toward the PAD, so the
  landing site is in frame during the whole descent.
- **Turbines**: 34-50 m, white, with a nacelle and a visible hub, pushed out to 420-980 m.
- **HUD**: chips share one instrument language (navy border, coral rule under the label, soft
  drop); OFF-LINE chip no longer collides with ALTITUDE; JET PACK and ALTITUDE captions are real
  pills; combo moved from top-centre (on the canopy) to bottom-centre; hint is a proper dark pill.
- Near-path cloud puffs: 22 → 10, pushed to 125-210 m and clamped above 150 m so they stop reading
  as smoke on the fields.

### Still weak (start the next round here)

- **The gate pile at the bottom of the frame still overlaps.** Four gates at ~19 m apart with a
  15 m diameter still touch when seen at a shallow angle from 29 m behind. The real fix is a
  bigger vertical gap (fewer gates, or a taller column) — I did not dare, it changes difficulty.
- **The popped gate is still a pale ring** for ~0.16 s. Better (it snaps now) but a mint FLASH +
  shards would read better than a shrinking ring.
- **I never proved 60 fps.** The ground texture is now much heavier (135 fields + 34 woods + tree
  clumps) and shadows doubled their box. Needs a frame-time readout, which still does not exist.
- **The finale is still mostly ground.** The rig is shallower and aims at the pad, but at 200 m off
  the pad the frame is grass. A "pad is off to the left" arrow, or a lower pad-fade-in distance,
  would fix it.
- **Coins were never collected in any test run.** The jet economy is still unproven. Third round.
- **No music bed**, no tension audio outside the endless countdown. Third round running.
- **Whirlwind is still the weakest hazard** (a cone with orbiting cubes; suction invisible until
  you are inside). Notes have said this four rounds.
- **Levels 1-3 are a pushover** and the scoring is silly (30 k on a normal drop vs a 7 k SKY RUN
  3-star target). Untouched this round.
- **The start screen backdrop is now much better but the card is still a plain cream rectangle**
  with no illustration of the game.
- **Touch steering untested**; `window.__dbg()` is still in the file — keep it.

Old rounds, still true: shockwaves are camera-facing rings; stars are ring-% only on normal drops;
gusts only bite inside their visible tube (good); the camera rig must stay a shallow look-down; the
menu backdrop is a low orbit looking up the column and must not go back to looking down; do not
re-enable the speed streaks without a genuinely new idea; the OFF-LINE warning must stay driven by
the aim point (not raw velocity) and must not fire before the 1.6 s grace.
