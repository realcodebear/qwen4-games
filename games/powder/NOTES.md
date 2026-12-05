# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, grind steel rails, thread the slalom
gates, eat the FLOW ORB lines, clear three SECTOR CHECKPOINTS, fight the crosswind, and either
beat the clock or DUEL a rival rider to the flag. **14 mountains**, one new idea each.

- Hook in 10 s: one click and you are already at 110 km/h with snow spraying off the board.
- Loop: gate (+250) + orb (+90, +400 per clear line) + ring (+200/+350) + rail grind
  (280 pts/s, centred = 1.5x) + boost (+120) + powder (+150) + checkpoint (+400, +9 s)
  + trick score vs countdown; bail = tumble + −4 s; 3 bonus objectives; **S/A/B/C/D/F RUN RANK**,
  1–3 stars, best score AND best time per mountain, career score; `#all`, `#lvlN`, `#duel`,
  `DBG.start(i)`, `DBG.grindTest(i)`, `window.tp(z)`, `DBG.orbs`, `DBG.cps`.
- **Modes**: SOLO RUN, and **⚔ DUEL** — a named rival races you; beat them for +1500.
- Controls: ←/→ carve, ↑ tuck, SPACE hold=ollie, air ←/→ spin, ↑/↓ flip, SHIFT grab, R restart,
  Esc/P pause.

## Round history (condensed)
- **R0** first build. **R1** feel rewrite (carve model, chase cam, landing grades, chain, audio).
- **R2** art direction — per-mountain light rig, sky, procedural snow, rebuilt rider, glass HUD.
- **R3** content — 9 mountains, logs, blue ice, air rings, boost strips, avalanche chaser.
- **R4** contrast + depth — hard sun rig, baked snow shading, 3 bonus objectives, chain pill, music.
- **R5/R6** framing, gate lines, shadow-camera bug, real pause. **R7** sky repainted, bloom, split-tone.
- **R8** rails + 3 mountains (12). **R9** rail balance mini-game, piste-map markers, snowcats.
- **R10** three terrain octaves, tighter cam, cliff bands, boundary ribbon, lengths ×1.55.
- **R11** slope-aligned props, quadratic-drag speed model, one-click RIDE.
- **R12** granite baked into the mesh, warm/cool snow, HUD pass.
- **R13** ⚔ DUEL mode, CROSSWIND bands, 2 more mountains (14), gate fade retuned, log crash fix.
- **R14** FLOW ORBS, SECTOR CHECKPOINTS, RUN RANK, slalom combi sections.
- **R15** snow was beige sand → real snow; fog pulled back; forest repainted; gates rebuilt;
  start screen condensed.

## R16 (this round) — BUGS, CONTROLS, CAMERA, GAME FEEL

### The 10 worst problems I saw (16 screenshots: menu, first 10 s, carve, tuck, ollie, spin,
### grab, night level, level select, win panel)
1. **The rider was a giant red blob 30 % of the frame height, dead centre**, hiding the line,
   the landing and every gate. `dist 4.5 / h 2.62 / scale 1.3` after 15 rounds of "tighter cam".
2. **The body never moved.** Every frame the rider was frozen in the modelled stance — the
   "arms" were one capsule rotated 63° outward with a floating blue ball at the end, i.e. a
   permanent T-pose. No tuck, no carve lean, no ollie charge, no grab, no landing reaction.
3. **The off-piste banks rendered as near-black navy walls** and were ~40 % of every frame.
   Cause measured, not guessed: `hemi.intensity 0.23` + `toneMappingExposure 0.82` on top of an
   already-baked `cShade 0x6f96d8 / cDeep 0x27427f`. Double-darkened = painted cardboard.
4. **There was almost no air time.** Mountain 1 had 3 kickers over 900 m and all 3 sat 9 m off
   the racing line, so a normal run never left the ground — the entire trick economy, the chain
   and the "6 TRICKS" bonus were invisible in the first minute. (R15 admitted this had never
   been tested; it is worse than "untuned", it was unreachable.)
5. **The horizon was an empty gradient.** R10/R12 deliberately pushed every ridge out of the
   fall line, so the middle third of the frame had no silhouette and no depth at all.
6. **The gate line was a screen-wide pink rainbow arch.** A 40 m additive stripe lying at a
   grazing angle to a 3 m camera, with bloom, painted a pink smear over the whole piste on
   every gate pass.
7. **The next-gate beacon was a 200 px lollipop**: octahedron + halo + a 5.2 m additive light
   column straight down the middle of the frame.
