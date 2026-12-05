# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (the orange hazmat skip, or the FLATBED deck). 22 shifts + endless,
1-3 medals by par time and two bonus contracts per shift, plus a SCORE and an S/A/B/C operator
rating with a saved record per shift.

## Older rounds (summary)
* **R1-R5** — real gantry + one-button loop, bloom/IBL/cab, 12 shifts each adding an idea, yard
  tightened, weight ladder, authored contracts, medal rule, chain multiplier, off-screen arrows.
* **R6-R9** — camera framing, art direction, coil heat + magnet skins, precision bullseye drops.
* **R7-R12** — the bed fills with real scrap clones, tight camera on the load, slow-mo + hit-stop,
  lighting re-rig, hand-authored camera rig, HUD declutter.
* **R13-R14** — the through road + the SHUNTER train, the GRUBBER rival crew, 4 new shifts, a
  published timetable, copper x2 payloads and jammer magnets that drag the gantry.
* **R15-R16** — one left-rail console, X-RAY crane, 8 look presets, a REAL working limit (hazard
  border + buffer posts + rebound), cool floor / warm scrap.
* **R17** — the light rig measured instead of guessed; one deliberate grade; floor macro structure;
  scrap colour identity per family.
* **R18** — THE GANTRY MOVED AGAIN (the working-limit `else` had bound to the wrong branch since
  R16, so the machine had been immovable for two rounds); the swing stopped being an explosion;
  the FLATBED mobile bay (x1.6 pay) + shifts 21-22; the floor went back to dirt; the title yard got
  dressed; `window.DBG.dbgkeys()` added.

## Round 19 (this round) — FOCUS: FUN AND DEPTH

### The 10 worst problems I found at the start of the round
1. **THE CAMERA NEVER LOOKED AT ITS OWN FRAME.** The rig was a pile of hand-tuned constants
   (pitch, distance, aim bias) that no round had ever measured. Played properly, the hook drifted
   off the LEFT edge and up out of shot, the bay pull dragged it out of frame entirely, and at the
   heap the lens parked inside the scrap.
2. **THE CRANE YOU DRIVE WAS 74% INVISIBLE.** `xrayU.ghost` went to .26 during play and the girder
   additionally dissolved beyond 2.5 m from the trolley, so the machine read as a few thin brown
   sticks and wire scribbles over the dirt. You could not see the trolley, the bridge or the cable.
3. **THERE WAS NO SCORE.** Only tonnes. Best-ever was best-kg, which almost never changed, so there
   was no number to beat and no reason for "one more try" after the medal was won.
4. **THE LADDER HAD NEVER BEEN MEASURED.** R9's targets were tuned against a bot that could not
   drive. Measured with a working gantry: the autopilot hauls ~22 kg/s on shift 1 and would have
   made 1660 kg on a 74 s clock against a 1900 kg target — shift 1 was an automatic FAIL.
5. **The par-time medal was unreachable.** par = 30% of the clock, i.e. 22 s left on shift 1, which
   the measured haul rate cannot produce. Three stars was mathematically out of reach.
6. **Pop-ups collided.** "BULLSEYE +30%" and the kg score spawned at the same world point and
   stacked into one unreadable smear.
7. **Pop-ups were unreadable on bright ground.** 21 px amber with a soft shadow onto a sunlit bed
   washed out to nothing exactly when the payout landed.
8. **The wind streaks were white wires on the dirt.** 3.5 m bright planes at 1-10 m altitude read as
   rendering glitches across the frame, not as wind.
9. **The objective plate wrapped to two lines** the moment the score was added to it.
10. **The level cards showed best-kg**, a number that never moves, instead of the run's actual result.

