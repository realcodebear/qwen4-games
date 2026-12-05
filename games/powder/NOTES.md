# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, grind steel rails, thread the slalom
gates, eat the FLOW ORB lines, launch the GOLD BIG AIR RAMPS, dodge the CREVASSES, clear three
SECTOR CHECKPOINTS, fight the crosswind, keep the **FLOW** meter hot, and either beat the clock or
DUEL a rival rider. **17 mountains**, one new idea each.

- Loop: gate (+250) + orb (+90, +400 per clear line) + ring (+200/+350) + rail grind (280 pts/s,
  centred = 1.5x) + boost (+120) + powder (+150) + checkpoint (+400, +9 s) + big air (+300
  +220/half rot +260 cork) + trick score vs countdown; bail = tumble + −4 s; 3 bonus objectives
  (incl. ★ ALL BIG AIRS +900); **★ FLOW STATE = x2 points for 9 s**; S/A/B/C/D/F RUN RANK, 1–3
  stars, best score AND best time, career score; `#all`, `#lvlN`, `#duel`, `DBG.*`, `window.tp(z)`.
- **Modes**: SOLO RUN, and **⚔ DUEL** — a named rival races you; beat them for +1500.
- Controls: ←/→ carve, ↑ tuck, SPACE hold=ollie, air ←/→ spin, ↑/↓ flip, SHIFT grab, R restart,
  Esc/P pause.

## Round history (condensed)
- **R0** first build. **R1** feel rewrite. **R2** art direction, per-mountain light rig.
- **R3** content — 9 mountains, logs, blue ice, air rings, boost strips, avalanche chaser.
- **R4** contrast + depth, 3 bonus objectives, music. **R5–R7** framing, gates, sky, bloom.
- **R8** rails + 3 mountains (12). **R9** rail balance mini-game, piste-map markers, snowcats.
- **R10** three terrain octaves, cliff bands, boundary ribbon, lengths ×1.55.
- **R11** slope-aligned props, quadratic-drag speed model, one-click RIDE.
- **R12** granite baked into the mesh, warm/cool snow, HUD pass.
- **R13** ⚔ DUEL mode, CROSSWIND bands, 2 more mountains (14), log crash fix.
- **R14** FLOW ORBS, SECTOR CHECKPOINTS, RUN RANK, slalom combi sections.
- **R15** snow was beige sand → real snow; fog pulled back; forest repainted; gates rebuilt.
- **R16** camera/rider scale, real `poseRider()`, lighting lifted, kickers on the fall line.
- **R17** grade rewritten (lift/contrast/filmic), corduroy de-moiré'd, 65 m carve tracks.
- **R18** BIG AIR RAMPS + CREVASSES (real geometry), 3 mountains (17), retry-based placement,
  bank palette lifted, level-select grid de-squashed.

## R19 (this round) — the navy slab is gone, the rider has a kit, and the run has a reward loop

### The 10 worst problems I saw (14 screenshots: menu, select, lvl 1/4/16/17, ollie, carve, boost, mid-run)
1. **The shaded bank was still a flat, over-saturated navy slab** — ~40 % of every daytime frame.
   R18 lifted the vertex albedo and nothing changed, which proved the value was being lost in the
   LIGHT RIG and the GRADE, not the paint: no sun on that face + a dark hemisphere ground term +
   `uContrast 1.46` pivoting at .40 + a cool multiply that cut red/green only.
2. **The sunlit bank was blown to pure white** once the shade was fixed naively — no detail at all.
3. **The rider had no identity.** Same red capsule, navy ball head, yellow plank on all 17
   mountains; from the chase cam (i.e. from the back) it was an orange blob with no structure.
4. **Nothing rewarded a good run inside the run.** Points went up, but there was no state to be
   *in* — no build, no hold, no spend, no visible risk of losing it.
5. **The level-select grid sliced cards 9–17 in half** right above the mode buttons, with no hint
   that the box scrolled. It read as a broken screen, not a scrollable list.
