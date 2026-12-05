# golf — NOTES

## Iteration 17 (R14 — FUN & DEPTH: MOON POINTS, HOT STREAK, RANKS)

Focus: difficulty curve, variety, goals, rewards, juice, reasons to replay.

### The 10 worst problems at the start of this round (from 9 screenshots)
1. **The round-complete panel had no visible buttons.** 15 scorecard rows pushed
   PLAY AGAIN / SELECT HOLE / MAIN MENU below 720 px with no scrollbar in sight — the only way
   out of a finished round was blind scrolling. Same for the level-select BACK button.
2. **Par was the only goal.** One number per hole, no accumulation across the round, no reason
   hole 7 mattered more than hole 2, nothing to beat except a best stroke count. Zero pull for
   "one more round".
3. **Shards read as traffic cones / candle flames.** A 1.2 m stretched octahedron inside a 2.9 m
   opaque light cone: the collectible — the one mechanic the whole game is built on — was the
   ugliest object on every fairway.
4. **The regolith tiled.** One crater texture at repeat 7 over 460 m: the same ring marched
   across the whole frame in a grid. The largest area of every screenshot.
5. **The ball trail was a chain of white pills** (0.15 m additive spheres every 2 cm) that hung
   in the air after the ball stopped.
6. **The scorecard showed 15 rows of dashes** after a 5-hole round; the total labelled
   "15 HOLES" while summing 5.
7. **Moon dust puffs were 0.1 m near-white additive boxes** — at the gameplay camera distance
   they read as bright confetti chips scattered on the turf.
8. **The stroke limit had no moment.** MAX 5 was a static chip; you never felt the wall coming.
9. **Sound never reacted to how you played** (open since R12): the same blips for an ace and a
   bogey, no reward escalation.
10. **The level-select grid clipped its own last row** and the gear row fell off the card.

