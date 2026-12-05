# golf — NOTES

## Iteration 12 (R08 — NEW CONTENT: three new holes, three new obstacle types, a second mode)

Focus this round: real content, nothing old broken.

### The 10 worst problems I found when I started this round
1. **No second mode.** Since R05 the single biggest "why keep playing" gap — one mode only.
2. **Only nine holes and every one of them a corridor.** No new idea had arrived since R03.
3. **No moving *enemy*.** The windmill, sweeper and ferry are all static-track machinery;
   nothing on the course ever comes *at* you.
4. **No hazard the player can see and lose to** other than the void off the edge — falling
   off is invisible until it happens.
5. **`#hole10` did not work** (`/^hole\d$/`), so the harness could not reach past hole 9.
6. **Drifter rails were built outside the walls** on my first pass — the pods slid through
   the fairway wall and half way into space.
7. **The rift read as a pink smudge.** It was drawn with AdditiveBlending over pale mint
   turf, so the dark part of the texture added *nothing*: the hole in the green was
   literally unpaintable that way.
8. **The rift's crack texture was degenerate** — both jagged lips were drawn within ±0.16 h
   of the same centre line, so the filled polygon collapsed into a sliver.
9. **The jet blast was three giant hoops in the sky.** Rings of r·0.8 floating 1.5 m up and
   a 3.5 m tall plume read as hula-hoops and sky-billboards, not as ground equipment.
10. **Shard placement had no idea the new hazards existed** — it would have buried shards
    under a drifter rail or inside a crevasse.

### What changed (all of it new code; no old system was rewritten)
- **SHARD RUSH — a whole second mode.** The clock never stops, not even while you are
  lining up a putt. 70 s on the clock at the tee; a shard buys **+9 s / +250 pts** (a sweep
  adds +6 s / +400), the cup banks **+600 pts, +15 s** plus 120 pts and 2 s per stroke under
  par. Clock at zero = **TIME UP** game-over panel with score, shards, holes and best;
  sinking hole 12 = **COURSE CLEARED**. Best score in `moongolf-rush`, shown on the start
  screen and on the end card. A big top-centre clock panel (tabular numerals, drain bar,
  turns pink and pulses under 15 s, beeps every second under 10). Third start-screen button,
  mode note explaining both modes, `#rush` debug entry, and Restart re-runs the rush.
- **JET VENT** (new obstacle): a recessed slatted grate with a hot throat, a scrolling gas
  plume, shockwave rings that travel downwind and a chevron decal showing the reach of the
  blast. Inside the column the ball gets a steady downwind force (4.6 m/s², strongest at the
  grate). The **shot preview curves around it for free** because the preview runs `stepBall`.
- **ROGUE POD / DRIFTER** (new obstacle): an armoured sphere with a pink shell, a gold band
  and a beacon eye, sliding along a drawn rail with end stops. It is a *moving* solid —
  `collideSphere` now bounces the ball off the body's **own velocity**, so a pod sliding into
  your ball shoves it instead of eating it.
- **RIFT / CREVASSE** (new hazard): a torn gash across the green — a dark opaque crack with
  two glowing lips and hot strands, jagged turf chunks hanging over the edges, a sunk pit
  box and pink vapour. Roll in and you are **lost**: +2 strokes, sparks, shake, hit-stop,
  back to your last shot. All "ball is gone" handling now goes through one `lostBall()`.
- **Three new holes (12 total, par 43)**: **10 JET STREAM** (par 4, three grates on both
  walls blowing across the lane in opposite directions), **11 ROGUE PODS** (par 4, two pods
  patrolling the fairway at different speeds, plus ice and sand), **12 THE RIFT** (par 5, a
  crevasse across three quarters of the green with a ramp to jump it *or* a narrow safe
  lane on the right guarded by a sweeper).
- `clearCourse` resets the three new lists; shard placement refuses to put a shard over a
  rift, in a jet blast or under a drifter rail; `#holeN` accepts two digits.

### Still weak (honest — the next round starts here)
1. **The rift still reads as a dark stain, not a chasm**, from the default camera. It needs
   real geometry: cut the turf (two platform halves with a gap) instead of painting a crack,
   or a rim of raised kerb stones so the depth is silhouetted.
2. **The vent blast still reads as floating hoops** at a distance. The rings should be
   flattened arcs *on* the turf, and the grate itself is too dark to see as the source.
3. **The pods are chrome-grey** against a pastel course — they want the mint/pink palette
   and a brighter eye so they read as friendly-but-dangerous machinery.
4. **SHARD RUSH has no per-hole time table and no difficulty ramp**: 70 s for twelve holes
   is a guess, and the first run probably ends around hole 6. It needs play-testing and a
   time bonus for a birdie that scales with the hole.
5. **Rush mode has no leaderboard beyond the single best score**, and the scorecard/score
   panel does not show how the points were earned (shards vs. holes vs. time).
6. **Holes 10-12 are corridors again** — three straight lanes. The next content round should
   add at least one multi-level or multi-island hole using the new obstacles.
7. **No way to start SHARD RUSH from a selected hole**, and the level-select grid does not
   show the rush best.
8. **The regolith is still 200 m of nothing** in the lower left of every frame (R07 item,
   untouched).
9. **Pars for holes 6-12 are still guesses**; no validation pass has ever been run.
10. **No music**; ambient pad + SFX only.

## History (earlier rounds, summarised)

### Iteration 11 (R07) — art direction: lighting, materials, composition, HUD
A grade pass is now the last pass in the composer (lateral chromatic aberration, S-curve,
+12% saturation, corner falloff, animated grain); shards rebuilt as faceted crystals with a
fresnel shell, orbiting glints, a light shaft and a hex sigil decal (no more halo sprites);
aim beads are arc-length spaced so the preview reads as an even ribbon at every power;
lamp pylons replaced by light masts; regolith darkened with real crater relief and the
survey grid deleted; turf mow bands cut; Earth brightened; HUD message chip and ghost label
moved clear of the course and the planet.

### Iteration 10 (R06) — controls, camera and the first ten seconds
Honest REACHES readout, camera distance/pitch ceilings so the sky never leaves the frame,
contrasty aim beads, power panel off the hint chip, instant grab feedback, ball Fresnel rim,
Earth anchored to the live camera yaw.

### Iteration 9 (R05) — full playthrough polish
Compact HUD chip, bloom retune, regolith fog, camera floor, ball contact disc + tracking
ring, shards became a −1 stroke mulligan (capped at one), gear perks, round totals, adaptive
quality.

### Iteration 8 (R04) — collectible goal + unlockable gear
Moon shards placed by a platform-tile search, pickup FX and persistence, sweep celebration,
six unlockable ball skins, basalt horizon rocks, Earth rebuilt, sink beam.

### Iterations 7 and earlier (R01-R03) — first build
Frost, bounce pad, gravity well, sweeper arm, wormholes; nine holes to start; level select
with best/stars/locks; moon theme, windmill/loop/mover, audio and particles; lighting rig +
bloom, sky/stars/Earth, analytic camera fit, real shot preview; hit-stop / fov punch /
squash; IBL, pastel turf, recessed cup, confetti; stroke budget and localStorage progress.
