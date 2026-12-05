# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, **grind the steel rails**, thread the
slalom gates and hit the star target before the timer dies. **12 mountains**, one new idea each,
plus 3 bonus objectives per run.

- Hook in 10 s: already at 122 km/h with snow spraying off the board.
- Loop: gate (+250) + ring (+200/+350) + **rail grind (280 pts/s + RAIL OUT bonus)** + boost (+120)
  + powder (+150) + trick score vs countdown; bail = tumble + −4 s; bonus objectives
  (+500…+900, NO BAILS resolved at the flag); 1–3 stars, CLEAN RUN badge, best per mountain;
  `#all`, `#lvlN`, `DBG.start(i)`, `window.tp(z)`, `DBG.grindTest(i)`.
- Controls: ←/→ carve, ↑ tuck, SPACE hold=ollie, air ←/→ spin, ↑/↓ flip, SHIFT grab, R restart,
  Esc/P pause.

## Round history (condensed)
- **R0** first build. **R1** feel rewrite (carve model, chase cam, landing grades, chain, audio).
- **R2** art direction — per-mountain light rig, sky, procedural snow, rebuilt rider, glass HUD.
- **R3** content — 9 mountains, logs, blue ice, air rings, boost strips, avalanche chaser.
- **R4** contrast + depth — hard sun rig, baked snow shading, avalanche mirror, landing ring,
  3 bonus objectives, chain pill, procedural music.
- **R5** playthrough polish — framing, gates with a line on the terrain, NO BAILS at endRun(),
  real thumbnails, camera can't clip trees.
- **R6** bugs/camera/feel — shadow camera was never `updateProjectionMatrix()`d (the game had
  almost no shadows); camera rebuilt; air retuned; real pause; end card fixed.
- **R7** art direction — sky repainted (it had been painted with 10× the canvas area of cloud),
  bloom threshold 1.85→5.2 so the snow stopped blooming, split-tone film grade, hard warm key +
  cool fill, trees rebuilt (5 tiers, trunks, contact-shadow discs), chairlift added, fog and
  far massifs pulled back, gates slimmed.

## R8 (this round) — NEW CONTENT + the bugs the screenshots exposed

### The 10 worst problems (21 screenshots: menu, select, lvl 1/3/6/8/9/11, carve, air, grind, crash)
1. **A 34 m orange PIPE ran down the middle of every Log-Jam-style mountain.** The log hazard
   stripe had `rotation.z = rotation.y = 90°`; the second rotation pointed the cylinder's axis
   down the FALL LINE instead of across the piste. It was the giant orange triangle in half of
   every screenshot of the last three rounds and nobody had identified it.
2. **The "luminous gate line" never rendered on a single frame.** R5 built it, pinned it to the
   terrain, animated its opacity every frame — and left `line.visible=false` forever. It is the
   only thing that tells you which line to hit.
3. **Snowfall was 40 px white bokeh discs.** `PointsMaterial.size .11` with size-attenuation and
   flakes free to drift 1 m from the lens. Whiteout/night/moonlight levels looked like a camera
   out of focus.
4. **Gate poles still filled the frame.** A 3.9 m pole passing 3 m from the chase camera ate a
   third of the screen, worst during a crash when the camera stops moving.
5. **The crash cam ended up INSIDE the thing you hit** — the rider vanished behind a gate post or
   a flag and you could not see what killed you.
6. **Every bail washed the screen red-pink for 600 ms.** `#hurt` was a .5-alpha radial over 42 %
   of the frame with a .25 s fade, so the moonlight and avalanche mountains looked magenta.
7. **Nothing new had shipped since R3.** 9 mountains were the same 6 props in different counts;
   the "new idea" of a mountain was a colour change.
8. **The rails I added in this round flew off into the sky.** A tube set at ONE height over a
   20 m span on a .35 slope is 7 m above the snow at the far end.
9. **Rails rendered almost black** — `metalness .85` with no environment map in the scene.
10. **The level-intro bar sat on top of the controls hint** at the bottom of the screen.

### What I changed
- **NEW MECHANIC: RAILS.** Steel tubes 1.5 m above the snow, tilted onto the fall line, on legs
  that reach the terrain, with a cyan beacon and entry chevrons. Land on one coming down and you
  LOCK ON: the board snaps to the tube, a score ticker runs (280 pts/s), sparks and mist fly off
  the contact point, and at the end you pop off with **RAIL OUT +points**, a trick, a chain step
  and a ring burst. New `ALL RAILS` bonus objective (+800) that jumps the queue on rail levels.
  Rails are placed 13 m past a kicker whenever one exists, so a grind line is always set up.
- **3 NEW MOUNTAINS (12 total, 36 stars):** **10. Glade Run** (trees *inside* the piste, narrow
  16 m corridor, 5 logs, 3 rails), **11. Rail Yard** (6 kickers, 5 rails, the rail level),
  **12. Storm Pass** (night + whiteout + avalanche + 5 ice + 4 rails — the finale).
  Level select, ranks and the star totals are computed from `LEVELS.length`, not hardcoded.
- **The log stripe is fixed** and now wraps the trunk properly; the log finally reads as a
  fallen tree with a hazard band from 60 m out.
- **Gate line is visible**, gates fade out within 9 m of the lens, the crash cam cranes up and
  back 4 m so you always see the rider and the obstacle, snowfall is 1400 small dim flakes that
  are recycled the moment they come within 3 m of the camera, and `#hurt` is a fast thin flash.
- Test hooks kept/added: `DBG.rails`, `DBG.grindTest(i)` (verified end to end: LOCKED ON →
  RAIL OUT +376, tricks +1).

### Still weak (be honest — R9 starts here)
- **The rails are hard to *find* in play.** The beacon helps but at 122 km/h a 20 m tube is a
  blip. They need a bigger silhouette (box rail? two rails side by side?) and a HUD "rail ahead"
  marker on the progress rail.
- **Only 3 of 5 rails place** on Rail Yard — the rejection test is too strict. Placement should
  try N candidates per rail instead of one.
- **The grind is too easy and too passive**: no way to fail it, no balance mechanic, no way to
  extend it (no "press ←/→ to manual out for a bonus"). It is a free +400.
- **The banks are still smooth wedges** (carried from R7): no rock outcrops or cliff bands.
- **Difficulty is still untuned against a human.** Nobody has finished a 3-star run; gates at
  ~76 m spacing are missed in the first 5 s by a player who does not steer yet. Level 1 should
  probably teach with 3 straight gates.
- **The avalanche mirror is still not dramatic** (carried from R6).
- **No touch/gamepad support, no settings, no fps counter; perf unmeasured** with 1400 snow
  flakes + 5 tree tiers + ~900 instanced shadow discs.
- **No new obstacle type in R8** — rails are a mechanic, not a threat. A moving hazard
  (snowcat? corniced lip?) is still missing.