6. **Score pop-ups were washed-out grey** against the sky ("GATE +250" was nearly invisible).
7. **The right-hand bank and the piste edge blew out to a hard white quad** with no shape.
8. **No flow/state feedback in the HUD** — the bonus-objective column was the only live read.
9. **The start screen never mentioned what the run was actually about.**
10. **No fps counter, no gamepad**, and nothing on the result panel about the run's shape.

### What I changed
- **NEW SYSTEM — ★ FLOW STATE.** A meter under the piste map. Every clean thing feeds it (gate
  .11, orb .075, ring .09, boost .09, powder .08, trick .16–.5 by spin/flip/grab/perfect, rail
  grind .16/s, checkpoint .34, big air .45, flow-line .22) and it **bleeds** .052–.09/s. Fill it
  and you enter **FLOW STATE**: **every point doubled for 9 s**, a gold spray rooster-tail off the
  board, a warm screen-edge glow, a rising arpeggio + noise sweep, a gold ring burst, camera kick
  and a pulsing gold HUD bar. Miss a gate, bail, or let it drain and it breaks. New result row
  **★ FLOW STATE — x.xs**. This is the round's main answer to "the run has no shape".
- **THE BANK, actually fixed this time (problems 1, 2, 7).** Diagnosis first: the shaded face
  received *no* sun, only `hemi(0xa8ccff → 0x6f86ab)`, and the grade then multiplied its red and
  green by ~.88 while leaving blue — over a third of the frame that is poster-paint navy, no matter
  what the albedo says. Fixes: hemisphere ground term `0x6f86ab → 0xb9c8de` and intensity 1.0 →
  1.25; a new `AmbientLight(0xbcd4f4, .40)` sky bounce; shade albedo `0xb2cdf2 → 0xd8e6fb`;
  `uContrast 1.46 → 1.14`; `uLift .10 → .20`; `uSat 1.30 → 1.14`; `uCool` near-neutral; exposure
  .84 → .90 (then .95 → .90 to bring the lit bank back off the clip). Shade is now a cool *step*
  below sunlit snow instead of a different material.
- **RIDER KIT + BACK IDENTITY (problem 3).** 17 hand-picked palettes (jacket / sleeve / trousers /
  board / helmet / brim / mitt / scarf), applied per mountain from `applyKit(LV.li)`. The back —
  all the chase cam ever sees — gained a dark shoulder yoke, a white sleeve stripe, fat dark
  shoulder pads, and a **canvas race number** (1…17) regenerated per mountain, so the silhouette
  has structure and you can tell which run you are on at a glance.
- **Level-select grid (problems 5).** 5 × 176 px columns (17 cards = 4 rows, 3 fit on screen),
  box up to 66 vh, bottom mask fade so the cut reads as "there is more below".
- **Flow on the start screen and the result panel** (problems 9, 10).

### Verified
menu → select (17 cards, 3 rows clean) → lvl 1/4/16/17 → carve, tuck, ollie, boost, mid-run at
106 km/h → flow meter filling → night finale. **Zero console errors in every run.**

### Still weak (be honest — R20 starts here)
- **FLOW STATE is untuned and unproven.** I never saw it trigger in a real playthrough (the bar
  reached ~88 % and then bled). The fill rates are paper maths. It probably needs a lower threshold
  or a bigger gate/orb contribution, and it needs a visible "one more orb!" nudge at 85 %.
- **The lit bank is still too close to clipping** and the piste edge throws a hard white quad. The
  shade is fixed; the highlight is not. Needs a softer shoulder in the tone curve, not exposure.
- **World pop-ups are still low-contrast grey** ("GATE +250"). One colour/material fix, not done.
- **The avalanche REAR VIEW mirror is still a featureless grey blob** on Death Ridge — the rear cam
  is inside the slab.
- **The crevasse is still hard to read at speed** (unchanged since R18) and the **big-air ramp is
  still full piste width**.
- **The valley silhouette is identical on all 17 mountains** — same two-walled trench, same fog.
  Nothing about the *shape* of the mountain varies, only the props and the light.
- **Trick economy is still calibrated on paper only**; no real player has met the star thresholds.
- **No touch / gamepad support, no settings, no fps counter** — three rounds in a row now.
- **Duel is still visually thin** (no 3-D name tag, no rival trail).
