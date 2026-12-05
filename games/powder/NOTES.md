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
  R restart, **Esc/P pause**, Esc again on the end card = level select.

## Round history
- **R0** first build. **R1** feel rewrite (carve model, chase cam, landing grades, chain, audio).
- **R2** art direction — per-mountain light rig, sky, procedural snow, rebuilt rider, glass HUD.
- **R3** content — 9 mountains, logs, blue ice, air rings, boost strips, avalanche chaser, banners.
- **R4** contrast + depth — hard sun rig, baked snow shading, de-whitened sky/fog, rear-view
  avalanche mirror, landing ring + spin dial, 3 bonus objectives, chain pill, procedural music.
- **R5** playthrough polish — scale/framing pass (narrower piste, closer cam, narrower FOV),
  gates rebuilt with a luminous line baked onto the terrain, NO BAILS payout moved to `endRun()`,
  HUD re-stacked so nothing overlaps, end screen turned into a real card, camera can no longer end
  up inside a tree, valley floor tilted onto the fall line, peaks pushed out of the corridor,
  per-mountain painted level-select thumbnails, menu now shows stars/rank/next mountain.

## R6 (this round) — BUGS, CONTROLS, CAMERA, GAME FEEL

### The 10 worst problems found by playing it (20 screenshots: menu → select → 4 levels → tricks → pause → win/fail)
1. **THE GAME HAD NO SHADOWS AT ALL.** `sun.shadow.camera` was resized to ±46/±52 but
   `updateProjectionMatrix()` was never called, so three kept its default ±5 m ortho box. Only a
   10 m patch around the rider could cast — the mountain, the forest and the rider were all
   floating on unshadowed white. This one line was the single biggest reason every frame looked
   like flat pastel cardboard.
2. **40 % of every frame was blank sky.** The camera looked at the rider's *chest*, which put the
   horizon dead centre, and the far massifs sat 1250 m out hazed 88 % into the fog, so the whole
   middle of the screen was an empty white band with nothing in it.
3. **Ollies were not jumps.** `pop(4.5 + c*8.5)` with G=25 gave a 0.4–1.4 m hop over 0.4–0.8 s.
   The whole game is a trick game and the rider barely left the snow; kickers were worse.
4. **Carving was disorienting.** camRoll up to ±11° plus a look-at direction biased 68 % toward
   the fall line made the horizon swing across the hillside every time you edged over, and you
   lost sight of the corridor you were racing down.
5. **The avalanche rear-view mirror was broken.** It sat at rider height 15 m back and aimed at a
   fixed point 60 m behind, so on a 0.35 slope it looked straight into the hillside; and the slab
   dome was 118 × 52 m, so the lens was frequently *inside* it. It rendered as a grey/dark blob —
   the signature mechanic of mountain 8 read as a rendering bug. The slab was also invisible past
   60 m, i.e. exactly when you first glance at it.
6. **The NO BAILS +800 bonus could never fire.** `setupBonus()` did `.slice(0,3)` over the
   definition list, so the three slots always filled with rings/tricks/combo and the only `end:1`
   objective was never in the list — `endRun()`'s payout loop never matched it. Dead feature.
7. **The piste floor was a featureless white sheet** with bright-white "pancake" drifts scattered
   over it like litter, and no near-field form anywhere.
8. **Trees were one repeated candy shape**: identical saturated green, a full white collar on all
   four tiers, one size family, no colour jitter beyond lightness. In The Chute 900 of them filled
   the frame.
9. **Level-select cards were nine copies of the same thing** — the CSS `.cap:before/after`
   white pyramid sat on top of every painted thumbnail, and the taller cards overflowed the
   720 px screen and clipped the header. Locked cards were indistinguishable.
10. **The end screen never stopped.** Music kept playing, the avalanche mirror kept rendering
    behind the card, the progress-bar label was unreadable on top of the bright fill, and Escape
    during a run dumped you into level select with no confirmation instead of pausing.

### What I changed
- **Shadows fixed** (`sc.updateProjectionMatrix()`, box widened to ±52, far 240). Long raking tree
  shadows now cross the piste — the mountain has real light and form again for the first time.
