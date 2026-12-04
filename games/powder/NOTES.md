# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers and chain spins/flips/grabs through slalom gates to hit the
star target before the timer dies. 6 mountains: open piste -> pine alley -> kicker park ->
foggy whiteout -> narrow tree chute -> night moonlight run.

- Hook in 10 s: you are already at 100 km/h with snow spraying off the board.
- Loop: gate line (+250) + trick score vs countdown; bail = tumble + -4 s; 1-3 stars from score
  targets + time bonus, best saved per mountain, `#all` unlocks, `#lvlN` / `#lvlNnear` debug hooks.
- Controls: <-/-> carve (board angle vs travel angle), ^ tuck, SPACE hold=ollie, in the air
  <-/-> spin, ^/v flip, SHIFT grab, R restart, Esc menu.

## Round history
- **R0 (factory)**: first build — heightfield mountain, instanced pines/rocks, slalom gates,
  kickers, ollie+air trick model, pooled particles, full menu/level-select/save shell.
- **R1 (this round)**: full feel + look rewrite. Details below.

## R1 — the 10 worst problems found, and what I did
1. **The mountain looked like sand dunes** (beige snow, no blue, washed out). -> New snow
   pipeline: procedural corduroy+mottle canvas texture (3.2 m tile), cool white vertex colours,
   blue off-piste, low sun for raking light, hemi/fill balance, exposure .92, per-level sky dome
   (canvas gradient, deeper blue up top), broad terrain rolls for form.
2. **Trees/rocks were ghosts while riding** — collision was only checked in the AIR branch, so
   you rode straight through every tree on the ground; collider radii were also random and
   unrelated to the drawn tree. -> one `hitObstacle()` for both states, radius from the actual
   instance scale, 2.2 s invulnerability + blink after a crash.
3. **Camera was a spectator cam**: high, far, tiny rider, 40 % empty sky, broken horizon when
   carving. -> chase cam tied to the *travel* angle, look direction blended toward the fall line,
   camera position blended too, mild roll from the carve angle, terrain clamp, FOV 62->82 with
   speed plus a kick on perfect landings.
4. **Zero speed feedback.** -> carve spray driven by slide+speed (rooster tail), pooled carve
   ribbon left in the snow, additive speed streaks hugging the snow, CSS speed vignette, FOV.
5. **Air control was a floaty mess** (2 s hang, any spin angle, a hard 62 deg cliff). -> gravity
   25, faster spin ramp, release-damps-fast, snap assist toward the nearest 180/360, landing
   grades PERFECT / GOOD / SKETCHY(speed scrub, chain -1) / BAIL, skater names
   (FS/BS 540, DOUBLE CORK, MELON GRAB, CHRIST AIR...) with air-time points and a chain multiplier.
6. **HUD was cluttered and told you nothing.** -> progress rail with gate ticks (green/red) and a
   rider dot, score chip with the 2-star target + star pips, speed bar, off-screen next-gate
   arrow, air-trick readout with live points/air time, hint fades after 9 s, no more text overlap.
7. **Gates were unreadable** (thin poles in a beige field). -> fat poles + caps + flags, a panel,
   a chevron decal on the snow, a floating beacon over the *next* gate, sparkle burst + ring on
   pass, "MISSED GATE" call-out; gates now also register when you fly over them (prevZ bug).
8. **Menus were near-black.** -> slow cinematic fly-by camera down the mountain behind a light
   blurred overlay, level cards with per-level sky/snow previews, stars and score targets.
9. **Night was unplayable-dark** and the sky canvas was 64 px wide so stars stretched into white
   smears across the whole sky. -> 1024 px sky (real stars + moon), brighter night hemi, moonlight
   fill, player light pool, gate beacons glow, smaller snowflakes.
10. **Levels were 15 s long and the timer meaningless.** -> mountains are now 900-1450 m with
    10-15 gates, 3-6 kickers, powder bowls (deep snow: drag + huge spray + bonus) and mogul
    bands that pop you in the air; time bonus at the finish; targets tuned so a no-trick autopilot
    run finishes on 1 star (verified: L1 3154 vs 3400 for 2 stars, L5 chute finishable).

## What is built now
Procedural heightfield per level (rolls, banks, mogul band, powder tint baked into the terrain);
instanced snow-capped pines and rocks with fair colliders; piste edge flags every 10 m; gates,
kickers, powder bowls, start/finish arches with checkered lines; instanced distant peaks with caps;
snowfall on fog/night; rider model (board with kicked tips, bindings, jacket, goggles, trailing
scarf) with lean/squash/tumble; 3 pooled shader particle systems, carve ribbon, speed streaks,
expanding rings, floating score pops; camera shake, hit-stop, red vignette; Web Audio wind/carve
noise + jump/land/gate/perfect/crash/win cues; start screen, level select with stars/locks/best,
win/lose panel, localStorage, R restart, Esc menu, `#all`.

## Still weak (be honest — next round starts here)
- **Trick scoring is untested against a real human.** Numbers came from scripted runs; a good
  player may farm 900s. Needs a tuning pass (maybe diminishing returns per trick type).
- **The snow surface is still smooth plastic.** No powder sparkle, no wind-drift shapes, no
  shadowing detail on the near snow; a normal/parallax map or a sparkle shader would help a lot.
- **No half-pipe / wall ride / rail** — every level is the same open slope with things on it.
  The chute and moguls are the only structural variety.
- **Camera can still bury the rider** on a hard carve into a bank (the terrain clamp is per-frame,
  not predictive) and it never looks back at the rider during a big air.
- **Landing grades are still guesswork for the player**: there is no visual "you are X deg off"
  indicator in the air (a rotation dial or a landing shadow ring would fix it).
- **Sound is unverified by ear** (headless), and there is no music or per-level ambience.
- **No touch/gamepad controls**; keyboard only.
- Powder bowls are only a colour tint + flags — they read as "blue snow", not as deep powder.
