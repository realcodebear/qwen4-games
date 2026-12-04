# golf — NOTES

## Iteration 10 (R06 — CONTROLS, CAMERA AND FIRST-10-SECONDS FEEL)

Focus this round: bugs, controls, camera, game feel. The game has to answer the player
instantly and the readouts have to tell the truth.

### The 10 worst problems seen this round (18 screenshots: menu, tee, real pointer drag,
### aim state on holes 1/4/7, a full putt, follow cam, scorecard)
1. **The REACHES readout lied.** It reported the straight chord from the tee to wherever the
   preview sim stopped. A 62% putt on hole 1 read "REACHES 3.8 M" on an 8.8 m hole; the ball
   actually flew ~10 m, hit the end wall and rolled back. The one number you aim by was wrong.
2. **The camera was parked 11-16 m away, always.** On a 12 m lane the course filled under half
   the frame, the ball was ~8 px, and half the screen was empty regolith. Nothing about the
   first ten seconds felt focused or responsive.
3. **The aim preview was invisible.** Additive beads over pale mint turf and lavender hull add
   almost nothing — the dotted arc simply was not there. The landing ring was a 0.4 m additive
   ring, also invisible. You could not see where the ball was going.
4. **The power panel sat on top of the hint chip**, both bottom-centre, and the hint faded over
   0.9 s, so while aiming you got two overlapping translucent bars of text.
5. **Pressing the mouse did nothing.** No sound, no ring, no squash — the grab was silent for a
   beat, which is exactly when the game has to answer.
6. **The regolith was a bright flat lavender-grey field** filling the lower two thirds. The
   courses did not read as floating in space and the crater tiling repeated.
7. **The ball had no edge.** A 0.44 m white sphere on a lit mint lane disappears into the
   background at any angle.
8. **Moon shards read as glowing lamps**, not collectibles — the core objective looked like
   set dressing (halo sprite + bloom).
9. **The onboarding ghost** was 10 px text on a 78% panel, 26 px right of the ball, over the
   fairway: unreadable, and its dot was an 18 px wash.
10. **The Earth sat under the SCORECARD chip**, half clipped by the top of the frame, and the
    pin progress bar's gold end tick read as a stray UI artefact.

### What changed
- **Reach is now honest**: `simulateShot` tracks the furthest point the preview ball reaches
  *along the shot line* (`previewReach`) and the readout uses that, and says **PAST THE PIN**
  instead of a number when you would sail it. (Verified: hole 1 @62% now reads 7.4 M / PAST.)
- **Camera brought in and capped.** Distance floor 11-16 → **7.6-13**, so the aim view sits at
  ~8.9 m and the lane fills the frame. Pitch got a hard **ceiling of 0.40 rad**: at 0.47 rad the
  top edge of a 54° frame falls *below* the horizon and the sky + Earth leave the picture
  entirely — a real trap for the next person who "just adds a bit of look-down". Travel now
  dollies 1.16-1.32x so the follow shot pulls back once the ball is moving.
- **Aim visuals rebuilt for contrast**: beads 0.26 → **0.62 m**, `AdditiveBlending` →
  **NormalBlending**, tint lerped 45% to white, `depthTest:false` + renderOrder 12 so a pylon
  or a wall never eats the line. Landing ring 0.4 → **0.66 m** solid, stop ring 0.9 m solid,
  power dial 1.7 → **2.4 m**. The dotted arc is now the loudest thing on the green.
- **Power panel moved to `bottom:66px`** and `body.aiming #hint` now kills the hint with
  `transition:none` — the two never overlap again.
- **The grab answers instantly**: on pointerdown the ball squashes, a ring pops off the turf
  and a soft 520→780 Hz tick plays, and the ghost hides in the same frame.
- **Regolith darkened** (`#6f6d78`→`#3d3b48` base, material `0x9a97a6`→`0x6a6778`, envMap
  0.16→0.10). The plain is now a dark basalt floor and the pastel course pops off it.
- **Ball rim light**: a new back-facing Fresnel shell (`ballRim`, 1.28x radius, additive,
  brightness rises with speed) plus a stronger glow sprite. The ball is the highest-contrast
  object in frame now.
