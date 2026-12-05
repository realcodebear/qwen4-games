# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, thread the slalom gates and hit the
star target before the timer dies. **9 mountains**, each introducing one new idea, plus 3 bonus
objectives per run.

- Hook in 10 s: already at 122 km/h with snow spraying off the board.
- Loop: gate (+250) + ring (+200/+350) + boost (+120) + powder (+150) + trick score vs countdown;
  bail = tumble + −4 s; **bonus objectives** (+500…+900 each, NO BAILS resolved at the flag);
  1–3 stars from score targets, **CLEAN RUN** badge, best saved per mountain; `#all`, `#lvlN`,
  `DBG.start(i)`, `window.tp(z)`. Debug hashes: `near`, `nosky`, `nosun`, `nobloom`, `nop`, `cam`.
- Controls: ←/→ carve, ↑ tuck, SPACE hold=ollie, in the air ←/→ spin, ↑/↓ flip, SHIFT grab,
  R restart, **Esc/P pause**, Esc again on the end card = level select.

## Round history (condensed)
- **R0** first build. **R1** feel rewrite (carve model, chase cam, landing grades, chain, audio).
- **R2** art direction — per-mountain light rig, sky, procedural snow, rebuilt rider, glass HUD.
- **R3** content — 9 mountains, logs, blue ice, air rings, boost strips, avalanche chaser, banners.
- **R4** contrast + depth — hard sun rig, baked snow shading, rear-view avalanche mirror, landing
  ring + spin dial, 3 bonus objectives, chain pill, procedural music.
- **R5** playthrough polish — scale/framing, gates rebuilt with a luminous line on the terrain,
  NO BAILS moved to `endRun()`, HUD re-stacked, real level-select thumbnails, camera can't clip trees.
- **R6** bugs, controls, camera, game feel — **shadow camera was never `updateProjectionMatrix()`d**
  (the game had almost no shadows), camera rebuilt, near ridges added, air retuned, avalanche
  mirror fixed end to end, NO BAILS always present, forest variety, real pause, end card fixed.

## R7 (this round) — VISUAL QUALITY & ART DIRECTION

### The 10 worst problems (18 screenshots: menu, select, lvl 1/2/3/6/9, carve, air, trick, crash, win)
1. **THE SKY WAS A FLAT CREAM WASH.** `paintSky` painted 34 (before: 46, `lighter`-composited)
   cloud ellipses up to 570×46 px onto a 1024×512 canvas — roughly **10× the canvas area**. They
   overlapped into one opaque pale sheet, so 40 % of every frame was blank cream and no mountain
   ever had a sky. This single bug was the reason every previous round "looked flat".
2. **BLOOM WAS SMearing THE MOUNTAIN.** Threshold 1.85 was *below* the linear radiance of
   sunlit snow, so the snow itself bloomed and the whole hillside blurred into milk.
3. **NO COLOUR TEMPERATURE AT ALL.** One flat blue-grey over everything. Real snow has a warm low
   sun and a blue sky fill; without that split the frame has no air, no depth, no art direction.
4. **BLOOM + SUN SPRITE BLEW OUT.** The sun billboard was 118 units wide at 600 m (a 11° disc) at
   opacity .75 additive — a screen-wide smear, not a sun.
5. **TREES WERE MINT-GREEN CANDY CONES.** Four stubby cones, a white snow shelf on *every* tier
   (striped candy-cane read), no visible trunk, and no contact shadow, so 900 of them floated on
   the hillside.
6. **THE PISTE HAD NOTHING IN IT.** No rocks in view, no set dressing, no lift, no scale cue.
   Straight sections were an empty white sheet with two bare blue wedges for banks.
7. **FAR MOUNTAINS WERE WHITE PARTY HATS.** Every massif was cone + a cap at .44 r / .38 h in pale
   material, 80 % mixed into the fog: readable as white triangles standing in the sky.
8. **GATE POLES FILLED THE FRAME.** A 5.2 m pole at r .17 passing 3 m from the chase camera took a
   third of the screen; the START gantry sat at z = −8 so the camera spent the first second
   skiing out from under a 20 m orange banner.
9. **FOGGED / HAZED EVERYTHING PALE.** Fog colour mixed 46 % into a light blue and the far peaks
   80 % — the entire mid-ground dissolved into one value.
