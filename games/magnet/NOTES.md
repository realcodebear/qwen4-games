# MAGNET — Scrapyard Magnet Crane (marathon 24)

## Pitch
- **Hook (first 10 s):** you are the operator of a golden gantry crane over a sunset scrapyard.
  One Space drops the swaying electromagnet to the dirt, another hauls a hissing 300 kg axle into
  the air, and the whole load swings on the cable as you carry it to the truck. The pendulum *is*
  the character.
- **Core loop:** scan the yard -> position the gantry -> drop & grab (spark burst, clank, hit-stop)
  -> haul up (heavy loads slow you and swing wide) -> release over the glowing truck bed ->
  truck fills, horns, drives off in a smoke trail -> beat the target tonnage before the clock dies.
- **Levels:** 8 shifts with a curve — light scrap only, then container obstacles to bump-swing
  around, then escalating wind (gusts push the dangling magnet, streak particles + HUD arrow
  telegraph it), then heavier scrap mixes. 1-3 stars by time remaining, best kg saved, level select
  with locks/stars, `#all` unlocks, R instant-restart.
- **Why it is different:** no existing game has a pendulum-carry physics genre; controls are
  WASD + a 3-state magnet toggle (unique), camera is a slow 3/4 rig-follow, art is golden-hour
  rusty scrapyard (amber sky shader, teal-shadowed dirt) — closest overlap with sandcastle is one
  axis (angled view) only.
- **Mistakes avoided:** soft radial point sprites with clamped size (ghosthunt); goal + fail
  always on HUD chips with a ticking tonnage bar; the deliver zone is telegraphed by a pulsing
  green bed glow + frame from metre 0; all particles pooled (340, ring buffer, zero alloc);
  camera clamped outside geometry, beam shortened so it can never pierce the camera; every panel
  and the full grab->deliver loop verified in screenshots; DBG helpers (`st`, `go`, `tp`, `at`,
  `grab`, `win`, `lose`) made each subsystem testable in one eval.

## Built
- Gantry crane (two rails, travelling bridge, trolley, cable, electromagnet) with a rope-constraint
  pendulum magnet (3 substeps/frame, radial-velocity removal, ground clamp, container bump +
  sparks). 6 scrap types 30-320 kg, weight slows trolley and damps swing.
- Truck with pulsing glow bed, scrap-stack visuals, drive-off-with-smoke animation, horn.
- VFX: grab sparks + emissive ring, deliver confetti-burst, landing dust, heavy-load drag dust,
  wind streaks, floating +kg texts, hit-stop, camera shake, win confetti.
- Web Audio: speed-tracking motor hum, clank grab, coin deliver, thud bump, truck horn,
  win/lose jingles.

## Still weak
- Difficulty is arithmetic, not playtested by a human; level 8 (6500 kg/120 s) may be brutal.
- No pause key, no gamepad/touch; sound untested by ear (headless).
- The pendulum has no pumping mechanic (you cannot add energy with the keys) — swings always damp
  out; a W/S pump would add skill depth.
- Released items that land behind the truck cab can be awkward to re-grab from some angles.
- Truck only ever drives off at level end; a second mid-level truck swap would add variety.