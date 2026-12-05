# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, and in the air the same rhythm **spins the raft for
trick points**. Three modes: **23 RIVERS**, the endless **GAUNTLET** (gates refill the clock) and the
60-second **HOT SEAT** score attack. Plus **TIME TRIAL** ghosts.
**Core loop:** 23 rivers (60-130 s) + Gauntlet + Hot Seat. Thread slalom gates (+150, PERFECT +240,
+3 s), **ride a GEYSER on the beat** (+150, 8 m launch, but clip the rim and it shoves you sideways),
**thread the narrows** (+220), **hop the log-jam strainers** (+190), **spin free of eddies** (+160),
**send the drops** (+320), current boosts (+40), kickers through star tokens (+120 BIG AIR),
**spins FRONT/BACK/DOMBLE/TRIPLE (+160 x n²)**, crates, time gems (+5 s), slipstream lanes,
cross-currents, near-miss rocks (+25), log hops (+60 AIR), leaping salmon (-2 s), rockslide boulder
(+300), whirlpools / spike reefs / drifting logs / banks (3 hull hearts). x1->x5 chain.
1-3 stars, best time + ghost per river, best Hot Seat score, **7 raft paint jobs unlocked by stars**,
`#all` opens everything, `#tt` TT, `H` = Hot Seat.

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); water = custom ShaderMaterial (waves, analytic normals, thalweg depth
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog, flow field) + TWO
  world-anchored whitewater InstancedMesh layers driven by a FIELD (base noise + gaussian pile behind
  every hazard, minus a dip inside every eddy).
- **Round 24 — THE FOAM FIELD.** foamInit()/foamBake() paint one 160x1024 canvas PER RIVER from the
  hazard list: every rock/kicker/drop/strainer smears a boil train downstream, the thalweg gets
  baseline churn, every eddy is erased to glass. The water shader samples it (uFMap/uFZ0/uFZ1/uHW),
  breaks it up with the flow noise and mixes it into the surface. First time the water knows WHERE
  the obstacles are.
- Banks: 13-point profile x canyon factor, geometry AND colours displaced by ONE function dispY;
  instanced cliff slabs / spires / shore scree / driftwood, merged plants, reeds, pebbles, 5 jittered
  STRATA shelf ribbons, 2 ridge layers. THREE lights now: key + TWO mirrored skylight fills
  (bounce / bounce3) so neither canyon wall can go black.
- Post: RenderPass -> UnrealBloom HALF res -> grade S-curve/split tone/vignette/streaks/grain -> Output.
- **RAFT SHED**: 7 paint jobs gated on total stars 0/4/10/18/28/40/54.
- **Modes**: startLevel i = river, "g" = gauntlet, "h" = HOT SEAT (G.hot / G.hotTarget / HOT_T /
  save.hotBest + save.hruns).
- Placement is a constraint solver: hazards re-roll z until clear of every other set piece.
- DBG getters are test triggers l0..l22, gau, hot, gy1, gy2, air, trick, win, kill, retry;
  window.RAP exposes scene/info/fps; self-test #all&t=l0@0,g1@2200.

## Rounds 1-23 condensed
1-4  Feel + art overhaul, then content: drift logs, kickers + star arcs, crates, whirlpool capsize,
     Gauntlet, gates refill the clock, x1-x5 multiplier, PERFECT gates, procedural music.
5-11 Teach pops, touch pads, slow-mo death cam, crew rebuild, TIME TRIAL ghost, slipstream lanes,
     cross-currents, time gems, spike reefs, rivers 12-14, thalweg pull, stroke splash + hull squash.
12-14 Art pass, then AIR TRICKS / THE NARROWS / SALMON / ROCKSLIDE, rivers 15-17, occlusion fade.
15-16 Live RIVER GOALS card, itemised win/lose panels, camera tracks the air, exposure rebalance.
17-18 Strainers, eddies, drops, rivers 18-20, gauntlet graduation, generated goal line,
     constraint-solver placement.
19   Erosion gully in dispY, 5 STRATA ribbons, whitewater double rotation fixed, camera roll clamped.
20   RAFT SHED, menu reworked for 720p, cliff slabs buried, 60 fps restored.
21   Whitewater rebuilt as two dense instanced layers, full-speed entry, A/D from the menu.
22   Fog to 40-48 m, dawn sky recoloured, whitewater given STRUCTURE per hazard, exposure fixes.
23   SPOUTS (geysers), HOT SEAT mode, rivers 21-23, #levels.xl so 25 cards fit 720p.

## Round 24 — the water finally knows where the rocks are
1. **THE WATER WAS A SMOOTH BLUE SHEET.** Root cause: noise can only make GENERIC texture, never
   whitewater that belongs to a rock. Built the FOAM FIELD — a per-river canvas baked from the real
   hazard list (boil trains downstream of every obstacle, baseline thalweg churn, eddies erased to
   glass), sampled by the water shader and broken up with the flow noise. Plus whitecaps.
2. **The thalweg never darkened** (ramp hit uShal by e=0.6): the deep water now stays deep through
   the middle half, so the river has a readable dark line and the whitewater pops against it.
3. **EVERY WALL WAS BRIGHT ORANGE CARDBOARD**, and fixing that **made the shade wall a black slab** —
   palette cooled, ledges dropped below the bank, band jitter halved, and a second mirrored skylight
   (bounce3) added so neither canyon wall can go black.
4. **THE MENU HID ITS OWN INSTRUCTIONS** below the fold at 720p; card padding and roster margins
   squeezed so "stars 0 / 69 — finish a river to unlock the next" is on screen.
