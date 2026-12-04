# golf — NOTES

## Iteration 4 (heavy rework: framing solved, world dressing, physics + feedback pass)

### The 10 worst problems found this round (all confirmed by playing ~30 screenshots)
1. **Every hole wasted half the frame.** The per-hole camera yaws put the lane ~50° across
   the screen, so a 14 m × 4 m slab projected as an almost *square* blob inside a 16:9 frame.
   45–60% of every screenshot was empty void, and the pin was cropped off the top edge on
   holes 1, 3 and 4.
2. **Hole 4 was still unplayable-looking** (the exact thing the reviewer flagged). The cup sat
   behind the loop ring and its legs; the loop itself was a muddy dark-green torus you could
   not read as a track, and there was no visible entry trigger.
3. **The roll camera was context-blind in a new way.** Distance came from an analytic fit on
   the ball + pin only, so it snapped to 5 m mid-roll (course cropped, ball behind the arch)
   and then yoyoed to 26 m once the ball neared the pin.
4. **Ball physics felt broken.** A 62% putt on hole 1 rolled ~15 m, bounced off the end wall
   and came back to the tee — one stroke, zero progress, no idea why. Wall restitution 0.62 +
   friction 1.15 + 0.17v meant a full-power shot out-ranged the whole lane.
5. **The TRON grid floor was brighter than the course.** Thin cyan lines crossed the entire
   frame and pulled the eye away from the turf; the "regolith" plane I tried as a fix hid the
   Earth completely (it is placed below the horizon line).
6. **The Earth was a giant additive bubble** sitting *on top of* the course on every hole —
   it read as a rendering bug, not a landmark.
7. **Decor was invisible or unreadable.** Chevrons rendered as white "L" glyphs, the launch-pad
   and landing decals bloomed into white smudges, the windmill was a dark stick figure, and
   the floating islands were black lumps at the top of the frame.
8. **The course was plain.** One repeated turf texture, no set dressing, nothing in the void
   but grid lines and rocks. "Plain and empty" was still true.
9. **Tab opened an EMPTY scorecard** (real bug): the key toggled the modal without ever filling
   `#scbody`. The modal also did not block gameplay input, and `M` before the first click
   threw a TypeError (`AC.currentTime` on a null context).
10. **No round logic and thin feedback.** No stroke limit (a lost ball could loop forever),
    no per-hole objective, and the sink celebration was a grey smudge you could barely see.

### What changed
- **Framing solved analytically.** `laneYaw(pitch, screenAngle)` solves for the yaw that lays
  the +z lane across the screen at ~30°, which makes a long thin course's projected bounding
  box match the 16:9 frame instead of a square. Every hole now declares
  `cam:{pitch, angle}` instead of a hardcoded yaw.
- **One distance rule for the whole hole.** `loadHole` computes `S.holeDist` — the distance
  that fits the *entire course slab* (every platform corner is registered in `fitMarks` by
  `plat()`) from the address focus. During play the camera eases
  `holeDist → 12 m` as a smoothstep of ball→pin distance, so you get a wide tactical view at
  the tee and a proper putt view at the cup, with no yoyo and no crop. Same rule while
  rolling, so the framing never jumps between states.
- **X-ray decor.** Arch, loop, windmill blades are tagged (`markXray`); while the ball moves a
  raycast from the camera fades anything standing between it and the ball to 16% opacity.
- **Hole 4 rebuilt.** Loop moved to z=0.9 (cup now clearly past it and unoccluded), smaller
  ring with a real track: metallic ribbon, cyan/pink rails, 23 gold rungs, foot plates, and a
  pulsing gold **entry gate** decal on the turf so the trigger is visible before you hit it.
  Verified: one full-power putt → "LOOP!" → out of the ring → straight in the cup.
- **Physics retuned.** Turf drag 1.5 + 0.28v (full power now lands short of the end wall
  instead of returning), wall restitution 0.62 → 0.46, walls lowered 0.6 → 0.46 so the side
  view does not hide a third of the fairway, cup suction 0.55 m/5.5 → 0.8 m/9.0 and sink
  threshold 0.2 m/6.5 → 0.26 m/5.6.
