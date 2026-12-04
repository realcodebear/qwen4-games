# golf — NOTES

## Iteration 5 (R01 — bugs, controls, camera, game feel; the world finally has a Moon)

Focus this round: **the first 10 seconds must feel responsive**, and everything janky had to go.

### The 10 worst problems (all confirmed by playing ~35 screenshots)
1. **The ball sank two thirds of its radius into the turf.** `plat()` built its collider from the
   *hull* slab, whose top sits 0.16 m BELOW the visible green. At the tee the ball floated; after
   the first putt it dropped 16 cm and sat half-buried. (Measured: rest y = 0.06, should be 0.22.)
2. **The Earth was a pale beach ball parked on the fairway.** Re-anchored to the camera every
   frame at 300 m with a flat emissive material: no terminator, drifts over the course, reads as
   a rendering bug on every single hole.
3. **There was no Moon.** The brief asks for courses floating above a cratered grey surface;
   there was a black void with a faint grid. Nothing grounded the scene, and the sky was
   unreachable because the camera looked down 40°.
4. **The aim gave you nothing to read.** Power was measured in *world* metres, so zooming changed
   how hard a drag hit; the preview was 160 faint 6 cm dots that dissolved into the turf; the
   power meter sat at the bottom of the screen, far from the ball; nothing told you how far the
   shot would actually go.
5. **The sink was a white blob.** 400 confetti + a bloom punch + a screen flash + a huge light
   shaft erased the cup, the flag and the ball — you could not see what you had just done.
6. **Framing was wrong at both ends.** A fixed "wide ↔ tight" ramp keyed off ball→pin distance
   made the ball a 14 px speck mid-roll on long lanes, and the celebration was framed from 22 m.
7. **Hole 5 read as three green slabs.** The ferry sat flush against the next platform and the
   "slide rail" was a gold bar floating in the void with nothing attached to it.
8. **The solar-farm prop was three flat blue rectangles** hovering in space on holes 1, 2 and 5.
9. **The cup was unreadable** — a black disc under a gold smear, with a yellow shaft swallowing
   the flag.
10. **No onboarding, thin feedback, and a free hole 1.** No cue that you drag *back*, no idea
    what the power does, no acknowledgement when the ball settles, and a straight putt was a
    hole-in-one.

### What changed
- **Ground plane fixed.** `plat()` adds an exact ground collider at the turf surface
  (`kind:'ground'`, skipped by camera collision); ramp and ferry turf moved flush with their
  colliders. The ball now rests at top + BALL_R everywhere.
- **The Moon is real.** A 230 m cratered regolith disc (canvas craters + normal map) 30 m below
  the courses, a survey grid over it, fog that melts it into a horizon, rock formations standing
  on it. Courses float *above* something, as briefed.
- **Earthrise.** FOV 48→56 and camera pitch 0.70→~0.47, so the horizon is finally in frame. The
  Earth is a fixed WORLD landmark per hole (solved from the default camera basis, 400 m out) with
  a small custom shader: real terminator, blue rim, atmosphere. It stays put while you orbit.
- **Camera rewritten around one rule**: ball and pin are always both comfortably in frame, and the
  distance is the analytic fit of exactly those two points — no wide/tight ramp to yoyo between.
  Plus a 2.4 s establishing pull at the start of a hole, a 0.75 s dolly-in on the strike,
  look-ahead while rolling, and a tight slow-orbit shot for the celebration.
- **Aim rebuilt.** Power is screen pixels now (zoom-independent); direction is world-projected with
  a lane snap aimed *at the pin*; arrow keys nudge the line while dragging; a segmented power
  **dial hugs the ball**; bigger coloured preview dots with a landing ring, a stop ring and a live
  **"REACHES x.x M / PIN x.x M"** readout that turns pink and says INTO THE VOID when the shot
  misses the course. A ghost "DRAG BACK & RELEASE" animation is pinned to the ball until your
  first putt. Two-finger touch orbit + pinch zoom.
