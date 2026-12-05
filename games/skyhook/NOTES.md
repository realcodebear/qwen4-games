# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES, collapse VOID WELLS, skate the ICE RUNWAYS for
score, and survive skies that change the RULES. WASD move, SPACE jump, Q/E turn camera, P pause.
**15 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.
Test hashes: `#all` unlocks every sky, `#lose` drops the clock so the fail panel can be shot.

## Round history (compressed)
- **R0-R5**: 6 levels -> pendulum rope -> star saves / level select / skins -> art pass -> pads,
  wisps, updrafts, drifting isles, ENDLESS mode; camera rewrite, score/flow, web-audio music,
  landing prediction, the correct PERFECT rule (bottom of the swing).
- **R6-R8**: generated 9-14-isle S-curved courses; sky shader + shader sun; SKY GATES, STORM MINES.
- **R9-R10**: perf (~800 -> ~60 draw calls), SKY FLOW meter, gate pillars + edge arrow, mine
  telegraph, 3 named challenges per sky; far-isle "mesa" rewrite, glow tune-down, HUD declutter.
- **R11**: the hooked-camera rewrite, the crumble NaN, the sky-rescue reel-in, the establishing
  shot, the clock retune, HUD layout.
- **R12**: art direction — sky shader rewrite, lighting contrast, player ink outline, grade pass.
- **R13**: VOID WELLS, ICE SHELVES, the first four RULE MUTATORS (gale / short rope / heavy /
  no glide), 3 new skies, endless rule escalation, shock rings and cloud sea tuned down.
- **R14**: cloud deck rewrite, THE SKY LINE (route drawn ring to ring), wells as puzzle+goal+
  sound, ICE RUNWAYS + SKATE, 3 more mutators (7 of 15 skies now change a rule), the clock bites.

## R15 — FULL PLAYTHROUGH POLISH: THE FRAME STOPS FIGHTING THE PLAYER
### The 10 worst things I saw (shot.mjs, 20 shots: start, select, skies 1/7/10/13/14/15,
### endless, WIN panel, LOSE panel, R-restart)
1. **THE BEACON BEAM BLINDED YOU WHEN YOU ARRIVED.** A 10 m wide additive DoubleSide cylinder
   at 0.52 alpha, plus bloom: within 25 m of the goal it was an opaque white wall straight down
   the middle of the frame, hiding the beacon it was meant to mark. Sky 10's last shot was 70 %
   white void with no isles in it at all.
2. **A SKY GATE READ AS A PASTED-ON UI PANEL.** Curtain peaked at alpha 0.60 additive over a 0.22
   glow sprite and a bloom pass, so at 60 m a gate was a flat WHITE RECTANGLE with a hard border.
3. **THE CLOUD SEA WAS STILL A WHITE BLANKET.** 46 sprites, 90-220 m wide, opacity .18, only 22 m
   under the course, coloured 0.62-1.2x a bright sky colour: the bottom 70 % of the frame was one
   white sheet and the isles dissolved into it.
4. **NOTHING IN THE GAME HAD A DARK ANCHOR.** Five lights all over 0.5 plus exposure 1.04 clipped
   every lit surface to pastel; the R12 grade could not rescue a frame with no shadows in it.
   Isles, player and rock all came out the same clay tone.
5. **THE SKY LINE WAS INVISIBLE IN MOTION.** One pixel of LineSegments — and its dash beat
   (`fract(vT*3.0)`) ran 3 cycles over the WHOLE course, so the beat period was longer than a gap
   and roughly two thirds of the route was simply never drawn.
6. **LEVELS WERE 9-15 SECONDS LONG.** Nine isles at a 24 m gap is a 215 m crossing; the swing
   covers 20 m/s. Sky 1 ended in 9.6 s, sky 10 in 15.3 s. The second idea in a sky never landed.
7. **THE CLOCK WAS STILL NOT A FAIL CONDITION.** par*3.1+18 gave sky 1 a 96 s budget for a run the
   bot finished in 9.6 s — ten times the run time. R14 "tightened by 15 %" and changed nothing.
8. **THE HUD WAS FOUR GREY SLABS AND A MISALIGNED LABEL.** "CROSSING" at 10 px / 1.8 px tracking
   did not fit its 58 px box and ran into the bar; the right column stacked score, orbs, gates,
   PAR and SKY FLOW; PAR (a property of the clock) sat far away from the clock.
9. **THE SKY SELECT DID NOT FIT A 720 px WINDOW.** The BACK button — the only keyboard way out —
   sat half off the bottom edge.
10. **THE START SCREEN WAS A WALL OF TEXT.** Three lines of 14 px cyan run-on prose with every
    feature crammed in; nothing was scannable, and the overlay was dark enough to kill the vista
    behind it.

