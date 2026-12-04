# golf — NOTES

## Iteration 9 (R05 — FULL PLAYTHROUGH POLISH: menu → play → win/lose → restart)

Focus this round: playthrough polish, zero console errors, steady fps, rough edges.

### The 10 worst problems seen this round (~10 screenshots: menu, hole 1 tee, aim+drag,
### shard pickup, hole 4, hole 7, hole 8, level select, scorecard, win card, hole 2 after sink)
1. **The message banner was 42 px type across the middle of the frame.** Every hole start,
   every shard and every result parked a huge white headline over the fairway for 1.5-2 s.
2. **Bloom blew everything out.** Pylons, the cup and above all the SHARDS read as lit street
   lamps; a shard pickup fired a screen-wide white blob that hid the whole course.
3. **The regolith filled the entire frame in bright lavender noise** — no black sky, no stars
   below the horizon, and the courses did not read as floating in space at all.
4. **The follow camera cropped the hole.** The fit rule was ball+pin only, so on the last
   metres the 12 m lane was cut off at the frame edges and the travel dolly zoomed to 0.82x.
5. **The ball was nearly impossible to find**: a 44 cm white sphere on pale mint turf with no
   contact shadow, and the x-ray dot was the only thing marking it.
6. **Shards had no gameplay value at all** — optional decoration, so every player ignores them.
7. **The gear was cosmetic only** (colour + trail hue), so six unlocks were wallpaper.
8. **The round-end card scored the round against the par of holes nobody played** and had no
   celebration sound; "14 STROKES · PAR 30 (-16)" was arithmetic nonsense.
9. **No adaptive quality** (2048 shadows + bloom + a 460-step preview every frame).
10. **Scorecard/end totals disagreed with each other** (TOTAL par summed all nine holes while
    the header summed the played ones), and the HUD's "YOU -3" was strokes-vs-par, not score.

### What changed
- **Message bar rebuilt as a compact HUD chip** (`#msgwrap` top 78 px, pill background, 19 px,
  `.big`/`.gold` variants). It can no longer cover the course; sink results use `.big gold`.
- **Bloom retuned** (strength 0.34→0.22, radius 0.4→0.55, threshold 0.92→0.99) and the shard
  halo cut from 0.34→0.15 with a smaller sprite, smaller pickup sparks/puffs and a weaker
  fov kick. `bloomBoost` peaks at 0.38 instead of 0.69. Props read as props again.
- **The plain is now grey and short-sighted**: base `#6f6d78`, material colour neutralised,
  normalScale 1.25→0.55, fog 46/215 → **34/150** and darker (0x1b1836), horizon haze toned
  down. Stars and black sky are back; the course pops off the ground.
- **Camera floor added**: `framingDist` now also fits 62% of the whole hole (`S.fitPts`),
  clamped 11.5-18, and the travel dolly is 0.93-1.0 instead of 0.82-1.0. Verified: the entire
  hole is in frame on 1, 2, 4, 7 and 8 while the ball rolls.
- **Ball anchoring**: a soft dark contact disc + a thin glowing tracking ring that follow the
  ball on the turf and fade out with height. The ball is findable at a glance now.
- **SHARD CREDIT — shards matter.** The first shard rolled over is a **mulligan: −1 stroke**
  off the hole's score, applied on the green (`netScore()`), shown live in the HUD
  (`SHARDS 2/3 −1`), on the scorecard (SCORE / ◆ CREDIT columns) and in the result line
  ("SHARD MULLIGAN · 3 PUTTS → SCORE 2"). **Deliberately capped at one**: with three shards on
  a par 2 the uncapped version turned every hole into a free birdie and deleted the curve —
  caught it in testing (one putt swept hole 1 for net 1). Shards 2-3 feed the sweep medal,
  stars and gear.
- **Gear now plays**: `GEARFX {power, grip, rest}` per ball, applied through a single
  `shotSpeed()` helper used by the shot, the live physics *and* the aim preview (so the dotted
  arc stays honest), ice drag `/grip`, and `ob.rest * rest` on every bounce. The picker shows
  each perk ("+35% ICE GRIP", "+30% BOUNCE", "MOON-PROOF").
