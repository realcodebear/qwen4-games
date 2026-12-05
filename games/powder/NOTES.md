# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, grind steel rails, thread the slalom
gates, eat the FLOW ORB lines, launch the GOLD BIG AIR RAMPS, dodge the CREVASSES, clear three
SECTOR CHECKPOINTS, fight the crosswind, and either beat the clock or DUEL a rival rider.
**17 mountains**, one new idea each.

- Loop: gate (+250) + orb (+90, +400 per clear line) + ring (+200/+350) + rail grind (280 pts/s,
  centred = 1.5x) + boost (+120) + powder (+150) + checkpoint (+400, +9 s) + **big air
  (+300 +220/half rotation +260 cork)** + trick score vs countdown; bail = tumble + −4 s;
  3 bonus objectives (**new: ★ ALL BIG AIRS +900**); **S/A/B/C/D/F RUN RANK**, 1–3 stars,
  best score AND best time per mountain, career score; `#all`, `#lvlN`, `#duel`,
  `DBG.start(i)`, `window.tp(z)`, `DBG.tpCre(i)`, `DBG.tpBig(i)`, `DBG.crevs`, `DBG.bigr`.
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
- **R17** the grade rewritten (lift .55→.10, contrast pivot .40, filmic S-curve), corduroy
  de-moiré'd, 65 m carve tracks, hillsides given wind-scour octaves, trees/gates toned down.

## R18 (this round) — NEW CONTENT + the bank was still a navy wall

### The 10 worst problems I saw (20 screenshots: menu, select, lvl 1/15/16/17, crevasse, big
### air, hang, landing, time-up, 3-star win)
1. **The shaded hillside was one flat, over-saturated navy slab** — 35-40 % of every frame, no
   form, no texture, and it looked like a rendering bug rather than snow in shade.
2. **The baked granite bands read as long white scratches** smeared down the bank.
3. **The level-select grid was compressed**: every card lost its stars and best-score line and
   the mountain name was sliced in half by the row below.
4. **A textured decal cannot render a crevasse** — the first implementation vanished completely.
5. **The big-air ramp was baked near-white**, so it filled the frame as a blank wall.
6. **The slow-motion overlay was a strong gold wash** over the whole frame — a flashbang, not a
   hang time.
7. **Crevasse placement ignored the sector gantries** — one landed 2 m from a checkpoint and the
   banner ate the screen.
8. **Placement loops were one-shot**, so only 1 of 5 planned crevasses and 1 of 3 ramps survived
   the exclusion tests on Powder Keg.
9. **The new mechanics were invisible on the mountain-select cards and the result panel.**
10. **Nothing on the start screen or in the level banner mentioned the new content.**

### What I changed (NEW CONTENT first)
- **NEW MECHANIC — BIG AIR RAMPS.** A packed-amber launch ramp (17 m lip, gold edge, vapour beam,
  approach chevrons) that throws you `speed*0.92+9` m/s upward. On launch the physics step drops
  to **45 %** (`slowT`, counted in real seconds) so the hang is genuinely longer and the spin
  stack is readable; a cold vignette (`#slowfx`) marks it. Landing pays **300 + 220 per half
  rotation + 260 for a cork** on top of the normal trick score, with gold rings, a flash and a
  ★ BIG AIR call-out. New bonus objective **★ ALL BIG AIRS +900**, new piste-map tick, new result
  row, new level-select tag.
- **NEW HAZARD — CREVASSES.** A rift torn across the piste: 11-16 m wide, 7 m deep in z, built as
  **opaque vertex-coloured geometry** (snow lip → blue wall → black throat → wall → lip) with a
  wandering centre line, real 3-D torn-lip chunks, a ground glow and a standing vapour plane so it
  reads at 60 m. Ride into it and it is a **fall**: −4 s, NO BAILS lost. Ollie it or swing wide.
- **THREE NEW MOUNTAINS (15-17)**: **Powder Keg** (deep powder + both new features, bright day),
  **Crevasse Field** (crevasses, blue ice, logs, crosswind), **Death Ridge** (night, fog,
  avalanche, crevasses, 4 ramps, wind, rails — the finale). 17 mountains / 51 stars.
- **Placement is now retry-based** (20 attempts per feature) and excludes gates, kickers, logs,
  rails, other features AND the three sector gantry positions.
- **THE BANK, fixed (problems 1-2).** The shade/deep pair went from `0x8db2ea / 0x4668b0` to
  `0xb2cdf2 / 0x7e9ad2` — snow in shade is lit by the whole sky dome, it is LIGHT and only mildly
  blue. The corridor AO band was cut .15 → .09 and the daytime cool split-tone from
  `(.79,.915,1.0)` to `(.88,.95,1.0)`, which was multiplying the shadow red channel and pushing
  every hillside to poster-paint navy. Granite pushed off the snow value so it stops scratching.
- **Level-select grid (problem 3):** `grid-auto-rows:max-content; align-content:start` — cards are
  content-sized and the box scrolls instead of squashing them. Cards also got `position:relative`
  so the thumbnail stops escaping the card.
- **Result panel, start screen and the per-mountain "new idea" banner** now report/show the new
  features, and the new mechanics lead the banner on the mountains that have them.

### Verified
menu → select (17 cards) → lvl 1/15/16/17 → crevasse approach → big-air launch, hang and landing
→ time-up panel → 3-star win panel. **Zero console errors in every run.** 59-60 fps.

### Still weak (be honest — R19 starts here)
- **The crevasse is still hard to read at speed.** It renders and the collision is right, but from
  a chase cam 40 m back a 7 m-deep rift is a thin dark line; I could only confirm it with a debug
  red material. It needs a real sunken trench (the terrain grid is too coarse to carve) or a much
  stronger warning read (marker poles / a warning sign 40 m ahead).
- **The big-air ramp covers most of the piste width** and hides the world behind it when you are
  20 m out. It should be narrower, or offset with a run-in lane the player can choose.
- **The rider is still the weakest object in the frame** — a red capsule, blue helmet, yellow
  plank. No shoulder width, no jacket hem, no per-mountain kit. Untouched for two rounds.
- **No third mode.** SCORE ATTACK / TIME TRIAL was scoped and dropped for time; a ghost of your
  best run would be the other obvious one.
- **Trick economy is still untuned against a human**, and the star thresholds have never met a
  real player. The big-air bonus is calibrated on paper only.
- **Sky is still a plain gradient** with smeared ellipses: no sun-position glow, no cirrus.
- **No atmospheric depth cue besides fog** — no light shafts, no blowing snow off the crests.
- **No touch/gamepad support, no settings, no fps counter.**
- Duel is still visually thin (no 3-D name tag, no rival trail).
