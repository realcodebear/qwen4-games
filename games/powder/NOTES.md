# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, grind steel rails, thread the slalom
gates, fight the **crosswind**, and either beat the clock or **DUEL a rival rider to the flag**.
**14 mountains**, one new idea each, plus 3 bonus objectives per run.

- Hook in 10 s: one click and you are already at 120 km/h with snow spraying off the board.
- Loop: gate (+250) + ring (+200/+350) + rail grind (280 pts/s, centred = 1.5x) + boost (+120)
  + powder (+150) + trick score vs countdown; bail = tumble + −4 s; 3 bonus objectives;
  1–3 stars, CLEAN RUN badge, best per mountain; `#all`, `#lvlN`, `#duel`, `DBG.start(i)`,
  `DBG.grindTest(i)`, `window.tp(z)`.
- **Modes**: SOLO RUN, and **⚔ DUEL** — a named rival drops in and races you; beat them for
  +1500 and a duel-win count, let them through and the run ends as a loss.
- Controls: ←/→ carve, ↑ tuck, SPACE hold=ollie, air ←/→ spin, ↑/↓ flip, SHIFT grab, R restart,
  Esc/P pause.

## Round history (condensed)
- **R0** first build. **R1** feel rewrite (carve model, chase cam, landing grades, chain, audio).
- **R2** art direction — per-mountain light rig, sky, procedural snow, rebuilt rider, glass HUD.
- **R3** content — 9 mountains, logs, blue ice, air rings, boost strips, avalanche chaser.
- **R4** contrast + depth — hard sun rig, baked snow shading, avalanche mirror, 3 bonus objectives,
  chain pill, procedural music.
- **R5** playthrough polish — framing, gate lines on the terrain, NO BAILS at endRun(), thumbnails.
- **R6** bugs/camera/feel — shadow camera never `updateProjectionMatrix()`d; camera rebuilt; real pause.
- **R7** art direction — sky repainted, bloom threshold 1.85→5.2, split-tone grade, trees, chairlift.
- **R8** log-pipe rotation bug, gate line never visible, crash cam inside the obstacle, **RAILS** +
  3 new mountains (12 total).
- **R9** rail balance mini-game, piste-map markers, snowcat hazard, gate juice, chain comet.
- **R10** three extra terrain octaves, tighter chase cam, cliff bands, boundary ribbon, lengths ×1.55.
- **R11** slope-aligned props, quadratic-drag speed model, one-click RIDE, banner placement.
- **R12** art direction — the MOUNTAIN-2 hard freeze (an infinite ring-placement loop) fixed,
  floating cliff ribs → baked granite, warm/cool snow, trees out of black, camera pulled back,
  brighter title exposure, HUD pass.

## R13 (this round) — NEW CONTENT: DUEL MODE, CROSSWIND, 2 MORE MOUNTAINS

### The 10 worst things I saw (18 screenshots)
1. **No second player and no race.** Twelve rounds of the same "score vs the clock" loop; nothing
   in the game ever contested you. The single biggest content gap.
2. **Nothing ever fought your INPUT.** Every obstacle is something you steer *around*. There was
   no obstacle you had to steer *through*.
3. **12 mountains, and the last four were the same mountain** (more trees / more night).
4. **Gate banners still ate the frame.** The R12 fade started at 17 m; a 14 m banner 13 m from a
   62° lens is still ~500 px wide sitting exactly on the landing you are trying to read.
5. **A log crash filled the bottom third of the screen with brown.** The 34 m trunk ended up
   directly between the crash cam and the rider for a full second (mountain 13, first log).
6. **The rider's scarf read as a green barcode** welded to their back — the first thing the eye
   lands on in every frame of every run.
7. **No face / no back detail on the rider**, so from the chase cam you cannot tell which way
   they are pointing.
8. **The mountain-select cards never advertised rails or crosswind**, the two mechanics a new
   player most needs to know about before they click.
9. **The menu claimed "12 mountains"** hardcoded, so any new level silently under-reports.
10. **Nothing recorded whether you can beat a rival** — no meta-goal beyond stars.

