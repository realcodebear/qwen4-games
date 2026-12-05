# golf — NOTES

## Iteration 19 (R16 — BUGS, CAMERA AND THE FIRST TEN SECONDS)

Focus was blunt: play it hard for 10 screenshots, list the ten worst things, fix them.
The round's theme turned out to be **the camera throwing the player into empty space** and
**the ground being the loudest thing in every frame**.

### The 10 worst problems found at the start of this round
1. **Losing the ball threw the camera into the sky.** The falling branch copied `S.lastShot`
   into x/z and then overwrote `y` with the *falling ball's* y, so the camera rose into the void:
   70 % regolith, course cut off at the bottom, nothing readable.
2. **The travel framing was a different camera from the aim framing.** Its own focus (raw ball,
   y forced) and its own distance meant the picture *popped* the instant you released the putt —
   the lane slid off the bottom edge and the top half turned to ground.
3. **The camera could lose the ball entirely.** `if (focus.distanceTo(B.pos) > 6) focus.copy(lastShot)`
   snapped the view to the tee mid-roll; one captured frame showed a close-up of the cup with the
   ball nowhere on screen.
4. **The ball read as a soap bubble.** An additive fresnel shell at 1.28x painted a glowing ring
   around it on every background — at 45 px that is a bubble, and it destroyed the contrast it was
   meant to add. On pale turf the ball was the hardest thing to find.
5. **The regolith was wallpaper.** One 1024 texture at repeat 7 over a 460 m plain: the same grid
   of pale rings marched across half of every frame, brighter than the course.
6. **Dead bands of empty ground on both sides of every hole**, because the fit only covered
   ball+pin and the lane runs near-vertically in a 16:9 frame.
7. **The onboarding caption ("DRAG BACK & RELEASE") hung 88 px below the ball** — the ball sits at
   ~77 % of the frame height — so on holes 4 and 9 it landed on the control bar and read as a
   duplicated, broken piece of HUD.
8. **Losing the ball had no event.** It shrank to a speck for a second and blinked back onto the
   turf. No flash, no shake, no answer.
9. **The preview only said a distance.** "REACHES 7.4 M" made you walk the shot in your head;
   nothing told you the line ends in sand, on ice, over the edge or at the pin.
10. **The establishing pull was 1.7 s** of the first ten seconds spent watching a dolly.

### What changed
- **CAMERA REWRITTEN AROUND ONE RULE: the focus never leaves the course.**
  - new `clampFocus()` applied in *every* branch (x/z ±1.5 m, y within the course bounds).
  - `falling` now parks the camera on `lastShot` at its own height and holds the aim framing: you
    watch your ball leave without the world spinning away from you.
  - `rolling` now uses **exactly the aim view's** `aimFocus()` + `framingDist()` with a small
    velocity look-ahead, so the cut from aiming to rolling is invisible and the ball never leaves
    the frame. Pitch during travel is capped at 0.72 (it used to run to 1.25 — straight down).
  - a jump lifts the focus but is clamped to `bounds.max.y + 0.7` so the course never drops out.
  - the 1.7 s establishing pull is 0.85 s and starts 70 % of the way in.
- **FALLING IS AN EVENT NOW.** Red flash + shake + hit-stop + fov kick at the moment of loss, a
  message, then a 0.5 s recovery beam: the ball is reeled home along an arc with sparks and a
  trail and lands with a pop, a dust puff and a chime. Physics stands down while the beam drives it.
- **BALL REBUILT FOR READABILITY.** The additive bubble is gone; the ball now wears a hard dark
  contour (back-side shell, normal blending, 1.17x) which separates it from mint turf, with the
  faint cool halo kept for the black regolith. It is the clearest object on the green now.
- **REGOLITH: TWO PROBLEMS, TWO FIXES.** `onBeforeCompile` blends a second, rotated, differently
  scaled sample of the same crater map (the visible pattern no longer repeats) and adds a radial
  pool of light around the course that falls the ground to 24 % and tints it toward the sky colour
  by ~130 m. The empty sides of the frame now read as depth instead of busy texture, and the
  course is unambiguously the subject.
- **ONBOARDING CAPTION FLIPS.** `#ghost.up` when the ball is in the bottom fifth of the screen, so
  it can never land on the control bar again; leader line retuned for both sides.
