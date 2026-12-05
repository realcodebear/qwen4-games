# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, thread the slalom gates and hit the
star target before the timer dies. **9 mountains**, each introducing one new idea, plus 3 bonus
objectives per run.

- Hook in 10 s: already at 120 km/h with snow spraying off the board.
- Loop: gate (+250) + ring (+200/+350) + boost (+120) + powder (+150) + trick score vs countdown;
  bail = tumble + −4 s; **bonus objectives** (+500…+900 each, NO BAILS resolved at the flag);
  1–3 stars from score targets, **CLEAN RUN** badge, best saved per mountain; `#all`, `#lvlN`,
  `DBG.start(i)`, `window.tp(z)`.
- Controls: ←/→ carve, ↑ tuck, SPACE hold=ollie, in the air ←/→ spin, ↑/↓ flip, SHIFT grab,
  R restart, Esc menu.

## Round history
- **R0** first build. **R1** feel rewrite (carve model, chase cam, landing grades, chain, audio).
- **R2** art direction — per-mountain light rig, sky, procedural snow, rebuilt rider, glass HUD.
- **R3** content — 9 mountains, logs, blue ice, air rings, boost strips, avalanche chaser, banners.
- **R4** contrast + depth — hard sun rig, baked snow shading, de-whitened sky/fog, rear-view
  avalanche mirror, landing ring + spin dial, 3 bonus objectives, chain pill, procedural music,
  HUD declutter.

## R5 (this round) — FULL PLAYTHROUGH POLISH
### The 10 worst problems (24 shot.mjs screenshots, menu → win → fail → restart)
1. **NO BAILS paid out on frame 1.** `get:pl=>pl.bails===0` is true before you move, so every
   mountain that rolled it handed out **+800 free** (level 1 showed 800 points at t = 1.2 s).
2. **HUD text stacked on top of itself.** The trick readout sat exactly on the mechanic banner
   ("BS 360" through "FALLEN LOGS ahead — ollie them"), "BAILED!" landed on the trick text, and
   the avalanche chip was completely hidden behind the banner on mountain 8.
3. **The stale trick readout never cleared.** After a bail the giant "BS 540 / 630 PTS" stayed
   pinned over the piste for the whole recovery, together with the spin dial.
4. **Everything was microscopic.** halfW 20–30 m + a 62–82° FOV + a 9 m chase distance meant the
   rider was a speck, the gates were 4 px marks and 40 % of the frame was empty snow and sky.
   This was the single biggest reason the game read as a tech demo.
5. **Gates were unreadable at speed.** 3.7 m poles, a 1 m pennant and no ground reference: you
   could not tell where the gate was until you were on top of it.
6. **The end screens had no panel.** "FINISH!" was drawn straight onto the world and collided
   with the 3D finish banner behind it; the fail screen was four lines of text floating in a blur.
7. **The valley floor was a flat ring at a fixed height**, so on a 0.35 slope it cut straight
   through the banks and showed up as bright wedges in the corners of every frame.
8. **Distant peaks were Lambert-lit cones standing in the corridor**, reading as white party hats
   planted on the piste right behind the rider.
9. **The level-select cards were nine copies of the same CSS gradient** — you could not tell
   Moonlight Run from First Tracks at a glance, and locked cards were indistinguishable too.
10. **The menu backdrop was half dead blue fog** (the camera looked straight down the fall line,
    where everything past 200 m is haze) and the start screen forgot you existed: no stars, no
    rank, no "next mountain".

### What I changed
- **Scale + framing pass**: piste narrowed on every mountain (30→21 … 24→18, The Chute 20→15),
  chase cam 5.6→4.5 m back, FOV 62–82 → 53–67, camera height 2.35→2.05. The run now reads as a
  corridor you are racing down; the rider, the gates and the trees are all 40 % bigger on screen.
