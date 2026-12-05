# golf — NOTES

## Iteration 13 (R09 — CAMERA, LEGIBILITY OF THE NEW HAZARDS, RUSH DEPTH)

Focus this round: fun + depth + "can I even see what I am playing".

### The 10 worst problems when I started this round
1. **The camera was a diorama camera.** Every hole is authored at pitch 0.46-0.52 but the play
   clamp crushed them all to 0.40, and the lane angle was 0.52-0.60 rad, so every hole sat on a
   shallow diagonal in the middle 45% of the frame. The ball was ~20 px: the thing you have to
   line up was too small to line up.
2. **The rift was invisible.** Hole 12's entire gimmick was a painted crack on an unbroken turf
   slab: from the play camera it was a faint brown stain. There was no silhouette at all.
3. **The jet vents were three hula-hoops in the sky.** Full vertical tori facing downwind, 1.5 m
   up. Nobody could tell what they were or how far the blast reached.
4. **The Earth was cropped off the top of the frame** the moment the camera looked down far
   enough to read the green (it was pinned to a fixed world elevation near the horizon).
5. **SHARD RUSH paid a flat +15 s for every hole.** The bank drained faster than it filled, so
   the run always died around hole 6 and holes 7-12 had literally never been seen in a rush.
6. **Rush gave you one number.** No rank, no breakdown of where the points came from, no board
   to beat — the weakest "reason to play again" in the game.
7. **A hole sink in rush mode showed no feedback**: a flat `+600` toast with no hole name.
8. **The rift's pit was 2.6 m deep**, i.e. deeper than the platform hull, so a black box hung
   out of the underside of the course into space (visible on hole 12).
9. **The vapour/chunk props were all at turf level**, so nothing about the rift had height and
   it could never silhouette against the regolith.
10. **The scorecard total par shows the par of played holes only**, which reads as a bug ("TOTAL
    PAR 2") on a fresh round.

### What changed
- **CAMERA REBUILD (the big one).** The pitch clamp now honours the authored pitch (0.30-0.56
  instead of a hard 0.40 cap), the lane angle is multiplied by 1.55 so you look DOWN the fairway
  instead of across it, the ball+pin analytic fit margin went 0.70 -> 0.62, the whole-course
  floor 0.46 -> 0.30 and the distance cap 13.0 -> 11.2 m, and the travel dolly-in was cut.
  Net: the ball is roughly 60% larger on screen, the pin end is always in shot, and the green
  fills the frame instead of floating in regolith. Verified on holes 1, 4, 10, 12.
- **EARTH IS NOW ANCHORED IN SCREEN SPACE.** It is 400 m away, i.e. effectively at infinity, so
  `anchorEarthSky()` re-solves its world position each frame from a fixed NDC spot
  (-0.30, 0.74). It behaves like a real sky object: it swings with camera rotation, never slides
  across the fairway, and is never cropped by the pitch clamp. It also clears the HUD chip.
- **THE RIFT IS REAL GEOMETRY NOW.** A black throat slightly ABOVE the turf plane, four lit inner
  walls so you see a shaft, a neon lip on all four edges, two raised kerb stones (0.11 m — tall
  enough to silhouette, too low to look like the ball rolled through one), four crossed vapour
  columns standing up out of the gap (the only part with height, so it reads at any distance),
  and the turf chunks moved onto the kerb. Pit depth cut to 1.15 m so nothing pokes under the hull.
- **VENT BLAST READS AS GROUND WIND.** The travelling rings are now baked FLAT arcs
  (torus arc rotated to lie in the XZ plane, centred on downwind, squashed 0.6 downwind) that
  slide away from the grate along the turf. No more floating hoops.
- **SHARD RUSH HAS A CLOCK ECONOMY.** `rushSinkTime(hole, net)` = 11 s + 0.85 s per hole index
  (the ramp) + 2.5 s per stroke under par+1, so a clean late-hole birdie banks 20+ s and a good
  round can now actually reach hole 12. Sinking also pays +40 pts per hole index and shows
  "HOLE n BANKED · +pts · +Xs" instead of nothing.
- **RUSH RANKS + A LOCAL TOP-5 BOARD.** CADET / SURVEYOR / RUNNER / LUNAR ACE / MOON LEGEND,
  stored in `moongolf-rushboard` (top 5 by score, holes included), rendered on the TIME UP card
  with the run's row highlighted, plus "CLOCK BANKED THIS RUN" and "NEXT RANK: X — n MORE PTS".
  The rank is also in the end-card subtitle.

### Still weak (honest — the next round starts here)
1. **The scorecard TOTAL row still sums the par of played holes only** (problem 10, unfixed —
   it is a one-line change I ran out of time for; it should either show the full-course par or
   label itself "PAR PLAYED").
2. **Every hole is still a single-level corridor.** No multi-level or multi-island hole exists;
   the launch pad and ferry are used as props, never as a way to change altitude. This is now the
   biggest content gap.
3. **The lower-left third of every frame is still empty regolith** (R07 item, third round
   running). Needs either denser scenery on the near side or a framing change I have not found.
4. **Pars for holes 6-12 are still unvalidated guesses**; no automated "can this hole be made in
   par" trace has ever been run, and the new camera makes long putts much easier, so pars may
   now be too stingy (three stars may be too easy on 1 and 4).
5. **No impact shock rings / decals.** Wall hits have sparks + dust + shake + hit-stop, but no
   ground decal, so hard hits do not feel like they mark the world.
6. **Sound is still ambient + SFX only**, and the rush clock beeps but nothing in the mix reacts
   to the score (no rising pitch on a shard sweep, no music sting on a new record).
7. **The rift kerbs have no collider** (deliberate: you are meant to fall in) but a determined
   player can see the ball visually clip the kerb stone on a shallow approach.
8. **Rush still cannot be started from a selected hole**, and the level-select grid does not show
   the rush best or rank.
9. **No ball-in-the-cup replay/ghost**: the best stroke per hole is saved but never raced.
10. **Hit-stop and shake were not retuned for the closer camera** — at 7 m the same 0.3 shake and
    0.06 s freeze read noticeably stronger than they did at 13 m.

## History (earlier rounds, summarised)

### Iteration 12 (R08) — new content
SHARD RUSH second mode (clock never stops, shards buy time); JET VENT, ROGUE POD drifter and
RIFT obstacles; holes 10-12 (par 43 total); moving-solid collision; two-digit `#holeN`.

### Iteration 11 (R07) — art direction
Grade pass (chromatic aberration, S-curve, grain, vignette); shards rebuilt as faceted crystals
with light shafts; arc-length-spaced aim beads; light masts; regolith crater relief; mow bands.

### Iteration 10 (R06) — controls and the first ten seconds
Honest REACHES readout, camera distance/pitch ceilings, contrasty aim beads, ball Fresnel rim.

### Iteration 9 (R05) — full playthrough polish
Compact HUD, bloom retune, regolith fog, camera floor, ball contact disc, shards became a -1
stroke mulligan, gear perks, round totals, adaptive quality.

### Iteration 8 (R04) — collectible goal + unlockable gear
Moon shards placed by platform search, pickup FX and persistence, sweep celebration, six ball
skins, basalt horizon rocks, sink beam.

### Iterations 7 and earlier (R01-R03) — first build
Frost, bounce pad, gravity well, sweeper, wormholes; nine holes; level select with stars/locks;
moon theme, windmill/loop/mover, audio and particles; lighting rig + bloom, analytic camera fit,
real shot preview; hit-stop / fov punch / squash; IBL, pastel turf, recessed cup, confetti.
