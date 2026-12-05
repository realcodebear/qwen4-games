# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, and in the air the same rhythm **spins the raft for
trick points**. Three modes: **23 RIVERS**, the endless **GAUNTLET** (gates refill the clock) and the
new 60-second **HOT SEAT** score attack. Plus **TIME TRIAL** ghosts.
**Core loop:** 23 rivers (60-130 s) + Gauntlet + Hot Seat. Thread slalom gates (+150, PERFECT +240,
+3 s), **ride a GEYSER on the beat** (+150 and an 8 m launch), **thread the narrows** (+220), **hop the
log-jam strainers** (+190), **spin free of eddies** (+160), **send the drops** (+320), current boosts
(+40), kickers through star tokens (+120 BIG AIR), **spins FRONT/BACK/DOMBLE/TRIPLE (+160 x n²)**,
crates, time gems (+5 s), slipstream lanes, cross-currents, near-miss rocks (+25), log hops (+60 AIR),
leaping salmon (-2 s), rockslide boulder (+300), whirlpools / spike reefs / drifting logs / banks
(3 hull hearts). x1->x5 chain. 1-3 stars, best time + ghost per river, best Hot Seat score,
**7 raft paint jobs unlocked by stars**, `#all` opens everything, `#tt` TT, `H` = Hot Seat.

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); water = custom ShaderMaterial (waves, analytic normals, thalweg depth
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog, flow field) + TWO
  world-anchored whitewater InstancedMesh layers, density driven by a FIELD: base noise + a
  gaussian pile behind every hazard, minus a dip inside every eddy.
- Banks: 13-point profile x canyon factor, geometry AND colours displaced by ONE function dispY;
  instanced cliff slabs / spires / shore scree / driftwood, merged plants, reeds, pebbles, 5
  jittered STRATA shelf ribbons, 2 ridge layers.
- Post: RenderPass -> UnrealBloom HALF res -> grade S-curve/split tone/vignette/streaks/grain -> Output.
- **RAFT SHED**: 7 paint jobs gated on total stars 0/4/10/18/28/40/54, recolouring MAT live.
- **Modes**: startLevel i = river, "g" = gauntlet gauntletCfg run, "h" = HOT SEAT hotCfg run
  G.hot / G.hotTarget / HOT_T 2000-3500-5000 / save.hotBest + save.hruns.
- Score: addScore x G.mult; bumpRun/setMult; hurt/missGate reset the chain.
- Music: musUpdate 8th-note groove, tempo follows boost + distance. M mutes.
- **Placement is a constraint solver**: hazards re-roll z until clear of every other set piece.
- DBG getters are test triggers l0..l22, gau, hot, gy1, gy2, nw1, sa1, dm1, ed1, dp1, air, trick,
  win, kill, retry; window.RAP exposes scene/info/fps; self-test #all&t=l0@0,g1@2200.
- Menu CSS: #levels.wide past 18 rivers, #levels.xl + body.dense past 20, so 25 cards fit 720p.

## Rounds 1-20 condensed
1-4  Feel + art overhaul, then content: drift logs, kickers + star arcs, crates, whirlpool capsize,
     Gauntlet, gates refill the clock, x1-x5 multiplier, PERFECT gates, procedural music.
5-11 Teach pops, touch pads, slow-mo death cam, crew rebuild, TIME TRIAL ghost, slipstream lanes,
     cross-currents, time gems, spike reefs, rivers 12-14, thalweg pull, stroke splash + hull squash.
12-14 Art pass, then AIR TRICKS / THE NARROWS / SALMON / ROCKSLIDE, rivers 15-17, occlusion fade.
15-16 Live RIVER GOALS card, itemised win/lose panels, camera tracks the air, shadows fixed,
     exposure rebalance, dead time cut, steering 2x.
17-18 Strainers, eddies, drops, rivers 18-20, gauntlet graduation, generated goal line,
     constraint-solver placement.
19   Erosion gully in dispY, 5 STRATA ribbons, whitewater double rotation fixed, camera roll clamped.
20   RAFT SHED, menu reworked for 720p, cliff slabs buried, emissive rock floor, 60 fps restored.
21   Whitewater rebuilt as two dense instanced layers, full-speed entry, darker wall rock,
     jittered strata, foliage emissive floor, A/D from the menu, half-res bloom.
22   Fog brought in to 40-48 m, dawn sky recoloured, whitewater given STRUCTURE per hazard,
     exposure and slab fixes.

## Round 23 — NEW CONTENT: geysers, a third mode, three new rivers
24 PNGs reviewed (menu, first 10 s, gate pass, kicker air, river 16 at x5, river 20 drops,
river 21, geysers erupting/launching, Hot Seat play, Hot Seat lose, Black Cauldron night, restart).