- **Physics retuned** (drag 1.8 + 0.26v, 2.3× creep-kill under 0.9 m/s): a putt settles in ~2.5 s
  instead of crawling for five. Ball spin sign fixed (it was rolling backwards). Ramp and ferry
  turf were z-fighting with their own hulls (a dark hatch across hole 2's ramp) — both raised 1 cm.
- **Windmill made fair**: hub 1.4→1.5, blades 1.3→1.2, speed 1.7→1.0 rad/s. The old geometry could
  only be passed in a 0.18 s window; it is now ~0.6 s, so hole 3 is timing instead of luck.
- **New mechanic: moon-sand bunkers** (5.5× drag, sand-coloured dust, fully simulated in the
  preview so you see the ball die in it). Hole 1 now has a real line decision, hole 3 has two.
- **Sink toned down and framed**: 90 confetti instead of 400, no full-screen flash, softer rings
  and beam, camera 9.5–13 m slow-orbit on the cup. You can see the ball drop.
- **Hole 5 rebuilt**: three islands with real gaps, the ferry rides a twin-rail guideway on
  trestles, the launch deck is separated from the green.
- **Props**: solar array rebuilt (cell texture, lattice, frames, tilt); comm-dish prop added; cup
  rebuilt (dark gradient hole, bright flat rim, dashed target ring, bigger flag, 1/2-opacity
  shaft); the two grey slabs beside the loop removed; floating rocks now stand on the plain.
- **Dust VFX**: moon-dust puffs on every putt, bounce, bumper and fast roll; sand spray in
  bunkers. Audio: per-hole chord change, sink arpeggio, bounce ticks, filter sweep on the loop.
- **UI**: hint bar rewritten, "your turn" pulse + tick when the ball settles, hole intro moved up
  and shrunk, debug entry points work with `?hole3&aim&pow0.6&go` (and `#hole3`).

Verified by playing: menu → tee off → drag-putt → 2-putt par on hole 1 → hole 2 ramp (over-hit
into the void, "INTO THE VOID" readout) → hole 3 blades → hole 4 loop → hole in one → sink →
scorecard (Tab) → win panel → PLAY AGAIN. 60 fps, zero console errors in every run.

### Still weak (honest — the next round starts here)
1. **Hole 3's windmill is fairer but still the least readable obstacle** — the blades are small on
   screen at the top of a long lane and the "open" moment is only visible in the preview. A ghost
   sweep arc or a bigger hub would help.
2. **The preview path can leave the frame** on very long shots (dots off the top of the screen),
   leaving the landing ring unconnected to the ball.
3. **Difficulty is still untested by a real player** — pars, the ferry phase, the loop entry speed
   and the sand placement are all guesses.
4. **No adaptive quality.** 2048 shadows + bloom + a 460-step preview per frame is fine on a
   desktop GPU; nothing degrades on a weak device.
5. **No per-hole best score** — only the whole-round best is stored.
6. **The sink is tamer now but still not a real "drop"**: the ball just scales away. A cup-drop
   with the flag whipping would sell it.
7. **The regolith tiling shows if you orbit low** (one 16× texture over a 230 m disc).
8. **The Earth is only in frame at the default yaw** — orbit 180° and it is gone. Correct, but the
   "landmark" promise is weaker than it looks.
9. **No music**, just a pad plus SFX.
10. **Debug hooks (`__dbg`, `__probe`, `?aim&go`) are still in the file** — harmless and useful
    for shot.mjs, but they should be trimmed eventually.

---

## History (earlier rounds, summarised)

### Iteration 4 — framing, world dressing, physics + feedback
Per-hole framing solved analytically (`laneYaw` lays the lane across a 16:9 frame), one distance
rule for the whole hole, x-ray decor, hole 4 rebuilt with a visible entry gate, physics retuned,
grid dimmed, scenery placed at exact screen coordinates, sink celebration rebuilt, stroke budget +
scorecard fixes, dedicated menu camera. Its own "still weak" list is superseded by the one above.

### Iteration 3 — camera rewrite, juice, replay depth
`camCollideDist`, context-aware roll distance, hit-stop / fov punch / squash, multi-bounce
preview, loop fixed and explained, localStorage best round + per-hole stars, world grounding,
hole 2 and 5 readability, near-miss feedback.

### Iteration 2 — art direction, camera, feedback
Neon-lunar palette, turf/hull textures, lighting rig + bloom, sky/stars/nebula/Earth, analytic
camera fit, real shot preview, cup + pin marker, windmill rebuilt, physics refactor, new HUD.

### Iteration 1 — first build
Moon theme, 5 holes, windmill / loop / mover, audio and particles. Superseded by the lists above.