- **Lane snap.** Drags within ~15° of the lane axis lock onto it and the power meter shows a
  green "LANE LOCK" tag, so an awkward yaw can never fire 20° off the fairway.
- **World dressing.** New `sceneryNdc(nx, ny, depth, …)` places habitat domes / rockets /
  solar farms at *exact screen coordinates* (solved from the camera basis) — world-space
  guessing put them behind the camera or off-frame every time. They live in a separate
  `sceneryGroup` so the hole bounding box (camera fit, lights, bounds clamp) still measures
  only the playable course. Earth is parked at a fixed frame spot (lower right) with
  `emissiveMap` so it is lit from any angle. Grid dimmed to 0.10 and dropped to −20 m.
- **Readability pass.** Chevrons are now flat painted arrowheads on a non-blooming material;
  launch-pad/landing decals halved in opacity; the jump arc is a flowing dashed **tube**
  (CatmullRom + animated dash offset) instead of scattered beads; windmill blades are white
  with pink tips, a lit gantry and a ghost sweep ring; islands brightened and pushed out.
- **Sink celebration.** Soft camera-facing beam sprite (no more hard cylinder), twin gold
  shockwave rings, triple confetti, screen flash, hit-stop and a bloom punch — and the
  camera pulls back to the wide view so you actually see it.
- **Round logic + UI.** Stroke budget `par+3` with an automatic PICKED UP, per-hole tip line
  in the HUD, "TWO MORE — x.x M TO THE CUP" on a near miss, scorecard fixed (Tab now fills
  it, click-outside closes, modals block input and hide the HUD hints), `M` guarded.
- **Start screen.** Dedicated menu camera (low, close, course pushed right of frame) so the
  title block sits over empty space instead of over a blurred course.

Verified by playing: menu → tee off → putt with lane lock → sink with the full celebration →
hole 2 ramp + arc tube → hole 3 windmill → hole 4 loop (hole in one) → hole 5 ferry →
scorecard (Tab + button + click-outside) → win panel → PLAY AGAIN → hole 1. Zero console
errors in every run.

### Still weak (honest — iteration 5 starts here)
1. **Hole 1 is too generous.** A straight 65% putt still hole-in-ones. The bumpers were moved
   onto the centre line but the snap + suction make it forgiving; par 2 may need to become 3,
   or the lane needs a real obstacle (a bunker, a second ramp).
2. **The travel camera is one rule for all holes.** On the long lanes (1, 3, 4) the ball is a
   ~14 px speck mid-roll; the trail and x-ray dot carry it, but a proper "dolly in behind the
   ball for the first second, then settle out" would feel better.
3. **Difficulty is still untested by a real player.** Pars, the ferry timing on hole 5 and the
   loop entry speed window are all guesses.
4. **No touch support for two-finger orbit/zoom**, and aiming on a phone means dragging under
   the thumb.
5. **Audio is still one ambient chord.** No per-hole variation, no music, putt/bounce SFX are
   thin. A short arpeggio on sink and a filter sweep on the loop ride would cost little.
6. **The x-ray fade only covers arch/loop/blades.** Walls and platforms can still swallow the
   ball on holes 2 and 5 when it lands behind a raised green.
7. **The solar-farm scenery reads as flat blue rectangles** at some yaws; it is the weakest of
   the three props.
8. **No par/stroke "personal best" per hole** — only the total round best is stored.
9. Frame budget is fine on a desktop GPU but nothing is adaptive: on a weak device the 2048
   shadow map + bloom chain will drop frames with no fallback.

## Iteration 3 (heavy rework: camera rewrite, juice, replay depth)

### The 10 worst problems found this round (all confirmed by playing 20+ screenshots)
1. **Hole 4 was unplayable-looking.** The loop-apex fit point forced the camera ~24 m away;
   the course was a thin sliver in 70% empty void and the ball was a dot.
