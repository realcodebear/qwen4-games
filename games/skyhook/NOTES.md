# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES with perfect releases, fill the SKY FLOW meter
for a x2 score, beat par for 3 stars. WASD move, SPACE jump, Q/E turn camera, P pause, M music.
**12 skies** (three named challenges each) + an ENDLESS "SKY RUN".

## Round history (compressed)
- **R0–R2**: 6 levels → pendulum rope → star saves / level select → art direction pass.
- **R3**: content — launch pads, storm wisps, updrafts, drifting isles, ENDLESS mode.
- **R4**: 10 sky palettes, camera rewrite, score/flow systems, web-audio music, wisp ZAP.
- **R5**: playthrough polish — the swing swings, landing prediction, correct PERFECT rule.
- **R6**: LOOK + LEVELS + CAMERA — atmosphere, generated 7–14-isle S-curved courses.
- **R7**: ART DIRECTION — sky shader rewrite, shader sun, grade pass, new light rig, mesas.
- **R8**: CONTENT — SKY GATES (+3 s, slingshot), STORM MINES, skies 11–12, endless scenery.
- **R9**: PERF (island baking, ~800 → ~60 draw calls), SKY FLOW meter, gate pillars + edge
  arrow, mine telegraph, palette rewrite, 3 named challenges per sky, player halo.

## R10 — FULL PLAYTHROUGH POLISH. The 10 worst things I saw (shot.mjs, 21 screenshots)
1. **The distant scenery was the single worst thing in every frame.** Far isles were a squashed
   dome on a thin cone in ONE flat unshaded colour, placed 240–1000 m out at random sizes, so
   from any angle they were an ellipse — the frame filled with flat saturated "puddles" of paint.
   Every round since R7 had noted this and none of it worked, because it kept blaming saturation
   when the real bug was SHAPE + unbounded apparent size.
2. **The mid-distance parallax spires had the same bug**: a green cap cylinder WIDER than its
   body, parked 38–118 m to the side at eye level, so you looked straight down on a flat plate.
3. **Everything glowing clipped to white.** Bloom ran at strength 0.62–0.92 over emissive 1.1–2.2
   materials, so rings, orbs, gates and the gate pillar were featureless white blobs.
4. **The player disappeared mid-flight.** Three causes stacked: the rim halo had `depthTest:false`
   so it was painted OVER the world, the PERFECT spark burst was centred ON the character with
   big additive points, and two concentric shock rings fired on every perfect release — the exact
   frame you want to read was a bullseye with no person in it.
5. **The rope was a fat white lightsaber** (radius 0.085, emissive 2.2) cutting the frame in half.
6. **Floating score text printed on top of itself** — "PERFECT! +ORB +200" was literally two
   strings overlapping, and a fast chain left three "PERFECT! +180" lines over the play area.
7. **The milestone banner sat at 38 % of the screen**, dead centre over the ring you aim at.
8. **Ten ring-distance labels** could be on screen at once, stacked down the middle of the frame.
9. **World markers kept printing over the win / lose panels** ("GATE 57m" sat on the win card)
   because the DOM markers were only hidden by the play-mode branch of the HUD update.
10. **Scores were meaningless**: 27 892 for a 25 s tutorial (180×combo perfects × the x2 flow,
    plus an 18/s time bonus). And **P pause had no visual** beyond a 15 px hint line, so it read
    as a crash.

## R10 — what I changed
- **FAR ISLES REWRITTEN** (`makeFarIsle`). They are now BAKED STEPPED MESAS: a jittered top
  plate, a soil lip, three tapering rock shelves, a jittered jagged keel, an offset shoulder
  shelf and 1–3 skyline spires — one mesh each (was 6–9), vertex-coloured dark toward the keel
  and hazed by their REAL distance. Placement is now a RING around the course at a real distance
  D with `scale = D*(0.05…0.11)`, so the apparent size is bounded by construction (3–7°) — that
  is what the old version never did. Distant isles lose their green top (it read as "land I can
  reach" and as a pale plate).
- **MID SPIRES**: pushed out to 62–172 m lateral and 24–58 m below the course, cap inset below
  the body radius, cap jittered, and every one gets a tree + boulder so the top is never a bare
  ellipse. Haze raised 0.42 → 0.54.
- **GLOW TUNE**: bloom 0.30–0.46 strength at threshold 0.86 (was 0.62–0.92 at 0.95), every
  emissive material cut 30–45 %, ring/orb/gate/pillar sprite glows cut ~50 %.
- **PLAYER READABILITY**: halo is depth-tested, capped at 0.40 opacity and tightened to 1.85 m;
  the perfect burst is thrown down-and-behind and smaller; ONE shock ring instead of two; the
  character is 18 % bigger and its emissive trim is brighter.
- **ROPE** is a thin tapered warm cable (0.055 → 0.030, emissive 0.8) with a small hook head.
- **HUD/TEXT**: float texts are throttled to one per 0.7 s and never overlap a live one; the
  milestone banner moved to 15.5 % and shrunk; ring markers capped at 3; the bar labels and the
  "TO BEACON" readout are brighter and shadowed.
- **OVERLAYS**: `setMode` now hides the markers, the gate arrow and the crosshair, so nothing
  leaks onto the win / lose panels. **P pause got a real card** (blur + PAUSED + key list) and
  hides the hint chip while up; leaving a level un-pauses.
- **SCORE RETUNE**: perfect 90×chain (was 180), orb 80+20×chain, time bonus 9/s, clean bonus 750.
  A full sky now lands around 8–12 k instead of 27 k.
- **ISLAND SURFACE RELIEF**: islands over 5 m radius get two low grassy rises and a rock
  outcrop (baked into the same prop mesh, no extra draw calls) so the launch isle is not one
  featureless green plate. Far-isle minimum distance raised 640 → 820 m so none clip the frame
  edge as flat slabs.

## Verified with shot.mjs (zero console errors in every run, 60 fps on sky 12)
Start card · sky 1 opening + hooked swing · autopilot chains on skies 1/4/11/12 · PAUSE card ·
WIN panel (stars + ✓/✗ challenge row + NEXT → sky 2 loads) · LOSE panel · SKY RUN endless ·
level select with all 12 skies (`#all`).

## Still weak (honest — R11 starts here)
- **The player is still lost in the busiest frames.** It reads well at rest and mid-swing, but
  when you are directly under the ring you just hooked, the torus + swirl still sits on top of
  it. The real fix is a silhouette pass (backface outline or a depth-prepass stencil) which I
  did not have time for.
- **The launch island is less flat but still a plate.** The two rises + rock outcrop help, but
  the start camera still looks straight down onto it; it wants an establishing pull-back that
  shows the course for the first second of a level.
- **The HUD centre column still sits over the sky** where the next ring usually is; the ring
  marker suppression zone is a guess (330 px) rather than a projection.
- **Difficulty is still mostly "further apart"**. Skies 5–10 add crumble/drift/wind in the same
  order; there is no level that changes the RULES (one ring only, no gravity assist, moving beacon).
- **No touch controls**, and aim assist is still mouse-only.
- **Endless SKY RUN has no unlock ladder** — ranks are printed but nothing is saved per rank.
- **No god rays / weather**, and the cloud sea below is still a flat wash of sprites.
- **Autopilot is a weak test proxy**: it chains perfectly but never misses a gate, so it says
  nothing about whether the levels are FUN, only whether they are beatable.