- **Earth repositioned**: `placeEarth` is anchored to the **live camera yaw** instead of the
  lane yaw. The play camera sits 0.42 rad off the lane axis, so the old "earthrise beside the
  lane" landed 570 px right, under SCORECARD. It now sits in the clear sky band top-centre.
- **Ghost label** enlarged, made opaque, and pinned below-left of the ball.

### Still weak (honest — the next round starts here)
1. **Shards still look like lamps.** Problem 8 above is listed but *not fixed* — out of time.
   They need the halo sprite dropped, a bigger faceted core and a ground decal + light shaft.
2. **The travel camera still crops the lane.** Ball + cup + flag are always in frame, but the
   near third of the course runs off the left edge and the other half is empty regolith. The
   travel focus should be biased toward the hole centre, and the "fit 62% of the hole" floor
   weight needs re-tuning now that the distance range changed.
3. **The aim beads bunch into a white plume at low power** (a 1.4 m preview is 31 beads on top
   of each other). Bead spacing should be arc-length based, not a fixed stride.
4. **The pin progress bar's gold end tick** still reads as a stray artefact. Not touched.
5. **Message chips can overlap the Earth** ("TWO MORE" lands on the planet top-centre).
6. **Hole 1 is still free to sweep** — one straight putt takes all three shards (confirmed
   again this round: 3/3 on the first shot). Shard placement still needs to leave one off-line.
7. **No second mode** (time attack / shard rush / daily). Biggest "why keep playing" gap.
8. **Difficulty still unvalidated** — pars for 6-9 are guesses, no playtest numbers.
9. **No music**; the ambient pad + SFX only.
10. **Regolith crater tiling** is still visible up close, and the regolith is now so dark the
    "cratered grey moon surface" of the brief is barely grey — a mid-point between R05's
    lavender and this round's basalt would be better.

## History (earlier rounds, summarised)

### Iteration 9 (R05) — full playthrough polish
Compact HUD message chip instead of 42 px banners; bloom retuned down; regolith neutralised and
fogged; a camera floor so the hole is never cropped; ball contact disc + tracking ring;
**shards became a −1 stroke mulligan** (capped at one); gear perks (power/grip/rest) applied to
the shot, the live physics *and* the preview; round-end totals count only played holes + fanfare;
adaptive quality (shadow map / pixel ratio / bloom) driven by a 0.5 s fps sample.

### Iteration 8 (R04) — collectible goal + unlockable gear
MOON SHARDS placed by a platform-tile search, pickup FX + chime + persistence, sweep
celebration, six unlockable ball skins with their own trail hue, basalt horizon rocks, Earth
rebuilt and moved, opt-in sink beam.

### Iteration 7 (R03) — new content
Frost patch, bounce-pad catapult, gravity well + ground decal, sweeper arm collider, linked
wormholes; four new holes (nine total, par 30); level select with best/stars/locks; a solo-hole
result card.

### Iteration 6 — art direction
IBL, the Moon as real ground, set dressing grounded on the regolith, Earth rebuilt, pastel turf
+ plated lavender hulls + cream sand, cup as a recessed well with a pennant, paper confetti,
subsampled aim beads, tighter camera fit, redesigned HUD.

### Iteration 5 — bugs, controls, camera, game feel
Ground collider fixed; Earth as a world landmark; the Moon surface built; the camera rewritten
around one rule (ball + pin always in frame, analytic fit); the aim rebuilt in screen pixels
with a power dial and a live REACHES/PIN readout; physics retuned so a putt settles in ~2.5 s;
sand bunkers; dust VFX; new HUD.

### Iteration 4 — framing, world dressing, physics + feedback
Per-hole framing solved analytically (`laneYaw`), x-ray decor, hole 4 rebuilt with a visible
entry gate, stroke budget + scorecard fixes, dedicated menu camera.

### Iterations 1-3 — first build to camera rewrite
Moon theme, windmill / loop / mover, audio and particles; neon-lunar palette, lighting rig +
bloom, sky/stars/Earth, analytic camera fit, real shot preview; hit-stop / fov punch / squash,
`camCollideDist`, localStorage best round + per-hole stars.