### What I changed (all new, nothing old removed)
- **⚔ DUEL MODE (new mode).** A named rival (KAI VOLTA, NOVA REINE, …) drops in behind you and
  rides the same line: real rider model (purple jacket, cyan visor), steers at the next gate,
  launches off the same kickers, throws its own spray, crashes occasionally, and is rubber-banded
  with an **asymmetric** curve so a clean line wins by 40–120 m and two bails lose it.
  Pace is tuned off the measured ~35 m/s straight-down run (base 32.4 m/s × skill, +0.9 % per
  mountain). You get a purple marker on the piste map, a gap chip ("YOU LEAD BY 114 m" /
  "38 m TO CATCH"), a "RIVAL IS CLOSING" call, and **if they reach the flag first the run ends as
  a loss** ("NOVA REINE BEAT YOU"). Beating them pays +1500 and a persistent duel-win count.
  Toggle on the menu and on the mountain-select screen; `#duel` forces it for testing.
- **CROSSWIND BANDS (new obstacle type).** A 52–106 m band across the piste where a gust pushes
  you sideways at 2.0–3.3 m/s in waves. Readable from 60 m out: streaming streak particles,
  two orange windsocks that whip, a scrolling ground haze, and a HUD arrow chip. It slows the
  edge grip slightly and shoves the fall line, so you must lean into it — the only obstacle that
  fights your input instead of your position. 7 bands on Cornice Ridge, 5 on Night Gauntlet,
  3–4 on Whiteout / Storm Pass.
- **14 mountains.** **13. Cornice Ridge** (the crosswind mountain — day, 6 kickers, 4 rails,
  7 wind bands) and **14. Night Gauntlet** (the exam: night + fog + avalanche + 8 logs + 6 ice +
  6 rails + 5 wind + a 16 m chute, the hardest thing in the game).
- **Gate fade retuned** 17 m → 30 m start / 8 m fully gone. The line and the landing are finally
  unobstructed at commit distance.
- **Log (and snowcat) crashes hide the thing you hit** for the length of the tumble and put it
  back on "GET UP". No more brown wall.
- **Rider**: the barcode scarf is now one slim teal tail angled down off the collar, and there is
  a pale race bib with a dark number panel on the back.
- **Mountain cards** now tag RAILS and CROSSWIND; the menu count and the "MOUNTAINS n/N" button
  read `LEVELS.length` instead of a hardcoded 12. 14 cards no longer fit under the title, so
  `#lvGrid` is now a scrolling box — the header, the mode toggle and the back button stay on screen.
- **End-card stats grid** pads behind the orphan cell instead of in front of it (the new DUEL row
  had pushed TIME BONUS into the middle column).

### Still weak (be honest — R14 starts here)
- **The duel is visually thin.** The rival has no shadow on the snow other than the blob, no
  trail, no name tag in 3-D, and you never see it overtaken — you only read the HUD. A floating
  name tag + a "passed!" flash when the gap crosses zero would sell it.
- **The duel does not appear on the mountain-select cards**, and there is no duel leaderboard /
  best margin saved. Only a win count.
- **Crosswind strength is untuned against a human.** 2.0–3.3 m/s of drift over ~3 s is ~8 m of
  push; nobody has yet told me whether that is a fair fight or an annoyance on a 16 m chute.
- **The wind streaks are thin white lines** — they read at 60 m and vanish at 20 m. They need
  length/scale-up as they approach the lens, and a few snow-ribbon sprites.
- **The trees are still instanced cones with a snow shelf** (R12 carry-over). Per-instance hue
  jitter on the needles is a 10-line win nobody has taken yet.
- **The piste surface is still one material** — corduroy tiles up close, blank cream mid-frame.
- **Mountain 14 is very dark.** It loads and plays, but the corridor is a narrow strip of dark
  blue with a black hill on the right; it may need a brighter player light or a moon rim.
- **Difficulty is still untuned against a human** (since R11): no one has 3-starred a mountain.
- **No touch/gamepad support, no settings, no fps counter.**
- **The avalanche mirror is still not dramatic**, and rails are still hard to find at speed.