2. **Roll camera was context-blind.** `rollDist` froze whatever distance the aim fit gave:
   ~6 m on short putts (claustrophobic, ball hidden behind bumpers) or 24 m on long lanes.
3. **Hole 2's ramp read as a green wall.** 0.95 m rise on a 1.5 m run + no landing cue =
   players could not tell where the ball would land; a missed jump sent the camera into the
   void and lost the course entirely.
4. **No hit-stop / impact weight.** Hard collisions and sinks had shake but no freeze-frame,
   no squash, no FOV punch — everything felt weightless in a weightless game.
5. **Preview stopped at the first impact** — bank shots were still pure guesswork.
6. **The loop was an opaque trap.** Full-power shots stalled at the top (needed v>5.09, got
   5.2 then decayed below the stall threshold) and dropped with zero explanation; slow shots
   silently rolled under it. No feedback either way.
7. **Zero replay depth.** No best score, no stars/medals, no reason to replay beyond "play again".
8. **Bumpers were blurry halo blobs, x-ray dot was a distracting pink smear, Earth's
   sine-wave continents looked like starfish scribbles.**
9. **The course floated in a pure black void** — no ground reference below, everything read
   as flat empty space ("plain and empty").
10. **No camera collision** (orbit could put the camera inside platforms/walls) and **no
    near-miss feedback** (ball stopping 30 cm from the cup said nothing).