10. **HUD TEXT LANDED ON THE ACTION.** `#msg` ("LOG! −4 SECONDS", "MISSED GATE") sat at 24 % dead
    centre over the rider and the line you were reading; the snow-capped log was a pure-white slab
    that read as a rendering bug at night.

### What I changed
- **Sky rebuilt.** A five-stop gradient with a hard value break (deep indigo → mid → a *warm*
  horizon band), and **11** well-spaced cumulus decks each drawn as a shaded underside + a lit top.
  The deep blue is now visible and the sky has weather, scale and a horizon to land on.
- **Bloom reined in** (threshold 1.85 → 5.2, radius .62 → .55; per-level 2.4–5.2) so only real
  emissives bloom, and the **sun sprite** shrank 118 → 62 with a tighter gradient.
- **Split-tone film grade** added to the post chain: luminance-preserving warm highlights /
  teal-blue shadows, per-mountain warm+cool vectors, saturation pulled 1.45 → 1.12, contrast 1.22
  → 1.30. This is the biggest single art-direction win of the round.
- **Light rig rebalanced**: hard warm key 4.3 → 4.6 with a violet-grey ground bounce, cooler dimmer
  sky fill, stronger rim; snow palette spread from bright cool white to **deep indigo shade** with
  a near-black hollow, plus a soft ambient-occlusion band down each bank.
- **Fog and massifs**: fog colour deepened and pushed further (300 → 340 far), and the far peaks
  dropped from 80 % haze to 52–66 % with the snow caps cut from .44 r/.38 h to **.27 r/.24 h** —
  they now read as layered rock ridges with snow on the summit, not white pyramids.
- **Trees rebuilt**: five drooping spruce tiers, a visible 2.9 m trunk, snow shelves on the upper
  three tiers only plus a small crown, and a **deep blue-green** needle colour. Plus one instanced
  **baked contact-shadow disc** per tree, offset down-sun.
- **NEW: a working chairlift on every mountain.** 64 m tower spacing, a sagging cable polyline,
  ~30 animated chairs, a station hut at the bottom, all instanced and shadow-casting. It fills the
  empty upper third of the frame, gives parallax and scale, and rakes long shadows over the piste.
- **Forest moved in**: trees now start 2 m off the piste edge with a pow-distributed spread instead
  of 80 m out, so the bare blue bank wedges are framed by trees. Rocks got snow caps, contact
  shadows and a smaller silhouette.
- **Gates slimmed**: pole 5.2 m/r.17 → 3.9 m/r.11, band and pennant proportionally smaller; the
  START gantry moved from z −8 to **−34** so you ride out from under it.
- **The log** no longer has a white slab on top (narrower, night-aware snow), and **`#msg` moved
  to 23 %/38 px** so it stops covering the rider and the line.
- Terrain normal map strengthened (.5 → .85) so the corduroy catches the low sun.

Verified with shot.mjs: menu, level select, lvl 1/2/3/6/9, carve, tuck, ollie, spin + dial,
crash, fail card, win card — **zero console errors** in every run.

## Still weak (be honest — R8 starts here)
- **The banks are still smooth wedges.** Trees frame them but the hillside itself has no rock
  outcrops, no gullies, no cliff bands — on a low-sun level it is one long blue triangle.
- **The near-field piste is still a white sheet.** The carved trail ribbon is thin and the drifts
  are subtle; nothing breaks up the 20 m of snow in front of the camera at 122 km/h.
- **The chairlift is set dressing only.** No collision, no interaction, no "ride the lift" beat,
  and the cable is a 1 px line — it should thicken with distance and catch a specular.
- **The avalanche mirror is still not dramatic** (carried from R6): at 40–90 m the slab still
  reads as "snowy valley". It needs a taller, darker plume over the ridge line.
- **Difficulty is still untuned against a human.** Only the autopilot, teleports and scripted keys
  have played it. Gate spacing ≈ 76 m at 34 m/s is a gate every 2.2 s; nobody has verified a
  3-star run is achievable after the R5 narrowing and the R6 air retune.
- **No touch/gamepad support, no settings, no fps counter.** Perf is unmeasured; R7 added an
  instanced shadow-disc pass for ~900 trees, chairlift matrices updated per frame, and 5 tree
  tiers instead of 4 — none of it has been profiled at 1280×720.
- **Ice still reads as a pale disc** (no reflection, no skating audio) and the kicker still reads
  as a white sheet from above rather than a jump.
