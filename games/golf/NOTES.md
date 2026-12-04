# golf — NOTES

## Iteration 6 (R02 — art direction: lighting, materials, colour, set dressing, HUD)

Focus this round: **nothing may look placeholder, flat or debug-like.**

### The 10 worst problems found by playing (~45 screenshots, all 5 holes)
0. **A permanent white blob sat at the world origin on every hole.** `puffs.update(dt)` was
   never called in the frame loop, so the first dust burst set `count = 240` while every
   instance matrix was still identity — 240 one-metre additive white boxes stacked at (0,0,0).
   It looked like a lighting bug and survived three wrong hypotheses before I bisected the
   scene graph object by object. Fixed, and every particle pool now parks its instances
   off-screen at construction so a missing update can never resurrect it.
1. **The regolith was near-black navy**, so "courses floating above a cratered grey moon"
   read as "green slabs in a purple void". The plain never registered as ground.
2. **Every prop floated in mid-air.** `sceneryNdc()` placed scenery at a fixed *depth along
   the camera ray* — 20 m above the plain — so the habitat, the rocket and the solar farm hung
   in space with nothing under them. This was the single biggest "debug" tell.
3. **The gate arch was the largest object on every hole** and stood in the middle of the
   fairway, blocking the line to the pin and hiding the windmill on hole 3 and the loop on 4.
4. **The Earth was a pale grey-green beach ball**, cut in half by the frame edge, with no
   continents, no phase and no atmosphere. On holes 3-5 it was *entirely hidden behind the
   lunar horizon* (it was placed with a screen-space solve from the course centre, and the
   camera then moved).
5. **Stars and dust motes were hard 1-3 px squares** (untextured `PointsMaterial`). They read
   as a rendering artefact scattered over the sky.
6. **All materials were flat plastic**: no environment map, no normals, near-black hulls.
   Platforms were "a black box with a green lid"; metals had nothing to reflect.
7. **The turf was a saturated tournament green with hard chessboard stripes** — the brief asks
   for soft pastel, and the stripes looked like a placeholder checker.
8. **The cup was a yellow smear**: a wide gold cone, a gold cone "pin marker" that read as a
   debug glyph, and a tiny flag. The sink celebration was a white blowout that erased the cup.
9. **The sand traps were mustard ellipses** (cheese holes) and the crater "rims" were giant
   white plastic half-pipes lying on the plain.
10. **The HUD was a stack of grey chips** with no hierarchy, and the framing left ~40 % of the
    frame as empty void.

### What changed
- **Image-based lighting.** A hand-painted lunar equirect (black sky, bright regolith floor,
  one hard sun + cool earthshine) → `PMREMGenerator` → `scene.environment`. Every metal and
  ceramic surface now has real reflections. Lighting rig re-balanced: warm low key, cool sky
  fill, pink regolith bounce from below (the undersides are no longer black), cyan rim.
- **The Moon is ground again.** Lighter, warmer regolith, tighter crater tiling with a real
  normal map, `maria` (huge basalt patches) laid over the whole plain to break the tiling and
  give scale, plain raised from −30 to −21 m, fog matched to a brighter horizon, a haze
  cylinder so the disc edge melts into the sky, and a soft contact shadow + anti-grav glow
  ring under every course.
- **Set dressing rebuilt and grounded.** New `sceneryGround()` solves the screen position but
  drops the prop onto the regolith plane and turns it to face the course. Props rewritten:
  ribbed habitat dome with lit windows and an airlock, gold-foil **lander** (replaces the
  "lipstick rocket"), solar farm, lattice relay tower with a beacon. Boulders are now tilted
  faceted clusters; the plastic crater pipes are gone.
- **The arch is gone.** Replaced by a low `startGate()` straddling the lane *at the tee*, out
  of the play line, plus `turfDressing()` floor lights so a long green is never a bare slab.
- **Earth rebuilt**: real ocean/continent/desert/ice texture, a separate drifting cloud shell
  with its own terminator shader, an additive atmosphere shell, city lights on the night side,
  a side-on sun so it shows a phase — and it is placed by a **fixed world direction** just
  above the lunar horizon, so it is an earthrise from every camera on every hole.
- **Palette moved to the brief**: pastel mint turf (soft blurred mow bands, hex weave, fibre
  bump), lavender-grey plated hulls with bevelled panels + rivet normals, pale ceramic kerbs
  with a light inlay that wraps the platform, cream sand with wind ripples and pebble lips.
- **Stars/dust/beads** all use soft round sprites; nine hero stars carry a cross flare.
- **Cup rebuilt**: recessed well you can see into, chrome collar, tall pole, a crescent-and-
  stars pennant that waves, a *thin* beacon and a spinning crystal marker.
- **Confetti is paper now** (NormalBlending, not additive) — the sink no longer blows out —
  and the celebration camera is a locked centred shot of cup + flag instead of an off-centre
  two-point fit.
- **Aim preview** is subsampled billboard beads (they used to merge into one solid white beam)
  with a pulsing head, and the windmill got painted blades, glowing tips and a turf danger band.
- **Dust motes and moon-dust puffs actually work now** (see problem 0): puffs on every bounce,
  sand spray in the traps, and the motes teleport away from the lens instead of blowing up
  into a screen-filling sprite.
- **Camera** tightened (fit margin 0.62→0.70, min 8 m): the course fills the frame instead of
  leaving dead void. **HUD** redesigned: big hole number, par / you (+-delta) / round / max,
  a pin-distance meter with a gold target tick.

Verified by playing: menu → tee off → drag putt → sink → scorecard → win panel → restart, plus
every hole entered directly and `?aim&pow` preview shots. 60 fps, zero console errors.

### Still weak (honest — the next round starts here)
1. **Hole 5 "FLOAT HOME" is still the worst-composed hole**: three greens at similar heights
   read as one cluttered mass and the ferry is hard to pick out. It needs a rebuild (bigger
   height separation, the ferry given its own lit frame), not a re-skin.
2. **The regolith still tiles visibly** when you orbit low — one 512 px crater texture at
   repeat 9. A second, larger detail layer would fix it.
3. **Props are static and small on the horizon.** They ground the scene but they are not
   *landmarks*: no blinking runway lights, no rover, nothing that moves or draws the eye.
4. **The Earth is still only ~60 px across** and sits behind the scorecard panel on some holes.
   It should be a genuine focal point (bigger, or a second moonlet for balance).
5. **No adaptive quality.** 2048 shadows + bloom + a 460-step preview per frame; nothing
   degrades on a weak device.
6. **The ball is still hard to read** on the pale mint turf at a distance (white on cream).
   A darker seam or a stronger contact shadow would help.
7. **Per-hole best scores are still not stored** — only the whole round.
8. **The sink is better but still not a "drop"**: the ball scales away rather than falling
   into the well.
9. **No music**, just a pad plus SFX.
10. **Difficulty is still untested by a real player** (pars, ferry phase, loop entry speed).

---

## History (earlier rounds, summarised)

### Iteration 5 — bugs, controls, camera, game feel
Ground collider fixed (the ball sank 16 cm into the turf); the Earth re-anchored as a world
landmark; the Moon surface built; the camera rewritten around one rule (ball + pin always in
frame, analytic fit); the aim rebuilt in screen pixels with a power dial at the ball and a
live "REACHES / PIN" readout; physics retuned so a putt settles in ~2.5 s; sand bunkers
added; the sink toned down; hole 5 rebuilt; dust VFX; new HUD. Its own weak list is above.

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
