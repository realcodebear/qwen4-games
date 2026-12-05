# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, grind steel rails, thread the slalom
gates, **eat the FLOW ORB lines**, clear three **SECTOR CHECKPOINTS**, fight the crosswind, and
either beat the clock or **DUEL a rival rider to the flag**. **14 mountains**, one new idea each.

- Hook in 10 s: one click and you are already at 120 km/h with snow spraying off the board.
- Loop: gate (+250) + **orb (+90, +400 per clear line)** + ring (+200/+350) + rail grind
  (280 pts/s, centred = 1.5x) + boost (+120) + powder (+150) + **checkpoint (+400, +9 s)**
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

## R14 (this round) — FUN & DEPTH: FLOW ORBS, SECTOR CHECKPOINTS, RUN RANK

### The 10 worst problems I saw (26 screenshots)
1. **The run had no decision points.** Every metre was the same flat white corridor with gates you
   steered through. Nothing ever offered risk/reward or a line worth choosing.
2. **The clock was a passive number.** It only counted down and paid a small end bonus. No structure,
   no tension, no reason to ride fast.
3. **The middle of the corridor was empty.** 1400 m of blank cream snow with nothing to ride at.
4. **No run grade.** Stars came from two raw score lines; there was no verdict to chase, no
   per-mountain best TIME, and no number that went up across the whole game.
5. **A missed gate was a line of red text.** No shake, no flash, no sound beyond a blip — you did
   not feel the mistake.
6. **Trees were mint-green toy cones** with white bands — the same plastic hue on all 14 mountains.
7. **The carve trail and the speed streaks were invisible** at 120 km/h, so the fastest part of the
   game had the least feedback.
8. **Steering never changed.** One gate every 60–90 m on every mountain, forever.
9. **A checkpoint banner could land exactly on a numbered gate banner** (two billboards on the same
   horizon line) — visible on Cornice Ridge in the first test shot.
10. **Nothing was ever unlocked or recorded per mountain** beyond stars — no reason to go back.

### What I changed (all new, nothing old removed)
- **✦ FLOW ORBS (new mechanic + new content).** 3–9 *lines* of 5–7 glowing cyan gems are strung
  along the mountain: ground lines sweep an S across the piste so you must lay the board over to
  eat them, air lines ride the parabola of a kicker so the only way through is to pop and thread
  them. +90 an orb (a streak ladder pitches the chime up), **+400 and a "FLOW LINE" call for a
  whole line**, a HUD counter chip, a ground ring under every orb so the line reads from 80 m, and
  a new "80 % OF ORBS" bonus objective. This is the answer to problems 1 and 3: it is the first
  thing in the game you can choose to go *out of your way* for.
- **⚑ SECTOR CHECKPOINTS (new structure).** Every mountain is now three acts. A lit gantry across
  the piste at 25/50/75 % pays **+400 and +9 seconds** with a white flash, a double shockwave
  ring, a three-stage confetti burst, hit-stop, camera kick and a chime; the piste map grows S1/S2/S3
  posts that flip green. The last one calls "HOME STRETCH!". Sector 1 is a real milestone to aim at
  instead of an arbitrary countdown (problems 2 and 10).
- **RUN RANK S/A/B/C/D/F (new reward).** One letter folds gates %, tricks, orbs, bails and score-vs-
  3★ into a single verdict, shown huge on the end card, **persisted per mountain** and printed on
  the level-select card in its own colour. **Best TIME per mountain** is now recorded next to best
  score, and a **career score** (sum of every best run) is shown on the menu, the level select and
  the end card. Old saves without the new fields no longer throw on the first win.
- **SLALOM COMBI SECTIONS (difficulty curve).** From mountain 4 on, 1–3 tight bands of three 8.6 m
  gates 26 m apart alternating side to side are cut into the run — the first real quick-change in
  the game. Placement dodges logs, rails and kickers; gate counts on the cards and HUD now report
  the true total (`LV.gateTotal`), combi gates included.
- **Juice pass.** Missed gate: shake + hit-stop + red rim flash + a spray of embers. Checkpoint and
  flow-line: flash, rings, confetti, kick, chime. Carve trail is 1.9× wider and twice as opaque,
  speed streaks are 50 % brighter — the fastest part of the run finally has feedback.
- **Trees repainted.** Per-instance hue/lightness pushed to deep, saturated alpine spruce
  (`.455±.05`, lightness .118–.162) instead of the mint plastic; they now read as conifers in
  shadow and let the snow carry the frame.
- **Checkpoint gantries** slide off any gate before they are built, and ghost out near the lens
  exactly like gates do.

### Still weak (be honest — R15 starts here)
- **Nobody has played a human-length run yet.** All testing is `DBG.auto`, which never tricks, so
  the trick economy, the star thresholds and the new rank curve are still untuned against a human.
- **The orb lines are sparse on long mountains** (1 orb per ~45 m on Night Gauntlet's 2558 m) and
  an air line at a kicker you miss leaves the whole line unreachable — there is no "you can still
  get this" read. A faint ghost trail linking the orbs of a line would sell it.
- **Checkpoints pay time but the clock is still generous**, so the +9 s is a bonus rather than a
  lifeline. Tightening `LV.time` (R10's ×1.16 factor) so a bail actually threatens TIME UP is the
  obvious next difficulty move, and it needs a real playtest first.
- **The gate arches still eat the frame.** R14 did not touch them; a 14 m banner 12 m from a 62°
  lens is still half the width of the screen. Thinner banner, lower pole, fade from 22 m.
- **The duel is still visually thin** (R13 carry-over): no 3-D name tag, no rival trail, no
  "passed!" moment, and the duel is not shown on the level-select cards.
- **Mountain 14 is still very dark** and the avalanche mirror is still not dramatic.
- **The piste surface is still one material** — corduroy up close, blank cream mid-frame.
- **No touch/gamepad support, no settings, no fps counter.**
