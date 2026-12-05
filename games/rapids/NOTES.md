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
12 PNGs reviewed (menu, first seconds, river 21 approach, gate pass, win panel, lose panel, plus four
intermediate water/palette iterations shot on the same river so the change was measurable).
1. **THE WATER WAS A SMOOTH BLUE SHEET — four rounds of shader tuning had failed.** Root cause:
   noise can only make GENERIC texture, never whitewater that belongs to a rock. Built the FOAM
   FIELD: a per-river canvas baked from the real hazard list (boil trains downstream of every
   obstacle, baseline thalweg churn, eddies erased to glass), sampled by the water shader and broken
   up with the flow noise so it never reads as a decal. Added whitecaps on the fast water.
2. **The thalweg never darkened.** The depth ramp hit uShal by e=0.6, so two thirds of the channel
   was pale aqua. The deep water now stays deep through the middle half and the brightness multiply
   came down, so the river has a readable dark line and the whitewater pops against it.
3. **EVERY WALL WAS BRIGHT ORANGE CARDBOARD.** The rock palette was warm and bright, the ledges were
   1.35x the bank and tinted cream, and the strata jitter folded each band into giant flat facets.
   Palette cooled and darkened, ledges now sit slightly BELOW the bank, band jitter halved.
4. **...which then made the shade wall a black slab.** Fixed properly instead of with emissive: a
   second mirrored skylight (bounce3) now fills the wall the first one cannot reach, and the strata
   band emissive is lifted toward the seam tone.
5. **THE MENU HID ITS OWN INSTRUCTIONS.** "stars 0 / 69 — finish a river to unlock the next" was
   below the fold at 720p. Card padding and roster margins squeezed; it is on screen now.
6. **THE GEYSERS WERE SILENT.** SFX.geyser is a three-layer procedural blast (ground rumble + a
   pressurised hiss + the fallout collapse) with distance scaling, fired on every eruption within
   52 m and again on a ridden spout. SFX.rim / SFX.spoutHiss for clipping it.
7. **A GEYSER WAS PURE UPSIDE.** Skim the scalded rim mid-blast and the steam throws you sideways:
   +5.2 lateral, boost cut to 55%, shake, steam burst, "SCALDED RIM" pop and a rim sound. Now you
   have to commit to the vent instead of drifting through it.
8. Distant ridge silhouettes were near-black against the sky; they now take the sky tone.
9. Verified after every edit: plain load, #all menu, river 1, river 21, win panel, lose panel.
   **Zero console errors on all of them.**
10. Kept: #all, #tt, ghosts, shed, music, every older hazard and river unchanged.

## Still weak — round 25 starts here
- **Nobody has autopilot-played 23 rivers.** Par times, the 60% gate goal, the shed thresholds and
  the HOT_T numbers are still arithmetic, not play. This is the single biggest unknown left.
- **The foam field is STATIC.** It never scrolls, never reacts to the raft passing through it and is
  not shared with the whitewater instanced layers, so the shader churn and the decal churn are two
  separate systems that only roughly agree. Merging them is the obvious next step.
- **The walls are still low-poly facets up close.** Better toned now, but a slab 3 m from the camera
  is still a big flat polygon; no close-range displacement detail, no LOD.
- **Call-out clutter.** bigPop still overwrites itself if two loud events land in the same frame;
  it does not share the float row layout.
- **No progression beyond paint.** Shed is 7 colours. No medal ranks, no streak bonus, no unlockable
  raft TYPE, no daily/seeded run — every replay hook is "beat your best time".
- Hot Seat still has no ghost/leaderboard and its river never loops.
- Dead code: MAT.cliff / MAT.rampEdge / GEO.lantern / MAT.wood2. Water shader is the biggest frame
  cost; no god rays, foliage is still blob lollipops, no gamepad.
