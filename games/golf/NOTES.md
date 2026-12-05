# golf — NOTES

## Iteration 30 (R26 — bugs, controls, camera and game feel)

Brief: make it responsive and satisfying in the first ten seconds; fix anything janky. I played it
properly (22 frames: menu, tee-off, drag-aim, a real mouse putt, the roll, holes 1/4/10/13/16/21,
the sink, the scorecard, the level grid, Shard Rush, the round card, Q/E orbit, R, Tab, Esc, M).

### The 10 worst problems at the start of this round
1. **Near-black navy "paper scraps" all over the plain.** Every single frame had 5-10 dark angular
   shapes lying on bright regolith at 86-206 m. They read as holes in the ground / a rendering
   bug — the single most artifact-looking thing in the game.
2. **The title-screen Earth was a grey-olive disc** while the in-game one was a blue marble
   (open since R24). Biggest piece of art on the first screen, and it did not pay.
3. **The level-select grid sliced holes 19-21 in half.** 21 holes in 6 columns = 4 rows; the
   fourth row was cut by the gear strip and the scroll fade made it look broken.
4. **Modals stacked.** openScorecard() closed the level grid but nothing else did: the scorecard
   sat on top of SELECT HOLE, and Shard Rush started its clock *behind* the round card.
5. **A hole could load with a modal still up** (number keys after opening the grid) so `paused`
   stayed true and the game rendered but ate every input.
6. **No speed feedback at all** (open since R23). A 13 m/s putt and a 3 m/s tap-out looked
   identically slow; the trail was the only cue and it is 40 px at the play camera.
7. **The bunkers were flat beige stickers** — one alpha-faded plane, no edge, no depth (open since
   R22). They read as paint on the green, not as traps.
8. **The "your turn" pop ring grew to 3.5 m** — a 300 px white halo that swallowed the ball and
   the line you were reading, exactly when you needed to read it.
9. **Hole 21 still had no subject** — pin a 12 px flag at the top edge, ball at the bottom edge,
   six mechanics at one scale, everything one washed mint value.
10. **The roll still has no dust at play distance**, and the mid-ground now reads as an empty pale
    sheet where the rocks used to be.

### What changed
- **THE HORIZON ROCKS ARE LIT STONE NOW (problem 1).** A *second* rockMat — declared inside the
  island builder at 0x5c5772 with envMapIntensity 0.4 — was never touched by R17 or R25, so 34
  clusters of flat-shaded boulders stayed near-black on a plain that is now ~0xdad8e6. They are
  0xa9a6bd with env 0.85, fog and a small emissive floor. Aerial perspective is the real answer:
  distant stone on a lit plain is *lighter* than near stone. Found by hiding every InstancedMesh
  and watching the dark shapes stay — they were never mid-ground geometry at all.
- **THE EARTH IS CLEAR OF THE SCRIM (problem 2).** The planet is anchored to the live camera basis
  every frame at NDC x = -0.19 — exactly where the #start 100deg gradient is still
  rgba(6,5,20,.58). On the menu it now slides right to +0.30 (screen x ~62 %, scrim under 12 %)
  and the gradient falls off sooner (.86 at 24 %, .50 at 40 %, .10 at 54 %, 0 at 68 %). Same blue
  marble on both screens; the first screen finally pays.
- **ONE PANEL AT A TIME, FROM BOTH SIDES (problems 4, 5).** New closeAllModals(), called by
  openLevels(), openScorecard(), loadHole() and startRush(). Verified: scorecard then grid then
  hole 4 leaves paused:false, and Shard Rush from the round card runs with no panel over it.
- **SELECT HOLE IS 7 x 3 (problem 3).** Seven columns is exactly three rows for 21 holes: the
  whole course fits above the fold, nothing clipped, no scrollbar to discover.
- **SPEED STREAKS (problem 6).** New uSpeed uniform on the grade pass: 64 hashed angular sectors,
  thin inward-travelling dashes confined to the outer band, plus a 9 % edge pull-in. Driven by real
  ball speed (ramps 4-12 m/s, eases out over ~0.25 s). The first attempt was a soft wide wedge that
  read as a lens flare; thin + sharp + outer-only reads as motion.
- **BUNKERS HAVE VOLUME (problem 7).** A squashed sand-coloured torus berm around a sunk sand
  disc, an inner shadow ring where sand meets lip, and the old additive rim light kept at 0.15 as
  a highlight. They now read as depressions in the green from every angle.