### What changed
- **Camera rewrite.** `camCollideDist()` marches focus→camera and eases in front of any
  collider (fixes #10, the orbit-inside-geometry case). Rolling distance is now computed from
  context: `9.5 + speed*0.3 + pinDist*0.18`, clamped 9–14.5, plus a fixed 11.5 during the loop
  ride so the whole ring is visible (fixes #1, #2). Aim fit margin re-tuned, clamp 5.5–20.
  Hole 4's tall fit mark dropped to loop-mid height. Focus clamp tightened to bounds+2.5.
  *(A first attempt aliased `_v1` into `camCollideDist` and teleported the camera to
  focus*2.1 — dedicated `_cc*` vectors now; keep an eye on temp-vector reuse in that function.)*
- **Juice system.** `hitStop()` (0.1× slow-mo micro-freeze) on hard wall hits, bumper boings,
  loop completion (0.16 s on sink); `fovKick()` punch on putt/impacts/sink; ball squash-and-
  stretch on impact; stronger shakes; sink now fires twin confetti cannons + a second
  shockwave + star rating in the message (fixes #4).
- **Multi-bounce preview.** Simulation runs up to 320 steps / 3 bounces instead of stopping at
  the first hit; 160 beads. Bank shots are now readable (fixes #5).
- **Loop fixed + explained.** Radius 2.2→1.9, entry boost floor 5.1 (full-power shots now
  complete it with margin), trigger zone widened, "LOOP! FULL ORBIT" on success and
  "NEED MORE SPEED / PUTT HARDER" + fall sound on stall (fixes #6).
- **Replay depth.** localStorage best round ("BEST" chip on start screen, "NEW RECORD!" on
  the end panel), 0–3 stars per hole on the scorecard + total /15, star rating in the sink
  message (fixes #7).
- **World grounding.** Faint neon grid plane 17 m below everything + a soft light pool that
  re-centres per hole — the void finally has depth (fixes #9). Bumper halos shrunk 6r→2.8r,
  x-ray dot shrunk and de-pinked, Earth continents rebuilt as round circle clusters,
  cloud blobs calmed (fixes #8).
- **Hole 2 readability.** Ramp is a longer/lower kicker (2.0 run × 0.7 rise), glowing bead
  arc traces the ideal jump over the gap, mint landing-target decal on the green. Hole 5's
  mover got a gold slide-rail with end posts + bigger deck (fixes #3).
- **Near-miss feedback.** "RIMMED OUT — TOO MUCH SPEED" when racing over the lip, "SO CLOSE —
  ONE MORE TAP" when the ball settles within 1.1 m (fixes #10).

Verified by playing: menu → hole 1 putt/roll/so-close → hole 2 ramp jump with arc beads →
hole 4 loop ride ("LOOP!" + confetti, ball exits 2 m from the cup) → sink with stars →
win panel with NEW RECORD + rating column. No console errors in any run.

### Still weak (honest — iteration 4 starts here)
1. **Aim mapping is unintuitive at odd yaws.** A vertical screen drag on hole 4 fires 20° off
   the course axis (screen-right ≈ world −x at that yaw). The preview makes it learnable, but
   a "course-axis snap" when the drag is near the lane direction would feel much better.
2. **Hole 2's landing is still luck-ish.** The bead arc shows the ideal, but the green is
   small relative to the gap; a slightly larger green or a net/backstop would reduce rage.
3. **Loop ride is still scripted** (ball translated along the arc, no rolling texture on the
   track) and the trigger zone is invisible — a subtle glowing "entry gate" decal would help.
4. **Difficulty curve untested by a real player.** Pars are guesses; hole 3's windmill timing
   may be trivially dodgeable or annoyingly random. Hole 5's mover phase is easy to miss.
5. **No camera collision for the *ride* camera** — during fast rolls past the windmill/loop
   the camera can clip a strut for a frame (the marcher only checks colBoxes, not decor).
6. **Audio is still one ambient chord** — no per-hole variation, no music, putt/bounce SFX
   are fine but thin.
7. **Touch:** two-finger orbit/zoom still missing.
8. The grid plane is cheap-looking up close if the player orbits low (single texture, no
   parallax); the light pool can read as a smudge at the frame bottom on hole 1.

## Iteration 2 (heavy rework: art direction, camera, feedback)

### What the reviewer said, confirmed by playing
"dogshit" was fair. The iteration-1 build was a pale pastel prototype floating in a black
void: flat matte materials, no post, no landmark, broken framing on 3 of 5 holes, invisible
particles, and a start screen whose scrim buried the HUD.

### 10 worst problems found this round
1. **No art direction.** Everything was one pale pastel hue with matte clay materials, no
   texture detail, no emissive response, no atmosphere. Read as an untextured prototype.
2. **Broke-on-load void.** Behind the course was pure black; the Earth was never in frame;
   the floating rocks were unlit black lumps. No depth cue anywhere.
3. **Camera framing was wrong on 3 of 5 holes.** Holes 2/3/5 cropped the course off screen,
   hole 4 hid the pin behind the loop, and nothing guaranteed the ball *and* the pin were
   both in frame.
4. **The windmill read as a dark stick figure** — blades spun edge-on to the camera, and the
   mast/foot hung in space with no structure.
5. **Aiming was guesswork.** The aim guide was a flat dotted line on the ground plane, so it
   lied over ramps and gave no idea where the ball would land.
6. **All particles were invisible.** The instanced colour attribute was bound as a *vertex*
   attribute, so sparks/confetti rendered black-on-additive = nothing. No impact or sink juice.
7. **Ball roll was slow and the camera dove into geometry** while it travelled, so the ball
   disappeared behind the arch/loop at the most important moment.
8. **Start screen** — the left scrim covered the HUD and hint (they were still "live" behind
   it), the orbit crop was arbitrary, and the card copy was long.
9. **HUD was a bland grey box**; the hint bar sat on top of the course and the power meter
   overlapped it; no hole pips, no pin distance feedback, no mute.
10. **The pin was hard to find** — a thin pole and a small pennant; no marker, no beacon.

### What changed (all of the above)
- **Art direction rewrite.** Neon-lunar palette (deep indigo + cyan/pink/gold neon + saturated
  turf). Turf canvas texture with mow stripes, speckle and patches + a roughness map so nothing
  looks like plastic. Platforms are now turf slabs in plated hulls with neon edge trim and
  thruster cones. Walls got metal caps + pulsing neon strips. Ramps got rails, glow edges and a
  launch-pad decal. Lighting: warm key with soft shadows + cyan/pink rim lights + hemisphere,
  ACES tone mapping, fog, and an `EffectComposer` chain (Render → UnrealBloom → Output) so every
  emissive edge actually glows.
- **World.** Gradient sky sphere with nebula blobs and a milky band, 2600 tinted stars, drifting
  dust motes, grass-capped floating islands, and an Earth that is **re-placed per hole** into the
  upper-left of the default framing so the void always has a landmark.
- **Camera.** Analytic fit: for each framing point we solve the exact distance that keeps it
  inside the frustum (`fitDist`), so the ball, the pin, the pin marker and per-hole landmarks are
  guaranteed on screen. Lanes are viewed diagonally so a 14 m lane uses the 16:9 frame instead of
  leaving dead space. While the ball travels the camera keeps the aim framing and pans (it no
  longer dives into geometry), with a slight pitch-up and the shot's own distance locked in.
  Screen shake, smooth focus, `R` resets, orbit via right-drag / Q E, wheel zoom. The camera focus
  is clamped to the hole's bounding box so a ball that sails into the void never drags the view
  off the course.
- **Real shot preview.** `simulateShot()` runs the actual physics on a dummy ball (sfx suppressed)
  and draws the resulting 3D arc as colour-graded beads, plus a pulsing landing ring, a
  slingshot band and the power meter. Ramp holes are now readable.
- **Cup / pin.** Gold rim, waving cloth flag, soft light shaft, halo, and a floating gold pin
  marker that bobs above it so the hole is findable from any angle. On sinking: shockwave ring,
  confetti, bloom flash, camera shake, score message.
- **Windmill rebuilt** — blades now spin in the plane facing the player (colliders matched),
  mounted on a side gantry that stands beside the lane instead of floating.
- **Physics/feel.** Physics refactored to take any ball state (that is what the preview reuses),
  friction raised so the ball settles in ~2-3 s instead of 5+, an x-ray glow dot so the ball is
  never truly lost, faster fall detection and a pop-in respawn.
- **HUD/UI.** New card design (eyebrow + gradient hole name + stat tags + pin distance bar),
  hole pips, scorecard modal, mute toggle, hole-intro banner, fade transitions between holes,
  hint auto-hides (and hides while aiming so it never collides with the power meter).
  Start screen: left-anchored title block over a clean beauty shot, HUD hidden while in menu.
- **Audio.** Soft ambient pad (detuned oscillators through a lowpass) + putt/bounce/boing/sink/
  fall/loop SFX and a speed-following roll rumble, all behind a mute toggle.

Verified by playing: menu → tee off → hole 1 putt with preview → sink → confetti → fade →
hole 2 ramp launch → hole 4 loop ride → scorecard → win panel. 61 fps in headless Chrome,
no console errors in any run.

### Still weak (honest — iteration 3 starts here)
1. **Dead space.** Lanes are long and thin, so even with the diagonal framing a lot of the frame
   is empty void. Wider lanes (or a fit that also considers the course footprint) would use the
   screen better; the near end of the lane is often cropped.
2. **Occlusion during the roll.** The loop and arch can still hide the ball; the x-ray dot helps
   but a real solution is fading geometry between the camera and the ball.
3. **No camera collision.** Orbiting low can put the camera inside a platform or wall.
4. **Preview stops at the first impact**, so multi-bounce shots (bank shots) are still guesswork.
5. **Loop ride is scripted** (the ball is moved along the arc). It looks right, but the ball does
   not visibly roll on the track and a too-slow loop just drops it instead of bouncing back.
6. **Touch**: aiming works with pointer events, but two-finger orbit/zoom is missing.
7. **Par values / difficulty** are still untested by a real player; the friction change makes
   holes feel easier than par assumes.
8. Hole 2's landing green is small and the gap is hard to judge; hole 5's mover is easy to miss.
9. Only one ambient chord — no variation between holes, no music.

## History
- Iteration 1: introduced the moon theme, 5 holes, windmill/loop/mover, audio and particles.
  Its own list of problems is superseded by the list above (they were all still visible when this
  round started).