- **Camera rebuilt**: look-at dropped from chest height to knee height and pushed 11 + speed·0.42 m
  down the fall line, camera height 2.05 → 2.5, look lag 14 → 16, fall-line bias 0.62 → 0.76,
  camRoll halved to ±4.9°. The horizon now sits in the top fifth and the snow, gates and landing
  are always in frame; carving no longer swings the world.
- **A ring of NEAR RIDGES** (26 massifs at 380–820 m, darker rock, only 34 % hazed, kept out of
  the ±300 m corridor) gives the sky an edge to land on. Sky gradient bottom stop deepened too —
  no more white wash at the horizon on any mountain.
- **Air and tricks retuned**: ollie `8 + c*12.5` (1.3–2.4 s of air, up to 8.5 m), kicker
  `speed*0.72` capped at 23 (up to ~2 s), mogul `speed*0.34`, "hard landing" threshold moved to
  −21 m/s so big air no longer always reads as a slam, spin/flip authority raised 18→23 / 13→15.
- **Avalanche fixed end to end**: the mirror camera now samples the terrain between rider and slab,
  clears the ridge by 15 m and looks *past* the dome; the dome is 118×52 m → 92×22 m and sits
  further back; the slab is visible from 160 m with an opacity ramp instead of popping in at 60 m;
  and it throws a rolling debris plume of spray and mist off its front edge.
- **NO BAILS is always one of the three objectives** and pays out at the flag again (+800, struck
  through the moment you bail).
- **Forest variety**: per-tree hue *and* saturation *and* lightness jitter, a per-tree silhouette
  width (narrow alpine spruce ↔ short wide one), thinner snow shelves on the upper tiers only,
  shelf snow de-whitened. 900 trees are no longer one repeated cone.
- **Drifts rebuilt**: 45 % fewer, smaller, longer, sunk 0.35 m deeper, shaded blue-grey instead of
  bright white. They read as wind-drifted snow now instead of scattered litter.
- **Powder no longer kills momentum** (drag 1.15 → 0.62 /s): you kept dropping to 55 km/h through
  every patch, which broke the whole speed fantasy for three seconds at a time.
- **Real pause**: Esc/P freezes the run behind a card with RESUME / RESTART / MENU and the control
  reference; music stops and resumes with it.
- **Level select**: CSS pseudo-mountains deleted, painted thumbnails taller and tinted from each
  level's own sky/summit/snow palette, a drawn padlock on locked cards, grid compacted so all nine
  fit on a 720 px screen.
- **Menus**: darker scrim and a much heavier drop-shadow so the title reads over any sky; end card
  stops the music, hides the mirror and avalanche chip, and its progress label got a hard outline.

Verified with shot.mjs: menu, level select, levels 1/2/3/6/7/8/9, carve, tuck, ollie, spin + dial,
crash, pause, fail card, win card — **zero console errors** in every run.

## Still weak (be honest — R7 starts here)
- **The avalanche mirror is better but still not dramatic.** It now shows ridge and sky rather than
  a blob, but at 40–90 m the slab is still cresting the hill behind you and the frame reads as
  "snowy valley". It needs the slab silhouette *over* the ridge line (a taller, darker plume) or a
  side-on secondary view.
- **The near ridges are still single sharp cones.** They fill the horizon but read as triangles,
  not massifs — they need a second offset ridge band and a snow/rock split, not one cone + cap.
- **The mid-ground of the piste itself is still thin.** Trees flank it, nothing crosses it: no
  rocks in view, no lodge/pylon/lift-line set dressing, no tracks or wind-carve detail on the snow
  between gates. Straight sections are still empty.
- **Difficulty is still untuned against a human.** Only the autopilot, teleports and my own scripted
  inputs have played it. Gate spacing is (len−130)/gates ≈ 76 m, which at 34 m/s is a gate every
  2.2 s and a missed one kills the chain — nobody has verified a 3-star run is still achievable,
  or that 72–100 s is right, after the R5 narrowing and the R6 air retune.
- **No touch/gamepad support, no settings, no fps counter.** Perf is still unmeasured; the near
  ridges added ~200 unlit cones and the shadow box doubled, neither has been profiled.
- **Ice still reads as a pale disc** (no reflection, no skating audio) and the kicker still reads
  as a white sheet from above rather than a jump.
