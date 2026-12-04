# POWDER — alpine snowboard trick run

## Pitch
Carve a full 3D mountain, charge ollies and get launched off kickers, then chain spins/flips/grabs
through slalom gates to hit the star-score target before the timer dies. 6 mountains: open piste →
pine alley → kicker park → foggy whiteout → narrow tree chute → night moonlight run.

- **Hook in 10 s**: you are already carving at 90 km/h with snow spraying off the board.
- **Core loop**: gate line + trick score vs countdown; land a trick square = points × combo chain,
  bail = tumble + −4 s; 1–3 stars from score targets, best saved per mountain, `#all` unlocks.
- **Different from everything in the repo**: no existing game has a descent/score-attack genre,
  a trick-combo control scheme (charge → air-inputs → landing balance), or a downhill chase cam
  over rolling terrain.
- **Mistakes it avoids**: player is red-jacket + attached night light (readability); cam clamped
  above terrain (never inside hills); every hazard (trees, rocks, gates) is a big bright object
  from metre 0; goals/win/lose/stars exist from the first frame; one data source per stat (P.*);
  pooled particles with soft sprites; debug hash hooks (`#lvlN`, `near`) instead of blind timing.

## What is built
- Procedural heightfield mountain per level (seeded, vertex-tinted), instanced snow-capped pines
  and rocks with obstacle colliders, glowing kicker ramps, alternating orange/blue slalom gates
  (pass = +250 + sparkle burst, miss = combo dies), start arch + FINISH banner, distant peaks.
- Ride model: heading-based carve with speed scrub on sideways slide, tuck, wall bounce; ollie
  charge; air spin/flip/grab with inertia; landing balance check (dev > 62° = BAIL crash).
- VFX: 3 pooled shader particle systems (fine spray, soft mist, additive sparkle) with per-particle
  alpha, camera shake + 70 ms hit-stop + red vignette on crash, trick popups, combo bar, GO/10s
  banners, confetti sparkle bursts on the win, FOV kick with speed, waving gate flags, snowfall
  on fog/night levels, night player light pool, wind/carve noise audio driven by speed.
- Full shell: start screen, level select with stars/locks/best, win/lose panel (Retry/Next/Menu),
  localStorage save, R restart, Esc menu, `#all`, `#lvlN`, `#lvlNnear` test hooks.

## Still weak
- Landing balance (62°) is untuned by a real player — spins may feel harsh or free.
- No half-pipe/powder-deep zones; terrain is one open slope per level, so lines are similar.
- Trick text uses degrees, not skater names ("540" yes, "Frontside 540" no); no score multiplier
  for style mixes beyond the chain.
- Menu backdrop is the static level-1 camera under a dark overlay — could be a slow fly-by.
- No touch controls; headless runs cannot verify sound by ear.