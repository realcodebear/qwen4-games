# golf — NOTES

## Iteration 18 (R15 — FULL PLAYTHROUGH POLISH: THE CAMERA WAS THE GAME'S PROBLEM)

Focus: start screen -> play -> win/lose -> restart, zero console errors, steady 60 fps,
every rough edge. 14 screenshots over holes 1/2/4/8/9, aiming, rolling, the hole card,
the round card, the level select, rush and `?all`.

### The 10 worst problems at the start of this round
1. **The camera could not show you the hole you were playing.** `framingDist()` was hard-capped
   at 8.0 m while the lanes are 10-13 m, so on holes 1, 2, 4 and 9 the pin, the landing green and
   the loop were simply OFF SCREEN. Hole 4's whole centrepiece (the loop) was cropped at the top.
2. **The lane ran corner-to-corner.** `laneYaw(pitch, angle * 1.55)` put the lane at 40 deg on
   screen; a 4 x 12 m lane then projects to an almost SQUARE box, so fitting it in 16:9 left
   40 % of the frame as empty regolith on BOTH sides. R09 had tried to fix this and R14's
   multiplier had silently undone it.
3. **The ball sat at 91 % down the frame**, half of it under the hint bar, on every hole.
4. **The power readout was bottom-centre** — exactly where the ball is kept — so while you dragged
   it covered the ball you were aiming.
5. **The aim line was a faint dusting.** Beads were sized for the old 6.5 m camera; at the correct
   distance they were 13 px and nearly white on pale mint turf.
6. **The gear-unlock toast landed on top of every result card's headline** — "NEW GEAR UNLOCKED /
   MINT COMET" was hiding "HOLE IN ONE!".
7. **The level select hid 3 of the 15 holes** under a fade with no scrollbar, and nothing on the
   screen said which hole was the hard part.
8. **The shard collect pop swelled to 3.2x** — a 0.8 m gem became a 2.6 m faceted potato parked in
   front of the camera for a third of a second, the biggest object on the hole.
9. **`PUTTS 0 —`** printed a literal em-dash that read as a rendering bug on every hole.
10. **The regolith tiled and shouted.** normalScale 0.8 made every crater a hard-rimmed disc and
    with the camera now framing whole holes the plain filled 50 % of the frame.

