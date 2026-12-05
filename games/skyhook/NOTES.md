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
- **R8**: CONTENT — SKY GATES (+3 s, slingshot), STORM MINES (perfect release disarms them),
  skies 11–12, endless scenery that walks with the player.

## R9 — FUN + DEPTH round. The 10 worst things I saw (shot.mjs, 14 screenshots)
1. **The frame crawled.** Every island baked ~60 individual meshes (4 grass clumps × 11
   blades, 2 trees × 4 parts, boulders, cap, lip, body, tip). A 14-isle course was ~800 draw
   calls, so headless ran at roughly 1 fps and the game clock advanced ~1 s per 30 s of wall time.
2. **Gates were still invisible.** The R8 note stands: nothing points at a gate, so a player
   flies a whole course and never learns the mechanic exists.
3. **Skies 1/2/4/5 were still a single brown-olive hue** end to end — the fog, the cloud sea
   and the distant isles were all tinted with the same warm horizon colour.
4. **Sky 1 was a 9-isle-none tutorial** with no gate: the game taught nothing for its first
   two minutes of play.
5. **Island keels were dark cones** (an untouched R7 note) and the far isles read as flat
   saturated "puddles" on the horizon.
6. **Storm mines were live bombs from frame 1** — no telegraph, no counterplay window.
7. **Two reasons to replay a level** (all orbs, under par) and the win panel never said what
   you missed.
8. **Par was `(n-1)*5.5+8`** — a formula on the isle count, so a long winding sky paid the
   same as a short straight one and the 3rd star was free.
9. **The player was a 20 px speck** with no rim light against a bright sky.
10. **The sky-select screen did not fit a 720 px window** — the title was clipped off the top
    and BACK sat off screen.

## R9 — what I changed
- **PERF: islands are baked.** New `bake(parts)` helper (mergeGeometries) turns each island
  into 1 rock mesh + 1 prop mesh + a spore cloud, and each tree/grass clump into 1 mesh.
  ~800 draw calls → ~60. (Also fixed a latent bug: `tufts()` was called with 5 args for a
  6-param signature, so `n` was undefined and every island had ZERO grass.)
- **SKY FLOW meter** (`flowAdd`, HUD chip + bar): perfect releases, gates, orbs, checkpoints,
  wisp zaps and mine clears fill it; it doubles every score at full and drains faster while
  you are standing on the ground, so chaining is now worth more than playing safe.
- **GATES ARE NOW FINDABLE**: a 30 m cyan light pillar over every gate, a "SKY GATE AHEAD"
  toast inside 52 m, and an off-screen EDGE ARROW with the distance whenever the nearest gate
  is behind you or off frame.
- **MINE TELEGRAPH**: mines sleep (dim, slow) until you are within 40 m, then arm over 0.7 s
  with a shock ring, a beep, a flare and a faster spin — and only arm past 55 % before they
  can hurt you. That is the beat you can read and react to.
- **PALETTE REWRITE** for all 12 skies: every palette is now a deliberate complementary pair,
  all carry a real `cold` colour, the fog is 84 % cold (was 55 % warm) and the cloud sea is
  cold — so the frame finally has warm-top / cool-bottom instead of one brown wash.
- **ROCK**: brighter base but desaturated toward its own luma, so keels have a lit face and
  far isles read as stone in haze instead of neon pancakes.
- **CONTENT**: sky 1 is now 9 isles with a gate (skies 1–3 all have one), so the gate is
  taught in the first minute. Par is computed from the real path length; time = par*2.3+14.
- **GOALS**: three named challenges per sky — ALL ORBS / UNDER PAR / (ALL GATES on a gate
  sky, CLEAN RUN with no falls elsewhere) — each shown ✓/✗ on the win panel, with the stars
  now coming from all three. `S.falls` is tracked from `respawn()`.
- **READABILITY**: warm rim halo + trail-coloured core glow behind the player (brighter with
  speed and flow), ring labels no longer print on top of the timer/score chips, and the
  sky-select screen fits 1280×720 with the title and BACK button visible.

## Verified with shot.mjs (zero console errors in every run)
Start card · sky 1 opening · sky 11 THUNDERHEAD (gate pillars, gate arrow, flow meter,
autopilot chain) · sky 12 AURORA RIFT · level select with all 12 skies (`#all`).

## Still weak (honest — R10 starts here)
- **Far isles still read as flat discs.** They are hazier now but the silhouette is a squashed
  dome; they need the same "wide mesa with a stepped shelf" treatment the near scenery got.
- **The win panel and lose panel have never been seen in a screenshot** — the headless run is
  too slow to reach a beacon in the time budget, so the new ✓/✗ challenge row is unverified.
- **Flow is invisible in motion.** The bar exists, but nothing in the world changes at full
  flow except the halo; it wants a trail change, a music layer and a screen tint.
- **No touch controls**, and aim assist is still mouse-only.
- **Difficulty curve is still mostly "further apart"**. Skies 5–10 add crumble/drift/wind in
  the same order every time; there is no level that changes the RULES (e.g. one ring only,
  no gravity assist, a moving beacon).
- **Endless SKY RUN has no unlock ladder** — ranks are printed but nothing is saved per rank.
- **No god rays / weather**, and the cloud sea below is still a flat wash of sprites.
- **Autopilot is a weak test proxy**: it chains perfectly but never misses a gate, so it says
  nothing about whether the levels are FUN, only whether they are beatable.
