# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, grind steel rails, thread the slalom
gates, eat the FLOW ORB lines, clear three SECTOR CHECKPOINTS, fight the crosswind, and either
beat the clock or DUEL a rival rider to the flag. **14 mountains**, one new idea each.

- Loop: gate (+250) + orb (+90, +400 per clear line) + ring (+200/+350) + rail grind (280 pts/s,
  centred = 1.5x) + boost (+120) + powder (+150) + checkpoint (+400, +9 s) + trick score vs
  countdown; bail = tumble + −4 s; 3 bonus objectives; **S/A/B/C/D/F RUN RANK**, 1–3 stars,
  best score AND best time per mountain, career score; `#all`, `#lvlN`, `#duel`,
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
- **R15** snow was beige sand → real snow; fog pulled back; forest repainted; gates rebuilt.
- **R16** camera/rider scale, a real `poseRider()`, lighting measured and lifted, kickers put on
  the fall line, valley-head ridge, HUD collisions, tuck FOV + landing cam kick.

## R17 (this round) — ART DIRECTION: the grade was eating the picture

### The 10 worst problems I saw (17 screenshots: menu, select, lvl 1/2/9, carve, ollie, win)
1. **Everything was milky pastel.** Measured on screen: snow and banks both sat in the 70-85 %
   luminance band. `uContrast 1.30` pivoting at .5 **and adding +.055** lifted every pixel, and
   `uLift .55` added a further third of the frame range to every dark value. The grade had been
   *undoing* fifteen rounds of art direction.
2. **The piste floor was a blank white sheet** in the bottom third — and worse, the corduroy
   (17 grooves per 3.2 m tile, `normalScale .85`) aliased into a **denim / moiré weave** over the
   whole floor. It read as printed fabric, not snow.
3. **No carve tracks.** The trail ribbon existed but was 28 m long, 0.6 m wide and 0.42 alpha of
   a mid-grey — invisible. The lower half of every frame had zero motion in it.
4. **The hillsides were one flat saturated blue wedge**, 40 % of the frame. `terrH` is smooth out
   there, so with a low sun they had no shadow break at all, and the baked granite band only
   fired on the steepest 15 % of pixels.
5. **Trees were mint plastic, then bright grass green.** The R16 "darken until it survives the
   lift" loop was chasing a moving target: once the lift was gone the same values blew out under
   the brighter key. Snow shelves were white plates pinned to cones.
6. **Gates were a 40 px orange slab** — a full-gap 1.5 m `toneMapped:false` banner plus an
   additive light curtain, at full saturation.
7. **The win panel had an 18 m striped finish banner across the top of the screen.** The chase
   cam ends up inside the gantry; it looked like a rendering bug.
8. **No ollie charge readout.** The crouch was the only feedback; a tap and a full charge felt
   identical until you were already in the air.
9. **Night snowflakes were 20 px bokeh discs** littering the frame like dirt on the lens.
10. **Sky fill + fill + rim together (0.58 + 0.40 + 0.34)** meant shade and light were the same
    value, so no surface in the scene had form.

### What I changed
- **THE GRADE, rewritten (fixes 1, 10).** `uLift .55 → .10` (night 1 → .34), contrast pivots at
  **.40** with no additive term, then a real filmic S-curve `mix(c, smoothstep(c), .26)`. Sat
  1.16 → 1.30, vignette .62 → .70, exposure .95 → .84. This single change is most of the round.
- **Light rig rebalanced for FORM, not brightness (fixes 10).** Sky fill .58 → .44, fill .40 →
  .28, rim → .30, key 5.6 → **6.6**. Shade is darker *and* the lit snow is brighter, so the same
  light budget now produces shape instead of milk.
- **Snow surface (fixes 2).** Corduroy 17 → 6 grooves/tile, sastrugi broken up with two extra
  noise octaves, albedo given a real 222-244 value range instead of flat 236-255, normal strength
  .85 → .38. The moiré carpet is gone; the corduroy now reads as grooming.
- **Carve tracks (fixes 3).** The trail is now a **65 m, soft-edged double groove**: a shader with
  a cross-ribbon coordinate draws a dark pressed-snow core with two bright kicked lips. This is
  the main thing filling the bottom third of the frame.
- **Hillsides (fixes 4).** Three wind-scour ridge octaves added to `terrH` outside the piste only
  (the fall line is untouched), the granite threshold loosened with a second fine band, rock
  pushed further from the snow value. The banks now have lit/shadow corrugation.
- **Trees (fixes 5).** Needles at hue .33-.38, sat .30-.48, **lightness .011-.031** (they were
  .030-.048 constant, i.e. one flat value). Snow shelves reduced to the top tier and tinted
  blue-grey, not white.
- **Gates (fixes 6).** Banner 1.5 m → 1.05 m and moved up, additive light curtain .34 → .14.
- **Finish (fixes 7).** The gantry banner and its glow hide on `endRun()`.
- **Ollie charge meter (fixes 8).** A gold "OLLIE" bar under the speedo with a full-charge tick at
  86 %, only visible while you are winding up so it never becomes chrome.
- **Snowfall (fixes 9).** size .055 → .030, opacity .5 → .36.
- **Verified** menu → select → lvl 1/2/9 → carve → charged ollie → win panel. **Zero console
  errors in every run.**

### Still weak (be honest — R18 starts here)
- **The rider is still the weakest object in the frame.** A red capsule torso with a blue helmet
  and a yellow plank; from behind it reads as a blob, not a snowboarder. It needs a real silhouette
  (shoulder width, board angled off the camera, jacket hem, goggles glint) and a per-level jacket
  colour scheme.
- **The banks are better but still large flat planes** in the far field. They need a third layer:
  tree-line gradient going into the distance, and snow-ice streaking near the top.
- **Kickders are unchanged this round** — still blank white wedges with a cyan glowing lip. The
  lip colour fights the palette; the underside still has no shading.
- **The sky is a plain vertical gradient with smeared ellipses.** No sun-position glow, no
  cirrus, no colour break at the horizon behind the valley.
- **No atmospheric depth cue besides fog** — no light shafts through the trees, no blowing snow
  over the crest, no drifting powder off the bank edges.
- **HUD**: the top chips and the bottom hint bar are still generic frosted-glass; nothing in the
  HUD is themed to the mountain. The piste map rail is good but the star pips are cramped.
- **The trick economy is still untuned against a human** (two tricks in testing, star thresholds
  have never met a real player) and **there is still no touch/gamepad support, no settings, no
  fps counter**.
- Duel is still visually thin (no 3-D name tag, no rival trail); Mountain 14 is still very dark.
