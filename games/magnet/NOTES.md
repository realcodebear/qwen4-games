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
  R16); the FLATBED mobile bay (x1.6 pay) + shifts 21-22; the floor back to dirt; `window.DBG`.
* **R19** — THE SHOT SOLVED: a measured FIT + RECENTRE rig (the hook now stays inside +-0.1 NDC),
  the crane un-ghosted (.26 -> .90), a REAL SCORE with an operator rating and saved records, the
  medal ladder re-measured against a working gantry, pop-up lanes + hard outlines.

## Round 20 (this round) — FOCUS: FULL PLAYTHROUGH POLISH

### The 10 worst problems I saw (from 16 screenshots: title, board, brief, drop, haul, payout,
### pause, win, fail, shifts 1/13/21, and three fps probes)
1. **THE LENS WAS 12 m FROM THE HOOK AND PINNED THERE.** The FIT solve wanted closer than its own
   floor, so `camDist` sat on 12.0 in every single frame of every shift. The magnet filled a third
   of the frame, the load tag ran off the top, and the foreground was a wall of scrap the camera was
   practically inside (shift 13 was literally shot from inside a heap).
2. **THE SUBJECT SLICE WAS WRONG.** `FRAME_W/H = 1.30 x 1.20` of a 2.0-wide NDC frame means the
   hook was ALLOWED to own two thirds of the screen. That is why the floor never moved.
3. **THE CRANE STILL DID NOT READ WHILE PLAYING.** Only in the wide shot do you see the bridge,
   walkway and trolley; during a haul the machine was a cable and a floating disc.
4. **THE HORIZON WAS AT THE TOP EDGE.** 19-degree pitch: every frame was a sheet of brown dirt with
   blurry heap blobs across the top and no sky, no sun, no silhouette.
5. **A DEAD BAND OF EMPTY DIRT.** Fog started at 135 m — far outside the yard — so everything
   between the fence and the horizon was one flat, detail-free brown plane filling the top 40 %.
6. **THE PAYOFF SHOT LOST ITS SUBJECT.** The win/lose cinematic stood 24 m back and framed a wall of
   empty dirt in the bottom-left with the loaded bed small in the corner; the report panel sat on
   nothing.
7. **THE LOAD TAG WAS UNCLAMPED.** It projected straight onto the timer plate or off the top edge
   whenever the hook ran high — the one piece of information you need while hauling.
8. **NO WIDE SHOTS AT ALL.** With the distance pinned there was never a "read the yard, plan the
   route" moment; the game was one tight framing for 90 seconds.
9. **THE MID-GROUND WAS EMPTY.** Outside the fence there were 8 husks and a ring of tyres, nothing
   else — no containers, no silhouette to break the horizon, so the yard read as an island.
10. **Zero console errors was luck, not a check** — a mid-round edit swallowed two closing braces
   inside a `//` comment and the page died with `Unexpected end of input`; only a re-shoot caught it.

### Changed
- **THE SHOT IS BACKED OFF AND UNPINNED (1,2,8).** The subject slice is now `1.62 x 1.42` (the hook
  + load + tag own about half the frame width) and the distance solve runs **17-27 m** instead of
  12-24. Measured over shifts 1, 13 and 21: `camD` now rides 17-20 m and the hook's NDC stays inside
  +-0.06 x / +-0.21 y — steadier than R19 *and* the yard is legible around it.
- **A REAL WIDE SHOT (8).** New `camWide` term: when the hook is stowed, empty and the gantry has
  stopped, the frame eases out (+1.5 NDC of width) so you can read the yard; it snaps back the
  instant the magnet goes down. This is the shot the level briefing now lands on.
- **THE LENS HAS PITCH AGAIN (4).** `CAM_DIR_EMPTY` .40 -> .41 and `CAM_DIR_LOAD` .33 -> .36 with the
  subject slice widened: sky, silos and the ridge ring are back in frame while the load is still seen
  side-on. (A steeper .50 was tried first — it put MORE dirt in frame and was reverted.)
- **THE DEAD BAND IS GONE (5,9).** Fog starts at 62 m (34 m on the dusty looks) instead of 135, so
  the outer ground dissolves into haze. Two instanced debris fields (110 flattened lumps + 66 tilted
  steel slabs) plus 7 shipping containers and a derelict tipper trailer now fill the 20-90 m ring.
  All of it is placed by a **hard yard exclusion** (`|x|<28 && |z|<19`) after the first pass
  scattered bright slabs across the play area; albedo is darker and cooler than the yard so the low
  key cannot make distance the brightest thing in frame.
- **THE PAYOFF SHOT IS A SHOT (6).** Low, close three-quarter (r 15.5, y 4.6) that TRACKS the truck
  as it pulls away, with the focus pushed 4.6 m to the right of the bed so the truck owns the left
  half and the report panel owns clean space.
- **THE LOAD TAG IS CLAMPED (7)** into a box that clears every HUD plate (150 px sides, 150 top,
  190 bottom).
- **Verified**: zero console errors across title, level board with `#all`, shift 1 brief/haul/win,
  shift 13, shift 21 (flatbed + wind + rival live), pause, and fail. 60.3 fps measured twice (menu
  and mid-shift 13) with the extra instanced fields in place.

### Still weak (honest, for round 21)
- **THE TRUCK IS STILL A PLASTIC RED BOX.** It is the goal object and it is on screen in every
  frame: the cab is a rounded box with a chrome slab for a grille. It wants a real hood/sleeper
  silhouette, painted wear, mud flaps and a lit interior.
- **THE BED FILLS WITH ONE CLONE PER LOAD** at a fixed scale, so 15 loads of 110 kg and 15 of 30 kg
  look identical; scale and pile height should follow kg.
- **THE DEBRIS FIELDS ARE SMOOTH POTATOES.** Up close (shift 21 puts the lens near them) they read
  as brown rocks, not crushed metal. They need facet/edge detail or a second smaller instance layer.
- **THE MACHINERY STILL DROPS OUT OF FRAME DURING A HAUL.** The wide shot fixed planning, but once
  the cable is running the bridge is a strip at the top edge; fitting the trolley (not just the hook)
  is the remaining half of the camera problem.
- **THE RECENTRE IS STILL DAMPED, NOT CRITICALLY DAMPED** (R19 note, unchanged): 3 passes at .65, so
  the hook's NDC y wanders ~0.2 while the winch runs.
- **The score is still invented arithmetic** (10 pts/kg, x260/s, grade cuts at 14/20/26) — calibrated
  against the autopilot only, never against a human run.
- **Only shifts 1, 13 and 21 were looked at this round.** 2-12, 14-20, 22 are unverified end-to-end,
  and the bulldozer / shunter / rival beats have never been timed by a bot.
- Everything older that no round has touched: the briefing card still covers the bottom centre for
  2.6 s, the golden-hour look is still warm-dominant, the spoil heaps are still smooth dunes, and
  there is still no touch or gamepad input.