- **THE READY POP IS 2.5 m, NOT 3.5 m (problem 8)** at 0.26 alpha.

### Still weak (honest — the next round starts here)
1. **Hole 21 was not touched** (problem 9). Still visual noise, still a 12 px pin at the top edge.
   It needs a rebuild: fewer mechanics, a bigger pin beacon, value separation between the far and
   near green.
2. **The roll dust is still invisible at the play camera** (problem 10). The R24 spray is coded but
   the chips are too small; it needs real puffs (0.4-0.8 m soft sprites) or removing.
3. **The mid-ground is now too pale.** Fixing the black rocks swung the other way — at 20-60 m the
   boulders nearly vanish into the plain, so the annulus is close to empty again. They need a
   *value* step from the regolith, not a colour change: slightly darker plus a stronger contact
   shadow, or a rim-light pass.
4. **Framing still leaves 25-40 % of the frame as empty regolith** on holes 13/16/21 (and the
   bottom-left on hole 1). The fit is ball+flag at a 0.90 margin; the answer is a foreground anchor
   (a lit mast or a rock cluster inside the near wedge), not a tighter fit.
5. **Turf is still flat** (open since R22). The texture has mow bands and speckle but they mipmap
   away at the play camera.
6. **No new mechanic or hole this round** — content is still the 21 holes that landed by R23.
7. **Nobody has played a full 21-hole round end to end.** Every sink test still uses __M.sink();
   the stroke-cap pick-up path and the real end-of-round card are unverified since R23.
8. **"HOLE 1 - FIRST TOUCH" duplicates the HUD card** for the first 1.5 s of every hole.
9. **No daily seed, no modifiers, no fail state beyond the stroke cap.** "One more try" is still
   carried only by the personal best and the rush clock.
10. **The pylon light cones still have a visible silhouette** where they meet the turf (R25).

## Iteration 29 (R25 — full playthrough polish)
17 frames. Fixed: the world was still NIGHT after R24 (real daylight pass on regolith, boulders,
hull plating, hemi fill, fog, exposure); the scorecard showed 16 of 21 holes (rebuilt as two
columns); the camera went claustrophobic near the pin and the roll/aim branches disagreed on
distance; the HOT STREAK pill and the rush clock sat on top of the HUD card and the pip strip
(HUD height is now measured); "MEDAL 3 stars" before the first putt; the black ring on the ball;
pale bubble trail beads; grey locked gear and a ghost-text message fade.

## Iteration 28 (R24 — light, HUD, camera, juice, scorecard)
Exposure/fill lift, a full 21-row scorecard, a pin-following camera ceiling, stretched trail beads
and roll dust, BEST/MEDAL chips, menu chips 11 to 7.

## Iteration 27 (R23 — new content)
MAG RAILS, CRACKER BOULDERS, holes 19-21 (SHATTER POINT, MAG RAIL, SMASH AND RUN), the 7th ball
QUASAR CORE, map glyphs and legend entries. Course is 21 holes / par 84.

## History (earlier rounds, summarised)
- **R22** — art direction: mid-ground band, purple haze gone, pylons are lamps, messages docked left.
- **R21** — ball livery, turn ring, cup beacon, menu footer. **R20** — regolith void, sink
  celebration, one modal at a time. **R19** — live hole map, hazard briefing, visible gust lanes.
- **R18** — crumble bridges, holes 16-18. **R17** — Earth relit, regolith rebuilt, boulders to the
  skyline, power gauge. **R16** — bugs, camera, first ten seconds.
- **R15** — analytic framing, lane yaw, level select with difficulty. **R14** — moon points, hot
  streak, ranks, reactive sound. **R12** — lighting/art pass: exposure, bloom, mountain rings,
  craters, frosted HUD. **R11** — camera around the ball, world relit.
- **R10** — ghost comet, aim contrast, end-card loop, scorecard. **R09** — camera, hazard
  legibility, rush depth, rift geometry. **R08** — SHARD RUSH mode, jet vent, rogue pod drifter,
  rifts, holes 10-12. **R07** — grade pass, faceted crystals, light masts.
- **R06** — controls and the first ten seconds. **R05** — compact HUD, contact disc, shards as a
  mulligan, gear perks. **R04** — collectible goal, unlocks, ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio,
  particles, bloom, hit-stop, IBL, confetti.