- **Gates rebuilt for readability**: 5.2 m poles with a dark base collar, 2.1 m emissive bands,
  2.1×1.25 m pennants that flap, and — the real fix — a **luminous gate line baked onto the
  terrain across the whole piste** that pulses on the next gate only. You can time the pass from
  across the valley now. (The line is 26 segments pinned to `terrH`, because one flat quad cut a
  chord through every roll and read as a floating white sheet.)
- **Bonus objectives fixed**: NO BAILS is resolved in `endRun()` (+800 at the flag, shown in the
  score row) and is struck through the moment you bail. No more free points.
- **HUD re-laid out as a vertical stack that cannot overlap**: mechanic banner moved to the
  bottom (above the hint bar), big message 24 %, live trick readout 29 %, landing verdict 41 %.
  Trick text and dial are force-hidden on crash and on run end.
- **End screen is a real card**: mountain name kicker, star row, a score/progress bar
  ("NEXT ★ AT 5600" or "YOU GOT 41% DOWN"), a 6-cell stat grid (gates, tricks, best chain, rings,
  bails, time bonus), clean-run line and a coaching hint. Fail screen uses the same card.
- **Crash juice**: shake 1.1→1.5, hit-stop .08→.16, cam kick, 70-particle spray + 40 mist +
  sparks + two shockwave rings, a two-line "LOG! / −4 SECONDS" message, and the tumbling rider is
  lifted and bounced so you see a body instead of a board sinking through the snow.
- **The camera can no longer end up inside a tree.** Instanced spruces within 5.5 m of the lens
  (and below 8.5 m of canopy) are scaled to nothing for the frames they are in the way, and put
  back when the camera moves on — The Chute used to bury the cam after every tree bail.
- **Valley floor** is now a 3.6 km plane tilted onto the fall line (`rotateX(asin(slope))`) and
  sunk 7 m under the piste — no more white wedges, and the horizon has a floor to land on.
- **Peaks are unlit, hazier and pushed out of the corridor** (dist 700/1150/1750 → 1250/1900/2600,
  nothing within ±560 m of the fall line, caps mixed 72 % toward the fog colour). They now read
  as distant massifs instead of cones on the snow.
- **Level-select thumbnails are painted per mountain** (canvas): sky gradient from the level's
  own colours, three ridge bands tinted from its palette, tree silhouettes from `treeOn`, ice
  sheen, avalanche plume, fog wash, night sky with stars and a moon, dark scrim when locked.
- **Menu**: three-quarter camera across the piste instead of straight down the fall line, and the
  start screen now shows stars / clean runs / rank / next mountain when you have a save.

Verified with shot.mjs: menu, level select (with saves and without), levels 1/2/3/5/6/7/8/9,
ollie + spin dial + trick readout, missed-gate, bail + recovery, win card, fail card, R restart,
Esc to menu — **zero console errors** in every run.

## Still weak (be honest — R6 starts here)
- **The mid-ground is still thin.** Trees are one silhouette family at three scales, no wind sway,
  no colour jitter beyond HSL lightness, no rock/arch/lodge/pylon set dressing. Straight sections
  are still 40 % sky.
- **The avalanche is still mostly a number.** The rear-view mirror works but the camera has to sit
  high and behind, so it looks like a drone; on mountain 8 the mirror often shows the inside of
  the snow dome (a grey blob) rather than a slab. Debris past the lens is the missing beat.
- **Difficulty is still untuned against a human.** Only the autopilot and teleports have played
  it, and the autopilot cannot ollie, so logs/rings/bonuses are untested. Narrowing the piste
  (R5) probably made the later mountains *harder* than the star targets assume — nobody has
  verified a 3-star run is still achievable, or that 72–100 s is right.
- **Ice still reads as a pale disc** (no reflection, no skating audio), and the kicker still reads
  as a white sheet from above rather than a jump.
- **No pause screen, no settings, no touch/gamepad.** Music never stops for the end panel.
- **Perf unmeasured.** No fps counter was ever added; the gate lines, thumbnails and denser forest
  have not been profiled on a weak GPU.