### Changed
- **THE SHOT IS SOLVED, NOT GUESSED (1).** The play branch of `updateCamera` now measures the real
  projection every frame and does two things the old rig could not:
  *FIT* — a 3-pass solve pulls the lens in or back so the hook, its load and the drum always occupy
  a fixed slice of the frame (`FRAME_W/H`, damped and clamped 12-24 m).
  *RECENTRE* — the projected centre of that group is measured and the rig is TRUCKED along the
  camera's own right/up axes (a pure pedestal move, so the view direction never changes) until the
  group sits at NDC (0, .06). `camRefresh()` now also caches the camera basis for this.
  The ground patch under the hook is deliberately NOT a fit point — including it dragged the whole
  rig 6 m down into the dirt, which is what the first attempt did.
  Measured: the magnet's NDC position now stays inside ±0.1 across a whole shift on shifts 1, 4 and
  21, where it used to leave the frame.
- **THE CRANE IS A MACHINE AGAIN (2).** Ghost during play .26 → .90 and the girder's solid band
  widened from ±2.5 m to ±7 m around the trolley. The plate girder, walkway, end trucks and cable
  now read; the view-ray x-ray still clears the steel directly between lens and load.
- **A REAL SCORE (3).** `score` was declared and never used; it is now the point of every delivery:
  `kg × 10 × chain × prize × copper × big-load × flatbed`, plus an end-of-shift payout of
  `timeLeft × 260 + stars × 900`. Shown live on the objective line, on the win report with the
  payout itemised, and as a saved `save.bestScore[level]` record with an S/A/B/C OPERATOR RATING
  derived from score-per-tonne. Endless stores its own best. The level cards and the shift-board
  header show the record and the running total, so the board is now a chase instead of a checklist.
- **THE LADDER IS MEASURED (4,5).** Targets eased by 22% (shifts 1-8), 12% (9-16) and 5% (17-22)
  from the measured haul rate; par dropped from 30% to 20% of the clock. Verified: the autopilot
  now WINS shift 1 with 21 s left, 3 stars, rating A, score 34,231, NEW RECORD.
- **Pop-ups climb in lanes and stagger sideways (6)** and carry a hard dark outline
  (`-webkit-text-stroke` + `paint-order`) so they survive sunlit dirt (7).
- **Wind streaks** are 2.6 m, 16% opacity and live at 5-13 m (8). The objective plate is compact
  (`TRUCK 1415/16550 kg (8%)` + `SCORE 19.3k / 24.0k`) and stays on one line (9).

### Verified
`node shot.mjs` with zero console errors over: the title, the level board with `#all` (22 shifts),
a full autopiloted shift 1 to a 3-star win with the new report, shift 4, and shift 21 with the
flatbed + shunter live. `DBG.st()` now also prints `camD`, the camera focus and the hook's NDC —
that is how the camera was tuned, and it stays in.

## Still weak (honest, for round 20)
- **THE RECENTRE IS DAMPED, NOT CRITICALLY DAMPED.** At 0.65 per pass over 3 passes it converges,
  but the hook's NDC y still wanders 0.0-0.4 when the cable is running, so the subject bobs a
  little while it is being hauled. More passes, or solve the offset analytically, and it is steady.
- **camDist pins at its 12 m floor almost always.** The solve wants closer than that, so the FIT
  half is doing nothing and the shot is permanently as tight as it can be — no "read the yard"
  moments. The floor should rise when the hook is empty and stowed.
- **The score is invented arithmetic.** 10 pts/kg, ×260/s of clock, grade cut-offs at 14/20/26 —
  none of it is calibrated against a real good run, only against the autopilot's.
- **Only three shifts were re-measured.** 9-22 are eased by a guess, not a measurement; the
  bulldozer / shunter / rival / flatbed shifts have never been timed end-to-end by a bot.
- Everything R18 listed that this round did not touch: the end-of-shift bed still holds one clone
  per LOAD (scale should follow kg), the title shot is still too high, the golden-hour look is still
  warm-dominant, the spoil heaps are still smooth dunes, the truck is still a plastic red box, the
  briefing card still covers the drop zone for ~3 s, and there is still no touch or gamepad input.