5. **THE GEYSERS WERE SILENT and PURE UPSIDE.** SFX.geyser is a three-layer procedural blast (rumble
   + pressurised hiss + fallout collapse) with distance scaling; and skimming the scalded rim
   mid-blast now throws you sideways (+5.2 lateral, boost cut to 55%, "SCALDED RIM"), so you have to
   commit to the vent instead of drifting through it.
6. Distant ridge silhouettes were near-black against the sky; they now take the sky tone.

## Round 25 — full-playthrough polish: the canyon stopped being cardboard
25 PNGs: menu, #all menu, first seconds, gate pass, PERFECT gate, air, win, wipe-out, storm,
storm with SLABS hidden (diagnostic), river 21, and a 6 s paddle run with the fps overlay.
The 10 worst problems found, and what was done about each:
1. **THE WHITWATER WAS A LONG-EXPOSURE MOTION BLUR.** texRapids drew 230 streaks up to 84 px long in
   a 256 px tile and every instance was then scaled 2-4 m wide x up to 18 m LONG. Several hundred of
   those down the channel = a radial hair field over the whole river. texRapids is now a BOIL: 70
   soft round lumps + short 6-22 px ripples + speckle, and the instances are near-square (aspect
   0.9-1.5 instead of 2.2-4.4). The single biggest visual change in the game.
2. **The water's own noise was 6:1 stretched** (n1 ran 0.055 x 0.014 cycles/m = an 18 m x 71 m
   feature) and was multiplied 1.10 over a 0.36 floor, i.e. near-black furrows beside near-white
   crests. Frequencies are ~2.4:1 now, the gain is 0.68 over 0.54, so tonal range comes from the foam
   masks and the reflection instead. A new isotropic three-layer CHURN FIELD (equal x/y frequency,
   scrolled downstream) replaces the old 5.75:1 near-field streak pair.
3. **EVERY CLIFF LEDGE WAS A DARK MAROON CARD.** bankMat carries emissive PAL.rock*0.46 @0.80; the
   slabs carried PAL.band*0.105 @0.85 — four times less ambient floor — on an instance colour mixed
   toward the near-black PAL.rock2. Slabs now share the bank's emissive family and bias to the pale
   seam colour. Verified on dawn (was maroon) and storm (was black; diagnosed by hiding SLABS).
4. **THE GATES WERE UNREADABLE TARGETS**: a 0.75 m deep additive bar seen edge-on from the chase cam.
   The target apron is 2.6 m with two chevrons pointing at the centre line, and each buoy now carries
   a soft cyan GUIDE BEAM that fades out between 35 m and 13 m — a long-range cue gone by the time
   you are under the arch (a constant beam read as two white posts across the frame).
5. **The win confetti rained OVER the result card** — "Time bonus 790" was unreadable. .screen is now
   z-index 8, above #confetti.
6. **Two 68 px grey touch tiles and a HOP tile sat in the frame on EVERY desktop shot.** They are
   hidden by a (hover:hover) and (pointer:fine) media query; the boost tube centres and the hint
   moves up. Touch devices are unchanged.
7. **"CHAIN x1" was a dead widget** — a permanent chip with an EMPTY bar in the HUD column on every
   frame of every run. Hidden until the chain is actually above x1.
8. HUD column tightened (river / gates / goals at x1), the hint strip sits lower and still auto-fades
   at 9 s, and the bottom band is now one clean row: hint, then the boost tube.
9. Re-verified the whole flow: menu -> PADDLE -> strokes/air/hop -> PERFECT gate (+240, +3 s) -> win
   panel -> wipe-out panel with the coaching tip -> restart. **ZERO console errors on all 25
   captures, 60 fps with the #fps overlay on.**
10. Kept everything: #all, #tt, ghosts, shed, music, every older hazard and river, the foam field.

## Still weak — round 26 starts here
- **The strata ledges now read slightly LIGHTER than the wall they hang on**, especially on storm:
  they are still flat-shaded plates and the "bedded" solve pushes the centre riverward, so up close
  a few look like paper plates pinned to the face. The real fix is close-range displacement detail
  or a normal-mapped bank, not another colour tweak.
- **The bare wall above ~13 m is still a smooth concrete sheet** (see the storm shot with SLABS
  hidden): no gullies, no LOD, and the ridge trees are still blob lollipops.
- **A pale cyan rectangle decal** (slipstream lane / gate apron family) still shows as a flat quad on
  the water at mid distance on some rivers. Feather its edges or drop it under the water.
- **Nobody has autopilot-played 23 rivers.** Par times, the 60% gate goal, the shed thresholds and
  the HOT_T numbers are still arithmetic, not play. This is the single biggest unknown left.
- **The foam field is STATIC** and is not shared with the whitewater instanced layers, so the shader
  churn and the decal churn are two systems that only roughly agree. Merging them is next.
- **Call-out clutter.** bigPop still overwrites itself if two loud events land in the same frame;
  it does not share the float row layout, and one gate fires "PERFECT!" and "PERFECT +240" together.
- **No progression beyond paint.** Shed is 7 colours. No medal ranks, no streak bonus, no unlockable
  raft TYPE, no daily/seeded run — every replay hook is "beat your best time".
- Hot Seat still has no ghost/leaderboard and its river never loops.
- Dead code: MAT.cliff / MAT.rampEdge / GEO.lantern / MAT.wood2. Water shader is the biggest frame
  cost; no god rays, foliage is still blob lollipops, no gamepad.