8. **The trees were still mint plastic.** Debugged properly this time (forced `setRGB(1,0,0)`,
   confirmed the instance colour reaches the shader): the colour was fine, but the grade pass's
   `uLift .55` raises every dark value ~⅓ of the frame range, so a "dark spruce" albedo lands
   on screen as mid mint. Fifteen rounds had been tuning an HSL that the grade was erasing.
9. **HUD collisions**: the `BONUS OBJECTIVES` label sat half-under the level chip all run; the
   level-select stat header wrapped onto two lines ("· 3 CP" alone) on top of the thumbnail;
   world-space score pops projected onto the control-hint bar at the bottom.
10. **Nothing reacted to the player.** Tucking changed a number and nothing else; landing had no
    body or camera response; the FOV only ever widened with speed.

### What I changed
- **CAMERA + RIDER SCALE (fixes 1).** `dist 4.5 → 5.6`, `h 2.62 → 3.05`, look-ahead `9 → 11 m`,
  rider `scale 1.3 → 1.15`. The rider is now ~20 % of the frame and the corridor, the landing
  and the gates are all visible. This is the change that makes the first 10 seconds work.
- **NEW `poseRider()` (fixes 2).** A real pose system: shoulder + elbow groups (rebuilt as
  upper arm → forearm → mitt, with shoulder pads), driven per-frame from tuck / ollie charge /
  air / grab / carve-lean, plus a sinking `rLean`, a knee crouch, torso hunch and a speed-whipping
  scarf. Landing now buckles the knees (`_landSquash`) and punches the camera.
- **LIGHTING MEASURED AND FIXED (fixes 3).** `hemi.intensity 0.23 → 0.58`, sky fill 0x5f93e0 →
  0x8fbcf5, exposure 0.82 → 0.95, `cShade → 0x8db2ea`, `cDeep → 0x4668b0`. Shadowed snow is now
  blue snow in shade. Applies to every mountain at once.
- **KICKERS (fixes 4).** Count ×1.7 + 1, and every third one sits ON the fall line. A run now
  gets air every ~8–20 s; verified a BS 180 and an FS 360 scored and landed.
- **VALLEY HEAD RIDGE (fixes 5).** A wide, low, heavily-hazed silhouette band of 16 massifs at
  1.5–2.4 km down the fall line — atmosphere, not party hats.
- **GATE LINE + BEACON (fixes 6, 7).** The line is now `gap + 2.4 m` wide (was piste width) at
  .34 opacity; the beacon shaft is gone and the diamond/halo shrank by a third.
- **TREES (fixes 8).** Hue .34, sat .30, lightness .030 — dark enough to survive `uLift`. The
  forest now reads as blue-green alpine spruce and lets the snow carry the frame.
- **HUD (fixes 9).** Bonus column dropped to y=96; card stat header is one nowrap line pinned to
  the bottom of the thumbnail; score pops clamped into the playable band.
- **GAME FEEL (fixes 10).** Tuck now pushes the FOV out on its own (`tuckFov`, +5.5°) so you feel
  it without reading the speedo; landings add `camKick` + a spray burst.
- **Verified**: menu → level select → carve → tuck (107–135 km/h) → charged ollie → spin +
  landing score → gate pass → win panel (2★ B rank) → night mountain 9 at 135 km/h.
  **Zero console errors in every run, 60 fps.**

### Still weak (be honest — R17 starts here)
- **The kickers still read as blank white wedges** at speed — no lip, no shadowed underside.
  Now that you actually hit them, this is the most visible remaining art problem.
- **The piste floor is a big blank white sheet** in the bottom third of the frame. No tracks,
  no corduroy read, no bumps. The camera is high enough now that this is obvious.
- **`uLift .55` is still fighting the whole art direction.** Every "dark" decision the file has
  ever made is being erased by the grade. R17 should attack the grade itself instead of
  pre-compensating each material.
- **No charge meter on the ollie.** The crouch is the only feedback; you cannot tell a tap from
  a full charge until you are already in the air.
- **The trick economy is still untuned against a human.** Two tricks were scored in testing;
  star thresholds and the rank curve have never met a real player.
- **The finish banner fills the top of the screen on the win panel** (the camera ends up inside
  it). The panel is fine but the background looks broken.
- **No touch/gamepad support, no settings, no fps counter.** Duel is still visually thin
  (no 3-D name tag, no rival trail). Mountain 14 is still very dark.
- **Gates ghost from 9 m**, so at high speed the structure vanishes just as you arrive; the
  beacon diamond and snow chevron carry the read but a mid-distance silhouette would be better.