- **Round end**: totals now count only played holes (par and stroke count together), the title
  says "UNDER PAR · 14 STROKES OVER 5 HOLES", and a five-note fanfare + flash + bloom punch
  plays over the confetti.
- **Adaptive quality**: fps is sampled every 0.5 s; below 42 it drops to a 1024 shadow map and
  then 1x pixel ratio + no bloom, and climbs back after 6 s of 57+ fps.
- HUD `YOU` → `PUTTS`, and its +/- badge now reflects the mulligan-corrected score.
- Start-screen copy explains the mulligan and the ball perks.

### Still weak (honest — the next round starts here)
1. **Hole 1 is far too easy to sweep**: one straight putt collects all three shards because
   they sit on the centre line. Placement should push at least one shard off the obvious line.
2. **No second mode.** Still only "play the nine holes" — no time attack, no shard-rush, no
   seeded daily. This is the biggest remaining "why keep playing" gap.
3. **The regolith craters read as repeating soft donuts** at mid distance; the maria layer
   helps but the tiling is still visible if you look.
4. **The ball is still small.** The contact ring helps, but a slight size/material change (or
   a stronger rim light) would make it the clear hero of every frame.
5. **Difficulty is still unvalidated.** Pars for 6-9 are guesses and no playtest numbers exist.
6. **No music** — ambient pad + SFX only.
7. **The camera floor is a constant**, so short holes now sit a little further back than they
   need to; a per-hole fit weight would be better.
8. **The mulligan is invisible until the green.** A "SCORE IF YOU SINK NOW: 1" line in the HUD
   would make the stake legible while you are still putting.
9. **Adaptive quality is untested** on real hardware (headless Chrome holds 60).
10. **Holes 6-9 are still long rectangles** with props in them; only 2, 5, 8 and 9 have islands.

---

## History (earlier rounds, summarised)

### Iteration 8 (R04) — a collectible goal on every hole + unlockable gear
MOON SHARDS placed by a platform-tile search (never inside a wall/hazard, one per island),
pickup FX + chime + persistence (`sh` in `moongolf-prog`), sweep celebration, six unlockable
ball skins with their own trail hue, horizon rocks rebuilt as dark basalt slabs, Earth 1.5x
and top-centre, sink beam made opt-in.

### Iteration 7 (R03) — new content
Frost patch, tuned bounce-pad catapult, gravity well with a ground decal, sweeper arm collider,
linked wormholes; four new holes (6 FROST RUN, 7 SINGULARITY, 8 CHAIN REACTION, 9 WORMHOLE
NINE — nine holes, par 30); level select with per-hole best/stars/locks; a solo-hole result card.

### Iteration 6 — art direction: lighting, materials, colour, set dressing, HUD
Image-based lighting, the Moon as real ground, set dressing grounded on the regolith, Earth
rebuilt, pastel turf + plated lavender hulls + cream sand, cup as a recessed well with a
pennant, paper confetti, subsampled aim beads, tighter camera fit, redesigned HUD.

### Iteration 5 — bugs, controls, camera, game feel
Ground collider fixed; Earth as a world landmark; the Moon surface built; the camera rewritten
around one rule (ball + pin always in frame, analytic fit); the aim rebuilt in screen pixels
with a power dial and a live REACHES/PIN readout; physics retuned so a putt settles in ~2.5 s;
sand bunkers; dust VFX; new HUD.

### Iteration 4 — framing, world dressing, physics + feedback
Per-hole framing solved analytically (`laneYaw`), x-ray decor, hole 4 rebuilt with a visible
entry gate, stroke budget + scorecard fixes, dedicated menu camera.

### Iteration 3 — camera rewrite, juice, replay depth
`camCollideDist`, hit-stop / fov punch / squash, multi-bounce preview, loop fixed, localStorage
best round + per-hole stars, hole 2 and 5 readability, near-miss feedback.

### Iteration 2 — art direction, camera, feedback
Neon-lunar palette, turf/hull textures, lighting rig + bloom, sky/stars/nebula/Earth, analytic
camera fit, real shot preview, cup + pin marker, windmill rebuilt, physics refactor, new HUD.

### Iteration 1 — first build
Moon theme, 5 holes, windmill / loop / mover, audio and particles.
