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

## Rounds 1-23 condensed (see git history for detail)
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
24   THE FOAM FIELD: a per-river canvas baked from the real hazard list (boil trains downstream of
     every obstacle, baseline thalweg churn, eddies erased to glass), sampled by the water shader.
     Thalweg stays deep, canyon palette cooled + a second mirrored skylight so neither wall goes
     black, menu fold fixed, geyser SFX + scalded rim, ridge silhouettes toned to the sky.
25   Whitewater was a field of 84 px streaks scaled to 18 m long = a motion blur; it is a BOIL of
     round lumps and near-square instances now. Water noise de-stretched 6:1 -> 2.4:1. Every cliff
     ledge was a dark maroon card; slabs share the bank emissive family. Gates got a 2.6 m apron +
     chevrons + a distance-faded guide beam. Confetti z-index, touch tiles gated to `hover:hover`,
     dead CHAIN chip hidden, HUD column tightened. 60 fps, zero console errors.

## Round 26 — bugs, controls, camera and game feel
16 PNGs: menu, #all menu, four frames of the first 3 s of paddling, a gate approach, a max-boost
frame, river 22, storm, gauntlet, a scripted capsize + mash recovery, Hot Seat, win panel, and a
full `&t=` self-test (l0/g1/air/trick/gau/hot/flip/kill/win) at 60 fps. The 10 worst problems:
1. **THE WAKE WAS A GIANT CYAN CHEVRON CARPET.** The wake quad was 4.6 x 9 m centred 6.4 m BEHIND
   the raft while the lens sits 8.7 m back — two thirds of it was behind the camera or a metre from
   the glass, so every frame had a huge pale additive wash over the bottom half of the river. It is
   a 3.4 x 5.0 m collar at P.z-3.3: entirely in front of the lens, hugging the hull. Biggest single
   visual change of the round.
2. **THE GATE BANNERS READ "GA(triangle)TE 1".** The green "next gate" arrow was pinned to world
   y = 5.6 — exactly the banner cloth — so a green triangle printed through the words on every gate
   in every frame. It is a long-range cue only now (>42 m out), over the WATER gap at y = 1.5, and
   fades itself out as you close in.
3. **THE CALL-OUTS FOUGHT EACH OTHER.** bigPop overwrote itself (a capsize ate a geysers cue), an
   ordinary gate fired BOTH the world float and the 52 px band with the same words, and a capsize
   fired bigPop + floatText + the MASH counter together. There is now a real POPQ slot (max 3 deep,
   stale entries dropped after 1.4 s), ordinary gates are quiet, capsize has one call-out.
4. **FLOAT TEXT RAN OFF THE SCREEN.** "CAPSIZE!" and "GATE +150 +3s" clipped at the right edge: the
   clamp used the UNSCALED width while the element draws at up to 1.35x. The margin covers the scale.
5. **THE SPEED BLUR ATE THE BEST MOMENTS.** At full boost uSpeed hit 1.0 and the whole 3D frame went
   soft (only the DOM stayed sharp). Capped at 0.5 and the tap spread halved.
6. **THE BOOST TUBE READ AS BROKEN.** It drained at 0.75/s to zero, so the one reward meter was a
   dead grey bar most of the time and the tier label flickered 5 -> 1 mid-frame. Slower bleed (0.58),
   a live floor, a 7% minimum fill, and a bank graze costs 0.62 of the tube instead of 0.42.
7. **THE TRICK METER LYED.** It appeared the instant the hull left the water at 0° with the bar
   already FULL and glowing (frac<0.12 counted as "near a whole turn"). It now needs 0.45 m of air
   plus real air time or a spin input, and 0° reads as empty.
8. **THE LENS RAN INTO ROCKS.** The hull clears a boulder and the lens arrives 9 m later, straight
   into it — a rock filled the frame while you were recovering from a hit. Rocks, the rockslide
   boulder and strainer logs now LIFT the lens over their tops, scaled by how directly they block.
9. **A SCRAPE TURNED THE FRAME INTO A WALL OF SAND.** Pinned to a bank the lens kept 86% of the
   raft's own x, so half the screen was empty beach and none of the river you had to run was visible.
   The channel centre takes over as you drift toward a wall.
10. **THE HUD BOTTOM WAS TWO SQUASHED ROWS 20 px FROM THE FRAME EDGE**: a 9.5 px "BOOST / TIER"
    header touching a 15 px tube, and a bare text hint over the water. One instrument plate now:
    330 px tube, 18 px bar, 11 px labels on a soft scrim, hint on its own pill, shorter copy.
    Also fixed: "NEW RECORD!" no longer fires on a first clear or a tie (it compares against the
    previous best); Hot Seat's "RIVERS" button (which restarted river 1) is now "GAUNTLET"; the foam
    baseline churn is roughly doubled with a 1.45 shader gain, because river 1 was a smooth blue
    sheet — a lot of "rapids" with no rapids in it.

## Still weak — round 27 starts here
- **The banks are still a vast featureless plain.** On sunset/storm the apron between the water and
  the canyon wall is a big flat sheet with a handful of rocks — the emptiest thing in the frame.
  Not fixed, only framed better (fix 9). It needs real ground detail: gullies, scree fans, a wet-sand
  band at the waterline, or a normal-mapped bank.
- **The bare wall above ~13 m is still a smooth sheet** and the strata ledges still read as flat
  paper plates pinned to the face. Close-range displacement or a normal map, not another colour tweak.
- **The whitewater churn is now stronger but BLOBBY** — the doubled baseline reads as soft white
  clouds rather than structure. Carry the round-25 boil shape into the baked field, or merge the
  instanced layers with the foam map (the two churn systems still only roughly agree).
- **Nobody has autopilot-played 23 rivers.** Par times, the 60% gate goal, the shed thresholds and
  HOT_T are still arithmetic, not play. Still the single biggest unknown.
- **Call-outs are better but not designed**: the POPQ slot sits at 27% and the MASH counter at 39%
  with no shared baseline, so a busy stretch still stacks three things vertically.
- **No progression beyond paint.** Shed is 7 colours. No medal ranks, no streak bonus, no unlockable
  raft TYPE, no daily/seeded run. Hot Seat has no ghost/leaderboard and its river never loops.
- Dead code: MAT.cliff / MAT.rampEdge / GEO.lantern / MAT.wood2. Water shader is the biggest frame
  cost. No gamepad. The raft crew are two small blobs and the paddles are thin sticks — the raft
  itself is now the least detailed thing in the frame.

