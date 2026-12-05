# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, grind steel rails, thread the slalom
gates, **eat the FLOW ORB lines**, clear three **SECTOR CHECKPOINTS**, fight the crosswind, and
either beat the clock or **DUEL a rival rider to the flag**. **14 mountains**, one new idea each.

- Hook in 10 s: one click and you are already at 120 km/h with snow spraying off the board.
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
- **R5/R6** framing, gate lines, shadow-camera bug, real pause. **R7** sky repainted, bloom 5.2,
  split-tone grade, trees, chairlift.
- **R8** rails + 3 mountains (12). **R9** rail balance mini-game, piste-map markers, snowcats.
- **R10** three terrain octaves, tighter cam, cliff bands, boundary ribbon, lengths ×1.55.
- **R11** slope-aligned props, quadratic-drag speed model, one-click RIDE.
- **R12** art direction — hard freeze fixed, granite baked into the mesh, warm/cool snow, HUD pass.
- **R13** ⚔ DUEL mode, CROSSWIND bands, 2 more mountains (14), gate fade retuned, log crash fix.
- **R14** FLOW ORBS, SECTOR CHECKPOINTS, RUN RANK, slalom combi sections, tree repaint attempt.

## R15 (this round) — FULL PLAYTHROUGH POLISH: the mountain finally looks like SNOW

### The 10 worst problems I saw (13 screenshots, start screen → win panel → time-up panel)
1. **The snow was BEIGE SAND.** Lit vertex colour `0xfffdf3` × a saturated amber key (6.4,
   `0xffe6c6`) × a highlight grade tint of (1,.945,.855) × ACES = a cream/desert piste. Eleven
   rounds of "art direction" had been fighting this and never measured the result.
2. **The trees were mint-green plastic lollipops.** Hue .455 is *teal*, three snow shelves each
   read as white plates pinned to the cone, and the same silhouette/hue repeated on all 14
   mountains. R14's "repaint" only changed the lightness, not the hue, so nothing changed.
3. **The fog ate the whole mid-ground.** Near plane at 120 m meant everything past the first
   kicker dissolved into a pale wash and the valley had no depth or horizon.
4. **Gate poles were 1 m wide salmon pillars.** The pole was the gate colour with an emissive
   wash, and the dark base collar was left out of `fadeMats` — so a passed gate left two opaque
   cones in frame after everything else had ghosted.
5. **A checkpoint fired THREE call-outs at once** — a two-line `showMsg`, a `landMsg` and a
   world-space pop — stacking into an unreadable gold column straight down the middle of the
   screen at 120 km/h.
6. **An uneaten flow orb 2 m from the lens was a 300 px flat cyan hexagon** across the rider.
7. **The additive gate line was 16 m wider than the piste** at .42 opacity; seen from the low
   chase camera it smeared into a screen-wide coloured band lying across both hillsides.
8. **The start screen was a wall of text.** Eight dense lines, the bottom three at #7ea3d4 on a
   bright snow slope (unreadable), and the career line repeated the flow-orb/checkpoint copy
   that was already in the paragraph above it.
9. **The whole UI sat on a bright, busy background** with no scrim and no text shadow.
10. **Nothing had been played end-to-end in this state** — the last verified full run was R14,
    and the file had never been checked for the `night is not defined` class of typo.

### What I changed
- **SNOW IS SNOW NOW.** Lit vertex colour → cool blue-white `0xf4faff`, shade `0x6f96d8`; the
  sun is lerped 45 % toward white and dropped 6.4 → 5.6; the highlight grade tint is now
  (1,.988,.972) — essentially neutral — and the *cool* side does the colour work at (.79,.915,1).
  The piste reads as sunlit snow with blue shadows instead of a beach. This is the single
  biggest change in the file's history and it fixes every screenshot at once.
- **FOG PULLED BACK.** Near 120 → 210 m, far 340 → 760 m (night/foggy scaled separately). The
  mid-ground keeps its form, the valley has depth, the horizon is a real distance.