The ten worst things I could see, and what I did:
1. **THE GAME HAD NO MODE BEYOND "finish the river" or "go forever".** Added **HOT SEAT**
   hotCfg: a generated 2600 m gorge, 60 s on the clock, gates worth only +1.2 s, and a single
   number to beat (2000 / 3500 / 5000 for 1-2-3 stars). Win fires the instant the score passes the
   target; the card itemises score + clock bonus + hull, keeps save.hotBest and a run counter that
   raises the target, has its own HUD chip GOAL %, its own three-line goal card and its own lose
   card. H or the new menu card starts it; R and both panel buttons restart into it.
2. **EVERY HAZARD IN THE GAME IS SOMETHING TO DODGE.** Added **THE SPOUTS**: hot-spring geysers
   that breathe on their own 3.2-4.4 s clock — a swell, a hiss, then an 8.6 m plume of scrolling
   steam (twisted cone geometry + additive core + pooled particles) with a pulsing warning ring and
   two flow arrows 14 m upstream. Over the vent ON the beat and it throws you 10+ m up for +150 and
   a full trick window; mist the beat and it is just a wet hole. First thing you can AIM FOR.
3. **THREE NEW RIVERS, ONE PER IDEA**: 21 Spout Springs, 22 The Boilery, 23 Black Cauldron
   1060 m night, 14 spouts + drops + eddies + a rockslide. Spouts also joined the Gauntlet from
   run 1 and densify every run, and the Hot Seat river graduates with runs too.
4. **THE 23rd RIVER PUSHED THE MENU OFF THE SCREEN.** Rivers 21-23 fell below the fold. New
   #levels.xl grid + body.dense header compaction; all 25 cards, the shed and the totals now fit
   720p with room to spare.
5. **A NEW HAZARD WITH NOTHING TELLING YOU IT EXISTS.** Spouts get a teach call-out 40 m out,
   a GEYSER float + SPOUT! big pop + double ring + shake + flash on the hit, a live goal-card line
   "Ride every geyser n/N" on every spout river, a GEYSERS feature tag on the menu card, and a boil
   pile in the whitewater field so the water churns around each vent.
6. **THE HUD SAID "No crashes . 1".** Reworded, and the Hot Seat card now reads "Reach 2000
   points . 360" / "Keep the clock above 20s . 54s" / "Crashed 1 time".
7. **THE MENU LIED.** "twenty wild rivers" is now twenty-three and sells the geyser and the mode.
8. **A SYNTAX ERROR TOOK THE WHOLE GAME DOWN** (an unclosed paren in the new goal card): the page
   loaded black with one console error. Found it by injecting the module text as a CLASSIC script
   so window.onerror reported script line 3498, then reading that line. Fixed; zero errors since.
9. Verified after every edit: plain load, #all menu, river 21/23, gauntlet with spouts, geyser
   approach + eruption + launch, Hot Seat play/goal card, Hot Seat win, Hot Seat lose, restart.
   **Zero console errors on all of them.**
10. Kept: #all, #tt, ghosts, shed, music, and every older hazard and river unchanged.

## Still weak honest — round 24 starts here
- **THE WATER IS STILL A SMOOTH BLUE SHEET.** Round 21-22 added density and per-hazard structure and
  it is still the single biggest failure of a game called RAPIDS: the channel in front of the raft
  reads as glass with speed streaks. Nobody has attacked the SHADER itself (surface normal detail,
  a real foam mask driven by the same hazard field, whitecaps tied to slope). TOP ITEM, four rounds.
- **No autopilot, ever.** Nobody has played 23 rivers end to end; par times, the 60% gate goal, the
  shed thresholds and the new HOT_T numbers are arithmetic, not play. The Hot Seat target especially
  needs a real run before anyone trusts 2000/3500/5000.
- **Call-out clutter.** Four labels can still land in one second BIG AIR + a PERFECT + a STAR + a
  teach pop. The float row layout works but the bigPop element and the teach pops do not share it.
- **Upper bank face is still a smooth sheet** above ~8 m on sunlit rivers (named in round 19, unfixed
  three rounds running).
- Geysers have no SOUND of their own SFX.whirl is a placeholder, no wet-rock decal left behind,
  and nothing pushes you sideways if you clip the rim — it is currently pure upside.
- Hot Seat has no ghost/leaderboard and its river never loops, so a very fast player could in
  theory outrun the 2600 m; the Gauntlet distance ramp is not applied to it.
- Shed is still only paint. No medal ranks, no streak, no unlockable raft TYPE.
- Dead code: MAT.cliff / MAT.rampEdge / GEO.lantern / MAT.wood2. Water shader is the biggest frame
  cost; no LOD, no god rays, foliage is still blob lollipops, no gamepad.