### R15 — what I changed
- **BEAM + GATE ARE LANDMARKS, NOT FLOODLIGHTS.** The beacon beam is half the radius (1.15-2.5 m),
  a third of the alpha, a sharper fresnel and a `smoothstep(3,16,dist-to-camera)` thin-out, so it
  reads as a shaft of light from across the course and never walls off the goal. The gate curtain
  peaks at 0.31 instead of 0.60, its glow sprite is 0.10 instead of 0.22, and the sky pillar is
  0.15: gates now read as cyan frames with a lintel, which is what makes them gates.
- **CLOUD SEA IS A FLOOR, NOT A WALL.** 26 sprites instead of 46, 48-98 m lower, opacity .11, and
  the colour is now 0.6x the cold sky instead of 1.2x the horizon. The bottom of the frame is open
  dark air again, the isles silhouette against it, and every sky keeps its own palette.
- **LIGHT RIG CUT ~30 %.** Key 3.6->2.95, fill .62->.38, rim .46->.30, back .82->.52, hemi
  .36->.26, exposure 1.04->0.94, grade saturation 1.22->1.34 and the vignette back to .95. Isles
  now have a lit top, a shaded side and a dark keel; the player is readable mid-swing.
- **THE SKY LINE IS A BEAD ROUTE.** Same pooled typed buffer (no per-frame allocation), drawn as
  size-attenuated round Points with a core+halo, a per-gap dash phase (`vT*uN*1.6`) so there is a
  bead every ~2 m, and a new `aD` attribute that drops anything behind the player to 12 % alpha.
  The crossing is now a lit breadcrumb trail you can follow in motion.
- **COURSES ARE ~30 % LONGER.** +2 isles on the early skies, +1 on the late ones, +3 m of gap
  everywhere. Sky 1 went 9 isles / 8 orbs / 218 m to 11 / 10 / 297 m; sky 15 is 19 orbs. Par is
  derived from course length, so par, the star rule and the clock all move together.
- **THE CLOCK BITES FOR REAL.** Budget is `par * (2.3 | 2.05 | 1.85) + 16` instead of
  `par * (3.1 | 2.7 | 2.35) + 18`. Sky 1 is 90 s for a 19 s optimal run and a 32 s par; a
  beginner who falls four times (-2 to -6 s each) is under real pressure in the last 20 s.
- **HUD REBUILT.** The bar labels own a fixed 92 px gutter (CROSSING fits), PAR moved under the
  clock in the centre column where it belongs, and orbs + gates share one row: the right column
  went from five slabs to three.
- **SKY SELECT FITS 720.** Cards, suits and the BACK button are 12-18 % smaller; the whole screen
  is on one page with no scrolling and the exit button is always on screen.
- **START SCREEN REWRITTEN.** One bright one-line HOW TO PLAY, a row of key caps (WASD / SPACE /
  Q E / P / R), five feature chips, and a lighter overlay so the course behind it reads.
- **THE GATE POINTER STOPPED PRINTING ON THE PLAYER.** It only shows for gates you cannot see
  (off screen or behind); a gate in frame is its own signpost.

## Verified with shot.mjs (zero console errors in every run)
Start · sky select (#all, fits 720) · sky 1 launch + mid-flight + WIN + R-restart · sky 7 DOUBLE ·
sky 10 SLICK · sky 13 VOID GARDEN · sky 15 LAST LIGHT (gale rain, wells, gates) · ENDLESS ·
LOSE panel (#lose) · ESC out of play.

## Still weak (honest — R16 starts here)
- **THE WORLD STILL READS SMALL.** Isles are still 40-90 px and the course is a thin diagonal of
  specks across a mostly empty frame. R15 made them contrast, not bigger. The next step is real
  geometry: isle radius x1.4 on the mid-course isles and a 2.2 m ring torus, checked against the
  swing arc so the camera never clips a cap.
- **THE COMPOSITION IS OFF-CENTRE.** The course runs up the right third and the left half of every
  frame is empty cloud. The camera bearing should bias toward the empty side, or the course should
  S-curve through the middle of the frame instead of drifting to one edge.
- **THE HUD STILL COLLIDES WITH THE COURSE.** Rings and the beacon beam pass under the timer/PAR
  chips at the top centre; a HUD-free "aim corridor" or chips that fade when a ring is behind them.
- **3 STARS IS STILL THE FIRST-TIME OUTCOME** for anyone who does not fall. The challenges are
  met on autopilot every run, so the "one more try" hook is the score, not the stars. A 4th
  challenge (no wasted swings / N perfects in a row) would make replay real.
- **THE CLOUD DECK HAS A HARD HORIZON LINE.** `smoothstep(0.0,-0.012,y)` is a near-instant
  transition, so there is a perfectly straight edge across the whole width on every sky.
- **UPDRAFT COLUMNS WASH THE FRAME** when the camera is inside one — same class of bug as the
  beacon beam, not yet fixed (no proximity fade).
- **No touch controls**; aim assist is mouse-only.
- **THE AUTOPILOT NEVER TOUCHES A WELL, A RUNWAY OR A SLICK ISLE**, so it proves the courses are
  beatable but never proves the R13/R14 content is fun.
- **Sound is still thin**: no skate sound, no GALE wind that reacts to the mutator, no
  well/gate combo stinger.