- **FOREST REPAINTED PROPERLY.** Hue .455 → **.365 ± .045** (real blue-green spruce), lightness
  .118 → .072 ± .038, snow shelves cut from three per tree to the top two and made thinner. The
  trees are now dark conifers that let the snow carry the frame.
- **GATE REBUILT FOR THE NEAR FIELD.** Poles are dark steel (`0x2c3a55`, metalness .35) with a
  shorter, thinner coloured band; pole height 5.2 → 4.4 m; the base collar is smaller **and is
  now in `fadeMats`** so it ghosts with the rest of the gate.
- **ONE CHECKPOINT CALL.** `SECTOR n CLEARED  +400 · +9s` — a single line, 1.15 s. (HOME STRETCH
  still fires on sector 3, replacing it.)
- **ORBS SHRINK INSIDE 9 m** (scale ramp 2.6 → 9 m applied to the gem, its halo and its ground
  ring) so the line reads from 80 m and never buries the rider.
- **GATE LINE NARROWED** to piste width and softened (.62 → .40 base).
- **SCREEN-WIDE COLOUR BANDS KILLED.** The real cause was not the snow line: the 14 m banner and
  the additive curtain of a gate are still a 900 px translucent slab at 25 m, so every gate pass
  laid a purple/pink band over the whole frame. The gate ghost curve now runs 55 m → 15 m (was
  30 → 8) and the checkpoint gantry 50 → 14. Confirmed clean over four consecutive frames.
- **SCORE POP-UPS** are now gold, 26/38 px and punch in with a scale keyframe instead of drifting
  up as flat grey text.
- **START SCREEN CONDENSED** — the duel paragraph is one line, the flow-orb/checkpoint copy moved
  into the intro paragraph where it belongs, the career line now only says what to chase, the
  scrim is darker (`.30 → .76`) with a 1.5 px blur and every `<p>` has a text shadow.
- **Verified end to end**: menu → level select → 1395 m run → 15/15 gates → S rank win panel →
  time-up F panel → restart. **61 fps, zero console errors.**

### Still weak (be honest — R16 starts here)
- **The rider is still a red blob.** A rounded-box torso, a ball head, ball hands and a flat slab
  board, ~110 px tall dead-centre in frame. It is now the single worst thing on screen and it has
  survived 15 rounds. Needs a real rebuild: tucked stance, visible limbs, jacket/pants/helmet/
  goggle colour separation, and the camera pulled back and up ~15 % so the rider stops covering
  the line.
- **No trick has ever been performed in a test.** Every run in this file's history is `DBG.auto`,
  which never tricks — so the trick economy, the chain, the star thresholds and the rank curve are
  STILL untuned against a human. This is the biggest unknown left in the game.
- **The finish/start banners show mirrored lettering** on the face the rider actually sees (the
  double-sided plane is not texture-flipped).
- **Kickerts read as blank white wedges** with no lip, edge or shading — at speed they look like
  folded paper, not a jump.
- **The world still ends in sky.** Beyond the banks there are no distant peaks, so the horizon is
  a V of empty gradient. A baked ridge silhouette ring would fix it cheaply.
- **The clock is still generous**: the auto-run finishes with 40 s left, so TIME UP is nearly
  unreachable and the +9 s checkpoints are a bonus, not a lifeline.
- **Level-select cards**: the stat header (gates · m · s · CP) still sits on top of the thumbnail
  and is cramped; the duel mode is not shown on the cards at all.
- **Duel is still visually thin** (R13 carry-over): no 3-D name tag, no rival trail, no "passed!"
  moment.
- **No touch/gamepad support, no settings, no fps counter. Mountain 14 is still very dark.**
- Ghosting the gates from 55 m means you now lose the gate *structure* earlier; the beacon diamond
  and the snow chevron carry the read, but a mid-distance gate silhouette would be nicer.