### What changed
- **CAMERA REWRITTEN (the round's core change).**
  - `laneYaw` second argument is now `1.10 + (angle - 0.52) * 0.6` instead of `angle * 1.55`.
    The lane's on-screen angle is `pi/2 - A`, so this lands it at 23-26 deg instead of 40: the
    lane's bounding box goes from 0.92:1 to 1.5:1 and the fairway reads as a fairway.
  - `framingDist()` is now the analytic fit of **ball + flag (+ the hole's tall centrepiece)**
    around a focus placed BETWEEN them, with **two different margins**: the ball gets 0.55 (it can
    never leave the middle 55 % of the half-height) and the pin/flag/tall mark get 0.90. Cap
    raised 8.0 -> 16.0 m, travel cap 9.0 -> 16.5. Result: the ball sits at ~77 % down and 45 px
    across AND the entire hole is in frame on every hole checked.
  - `aimFocus()` replaces the old hand-tuned "look-ahead" so the focus bias is derived from the
    ball-pin gap instead of a magic number.
  - `S.tallMark`: the tallest authored point within 4 m of the cup is now included in the fit, so
    hole 4's loop and hole 9's gantry are no longer cropped.
  - The establishing shot is now centred on the HOLE (tee lerped 0.5 to the cup, not 0.25).
- **AIM LINE RESIZED AND RE-SATURATED** for the new camera distance: 0.26 -> 0.40 m beads,
  scale 0.72 -> 0.90, white lerp 0.62 -> 0.34. It is now a clear dotted ribbon from ball to
  landing ring at every power.
- **POWER READOUT DOCKED BOTTOM-LEFT**, clear of the ball, the aim line and the pin.
- **GEAR TOAST** moved above the hint bar in play and to the top strip while a modal is open.
- **LEVEL SELECT IS 5 x 3** (`minmax(0,1fr)` + `min-width:0` so the tip text cannot blow out the
  columns) — all 15 holes fit above the gear row with no scrolling, and each tile now carries a
  difficulty bar (index^1.15 + par) so the curve is visible before you commit a round.
- **SHARD POP COLLAPSES** instead of swelling: `(1 + 0.55k)(1 - k^2)`, so it swells a little then
  vanishes into the burst.
- **REGOLITH CALMED**: normalScale 0.8 -> 0.38, second crater layer 0.62 -> 0.34 opacity. Same
  albedo and light as R10, far less wallpaper.
- **`PUTTS` em-dash removed** — the chip is just `PUTTS 0` before the first stroke.

### Verified
Zero console errors on the menu, `?all`, `?rush`, `?win`, `?levels`, `?hole1/2/4/8/9/13`,
`?hole1&aim`, tee-off, drag-aim, a full putt, a shard collect and the hole card. 60 fps reported
by the page's own counter during a roll.

### Still weak (honest — the next round starts here)
1. **Composition is still not great, it is just no longer broken.** With the whole hole in frame
   the lane occupies a vertical band and the left and right thirds are regolith on every hole.
   The real fix is per-hole *camera yaw and pitch authored against the new geometry* (or a fit
   that includes the course bounds, not just ball+pin), plus letting the camera drift/slide between
   holes so the picture is not the same every time.
2. **The ball is small and grey.** At 8-11 m it is ~45 px and reads as a pebble on the green. It
   needs either a brighter/skinned material at distance or a persistent screen-space halo.
3. **The regolith is calmer but still the largest area of every frame** and still has a visible
   repeat in the near mid-ground. A shader that blends three samples, or simply pulling the horizon
   in and filling the sides with something (rings, dust plumes, a second smaller course) would do
   more than any texture tweak.
4. **Dust and shard bursts are still box chips** (`particleSystem` uses BoxGeometry). They read as
   paper confetti on the turf, not regolith. Two systems are wanted: soft round sprites for dust,
   boxes kept only for the sink confetti.
5. **The travel camera crops the flag** on long holes: the fit is evaluated at the ball, so the
   far end leaves the top while the ball rolls. A pin marker exists but is only drawn when the pin
   is fully off frame, so "half the flag is cut" has no indicator.
6. **The round card still shows `0 MOON PTS` for a fake under-par round** (`?win` sets scores
   without banking points) — and more importantly nothing tells you *why* you lost points.
7. **No hole overview beyond the 1.7 s pull**, and no mini-map, so a 13 m hole with two platforms
   still takes a few strokes to understand.
8. **Floating text is DOM**, so it can still land over the HUD on a deep camera.
9. **The Earth is still clipped by the HUD card** on wide holes.
10. **Difficulty is unmeasured.** The new tile bar is a formula, not playtested data; pars and
    obstacle placement have still never been validated by an actual playthrough.

## Iteration 17 (R14 — MOON POINTS, HOT STREAK, RANKS)

Points per finished hole (ace 1500 ... bogey 45) + 140/shard + 200 clean-hole bonus, a HOT STREAK
multiplier x1.00-3.00 that a bogey snaps, 5 ranks saved in `moongolf-pts`, sound that reacts to the
streak, modals rebuilt as title + scrolling body + sticky footer, shards rebuilt as lathe-cut gems,
regolith given a second crater scale, the trail turned into a tapered ribbon that heats with the
streak, and a LAST-PUTT warning on the second-to-last stroke.

## Iteration 16 (R12 — ART DIRECTION / LIGHTING PASS)

Contrast rebuilt: exposure 1.14->0.98, hemi/bounce/rim cut, bloom as highlight-only, grade
deepened, two procedural mountain rings, regolith on a power-law crater distribution, Earth 1.7x,
aim line as arc-length beads, HUD as frosted glass.

## Iteration 15 (R11 — CAMERA + WORLD BRIGHTNESS)

Camera rewritten around the ball, pin chevron when the pin is off frame, world relit from night to
daylight.

## History (earlier rounds, summarised)

- **R10** — full playthrough polish: ghost comet, aim contrast, end-card loop closed, scorecard
  par fixed, level select fits, camera cap.
- **R09** — camera, hazard legibility, rush depth: authored pitch, lane angle, Earth anchored in
  screen space, real rift geometry, rush clock economy + ranks + top-5 board.
- **R08** — new content: SHARD RUSH mode, jet vent, rogue pod drifter, rifts, holes 10-12.
- **R07** — art direction: grade pass, faceted crystals, light masts, crater relief, mow bands.
- **R06** — controls and the first ten seconds: honest REACHES readout, camera ceilings.
- **R05** — compact HUD, bloom retune, contact disc, shards as a -1 mulligan, gear perks.
- **R04** — collectible goal, unlocks, six ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select with stars/locks, moon theme, windmill/loop/
  mover, audio, particles, lighting rig + bloom, hit-stop / fov punch / squash, IBL, recessed cup,
  confetti.