- **PREVIEW NAMES ITS OWN ENDING.** The readout now says `✖ INTO THE VOID`, `SAND — IT WILL DIE
  THERE`, `ICE — IT WILL KEEP ROLLING` or `★ RIGHT AT THE PIN` instead of only a metre figure.

### Verified
Zero console errors on the menu, `?all`, `?hole1/2/4/9`, `?aim&pow`, `?sink`, `?levels`, `?rush`.
Real drag putts on holes 1 and 2, a full loss-and-recovery, Q orbit, R reset, Tab scorecard,
Esc. Ball visible and framed in every captured frame including mid-roll and mid-fall.

### Still weak (honest — the next round starts here)
1. **Composition is fixed but not authored.** The vignette hides the dead sides, it does not use
   them. A per-hole camera yaw/pitch authored against the current geometry (or a fit that includes
   the course bounds) would let the lane run diagonally and fill a 16:9 frame properly.
2. **The regolith is calm but soft.** The second texture sample averages the craters out, so the
   near ground reads as cloud/marble rather than grit at close range. A third high-frequency
   sample, or craters painted as geometry near the course, is wanted.
3. **The decorative "planet" bumpers are bigger than the ball** and sit on the fairway, so they
   occlude the ball and the line to the pin on holes 1 and 3. They read as scenery, not hazard.
4. **The power dial is a big gold fan** under the ball: informative, but it is the second
   brightest thing in the frame and it competes with the aim line.
5. **Off-course scenery still looks like leftovers** — the antenna mast and the pod-on-a-disc on
   hole 4 float outside the course with no relationship to it.
6. **No mini-map / hole overview** beyond the 0.85 s pull; a two-platform hole still takes a
   couple of strokes to understand.
7. **`MOON PTS 0` in the HUD is dead weight** during a hole — it only changes at the end of the
   round. It should tick live off the current hole's projected score.
8. **The dim behind the result card is heavy** — the sink celebration and confetti are over before
   you can enjoy them.
9. **Floating text is still DOM**, so it can land over HUD panels on a deep camera.
10. **Difficulty is still unmeasured.** Pars and the tile difficulty bars have never been
    validated by a full playthrough of all 15 holes.

## Iteration 18 (R15 — FULL PLAYTHROUGH POLISH)
Camera rewritten: `framingDist` became an analytic fit of ball + flag (+ the hole's tall
centrepiece) with two margins, cap 8 -> 16 m; `laneYaw` multiplier 1.55 -> ~1.10 so the lane reads
as a lane; power readout docked bottom-left; gear toast moved off the result cards; level select
5 x 3 with difficulty bars; shard pop collapses; regolith calmed; `PUTTS` em-dash removed.

## Iteration 17 (R14 — MOON POINTS, HOT STREAK, RANKS)
Points per finished hole + shard bonus + clean-hole bonus, HOT STREAK multiplier, 5 ranks in
localStorage, reactive sound, modals as title + scrolling body + sticky footer, lathe-cut gems,
tapered ribbon trail, LAST-PUTT warning.

## Iteration 16 (R12 — ART DIRECTION / LIGHTING PASS)
Contrast rebuilt: exposure down, hemi/bounce/rim cut, bloom highlight-only, grade deepened, two
procedural mountain rings, power-law craters, Earth 1.7x, arc-length aim beads, frosted-glass HUD.

## History (earlier rounds, summarised)
- **R11** — camera around the ball, pin chevron, world relit from night to daylight.
- **R10** — full playthrough polish: ghost comet, aim contrast, end-card loop closed, scorecard.
- **R09** — camera, hazard legibility, rush depth: authored pitch, lane angle, real rift geometry.
- **R08** — new content: SHARD RUSH, jet vent, rogue pod drifter, rifts, holes 10-12.
- **R07** — art direction: grade pass, faceted crystals, light masts, crater relief, mow bands.
- **R06** — controls and the first ten seconds: honest REACHES readout, camera ceilings.
- **R05** — compact HUD, bloom retune, contact disc, shards as a -1 mulligan, gear perks.
- **R04** — collectible goal, unlocks, six ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio,
  particles, lighting rig + bloom, hit-stop / fov punch / squash, IBL, recessed cup, confetti.