### What changed
- **MOON POINTS + HOT STREAK (new system, the round's core change).** Every finished hole banks
  points: ace 1500 / eagle 900 / birdie 550 / par 250 / bogey 110 / worse 45, plus 140 per shard,
  plus a 200 "clean hole" bonus for no falls. At-or-under-par holes build a STREAK; the multiplier
  ×1.00→×3.00 (0.25 a hole, capped at 8) applies to everything after it, and one bogey snaps it.
  HUD chip `MOON PTS` + a pinned **HOT STREAK** pill (multiplier, bar, pulses at 3+); floating
  `+1,700` / `STREAK ×3` text — dark chips projected 96 px BELOW the event so they rise through
  empty space instead of dying under the hole title; `resetRun()` on every entry point so a new
  round/rush/solo starts clean. Rush hides the pts chip so the clock stays the only currency.
- **RANKS AND A PERSISTENT BEST.** CADET → SURVEYOR → RUNNER → LUNAR ACE → MOON LEGEND, saved in
  `moongolf-pts`. The round card now opens with a gold rank card (points, NEW BEST, points to the
  next rank, best streak) above the table; the title screen chip shows best points + rank.
- **SOUND REACTS TO SCORE.** A streak of 2+ fires a 3-note arpeggio transposed by the streak
  (up to +12 semitones) with a gold spark burst; a broken streak gets a falling tone.
- **MODALS REBUILT.** `.card` is a flex column: title fixed, table/grid scrolls in its own area,
  buttons live in a sticky gradient footer. Level select keeps the gear row and BACK pinned and
  fades the grid's bottom edge so a clipped row reads as "scroll me". Round card lists only the
  holes played ("5 PLAYED" + "N UNPLAYED NOT SHOWN"); Tab still shows the whole course.
- **SHARDS ARE GEMS NOW.** Lathe-built 8-sided cut stone — culet, girdle, crown break, flat table
  — wide and squat, flat-shaded, brighter emissive/env; the light column is 0.26 opacity and 40%
  shorter so it anchors the gem instead of swallowing it.
- **REGOLITH HAS TWO SCALES.** A second crater/ridge layer (different size distribution, repeat
  2.6, rotated 0.63 rad so the seams never align) sits over the base at 0.62 opacity. The grid
  march is gone; the plain reads as thrown ground at two magnifications.
- **TRAIL IS A RIBBON.** 0.05 m beads, tapered, saturated instead of white, and they lerp toward
  white-gold with `trailHeat` (streak/4) — a hot run literally looks hotter.
- **STROKE-LIMIT TENSION.** On the second-to-last putt the MAX chip turns pink and reads LAST and
  a "LAST PUTT — SCORE 5 OR THE HOLE IS PICKED UP" warning fires once with a low tone.
- **DUST FIXED.** Puffs 0.1 → 0.07 m and cooler (#aebbdd family) so they read as regolith.

### Verified
Zero console errors on the menu, `#all`, `?rush`, `?aim`, `?sink`, `?win`, `#hole1/8`, the level
select, the scorecard, tee-off, drag-aim, a full putt and a hole-in-one. 12 screenshots.

### Still weak (honest — the next round starts here)
1. **The difficulty curve is still unmeasured.** Pars 2,3,3,3,4,3,4,4,4,4,4,5,4,5,5 were never
   validated by play; hole 1 is still a formality and nothing signals "this is the hard part".
   A per-hole difficulty rating on the level-select tile + tuned pars is the next job.
2. **The near regolith still has a faint repeat** in the mid-ground; a shader blend of two
   samples (or a third, finer layer) is the real fix.
3. **Camera composition per hole is still authored by hand and sometimes bad**: on holes 1, 2 and
   8 a third of the frame is empty void because the lane runs corner-to-corner. An auto-fit that
   frames ball+pin+obstacles would fix all of them at once.
4. **No hole overview on load.** The establishing pull is short and does not show the whole hole,
   so a new hole never gets its "oh, that's the problem" moment.
5. **The pink platform rim is still one flat slab** on the near side of every hole.
6. **Streak points are not shown in SHARD RUSH** (hidden to avoid two currencies) — rush could
   instead fold the streak into its own multiplier.
7. **Floating text is DOM, not world-space**, so it can land over the HUD on a deep camera.
8. **The Earth is still partly behind the HUD card** on wide holes and reads as a dark blue ball
   at the top of the frame.
9. **No per-hole best in the round card** — you cannot see "you beat your best here" mid-round.
10. **Shard placement is algorithmic**, so on tight lanes a gem can sit exactly on the only line
    to the cup; a min-distance-from-line constraint is wanted.

## Iteration 16 (R12 — ART DIRECTION / LIGHTING PASS)

Contrast rebuilt: exposure 1.14→0.98, hemi/bounce/rim cut, bloom re-tuned as highlight-only
(threshold 1.12), grade deepened, turf darkened to #6ed2a5, two procedural mountain rings on the
horizon, regolith rebuilt on a power-law crater distribution, Earth 1.7x, aim line rebuilt as
arc-length beads with a hairline contour, shards smaller and cooler, HUD turned into frosted glass.

## Iteration 15 (R11 — CAMERA + WORLD BRIGHTNESS)

Camera rewritten around the ball (`framingDist()` 5.2-8.0 m), pin chevron when the pin is off
frame, establishing pull 2.4 s→1.7 s; world relit from night to daylight.

## History (earlier rounds, summarised)

- **R10** — full playthrough polish: ghost comet, aim contrast, end-card loop closed, scorecard
  par fixed, level select fits, camera cap.
- **R09** — camera, hazard legibility, rush depth: authored pitch, lane angle x1.55, Earth
  anchored in screen space, real rift geometry, rush clock economy + ranks + top-5 board.
- **R08** — new content: SHARD RUSH mode, jet vent, rogue pod drifter, rifts, holes 10-12.
- **R07** — art direction: grade pass, faceted crystals, light masts, crater relief, mow bands.
- **R06** — controls and the first ten seconds: honest REACHES readout, camera ceilings.
- **R05** — compact HUD, bloom retune, contact disc, shards as a -1 mulligan, gear perks.
- **R04** — collectible goal, unlocks, six ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select with stars/locks, moon theme, windmill/loop/
  mover, audio, particles, lighting rig + bloom, hit-stop / fov punch / squash, IBL, recessed cup,
  confetti.
