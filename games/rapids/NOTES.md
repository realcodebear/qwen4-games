# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, and in the air the same rhythm **spins the raft for
trick points**. Plus the **GAUNTLET** (endless random river, gates refill the clock) and **TIME TRIAL**.
**Core loop:** 20 rivers (60-130 s) + endless Gauntlet. Thread slalom gates (+150, PERFECT +240, +3 s),
**thread the narrows** (+220), **hop the log-jam strainers** (+190), **spin free of eddies** (+160),
**send the drops** (+320), current boosts (+40), kickers through star tokens (+120 BIG AIR),
**spins FRONT/BACK/DOMBLE/TRIPLE (+160 x n²)**, crates, time gems (+5 s), slipstream lanes,
cross-currents, near-miss rocks (+25), log hops (+60 AIR), leaping salmon (-2 s), rockslide boulder
(+300), whirlpools / spike reefs / drifting logs / banks (3 hull hearts). x1->x5 chain. 1-3 stars,
best time + ghost per river; `#all` opens everything, `#tt` forces time trial.

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); water = custom ShaderMaterial (waves, analytic normals, thalweg depth
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog, flow field) +
  instanced whitewater.
- Banks: 13-point profile x canyon factor, geometry AND vertex colours displaced by ONE function
  `dispY(ad,z,y)`, instanced cliff slabs / spires bedded into the solved face, boulder belt, merged
  plant instances, reeds, pebbles, 2 ridge layers. One sun vector `_sd` drives light+sky+glitter.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks, rim
  damage, grain) -> OutputPass.
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes (master bus).
- Occlusion fade: logs / drift logs / kickers / strainers / drops get cloned materials and fade
  over the 8 m behind hull.
- **Placement is a constraint solver** (round 18): every hazard re-rolls its z until it is clear of
  gates, narrows, other dams / eddies / drops, ramps and salmon. Two set pieces stacked on top of
  each other used to fire two call-outs at once and be undodgeable.
- window.DBG getters are test triggers (`l0..l19, gau, nw1, sa1, sl1, dm1, ed1, dp1, air, trick,
  win, kill, ...`); `window.RAP` exposes scene/`info`/`fps`; URL self-test `#all&t=l0@0,g1@2200[&fps]`.

## Rounds 1-16 (condensed)
1-2. Feel + art overhaul: stroke rhythm, foam collars, progress bar, GET READY, water shader,
     bank profile, sky, bloom+grade, themed HUD.
3-4. Content: 3 rivers, drift logs, kickers + star arcs, crates, whirlpool capsize; Gauntlet,
     gates refill the clock, x1->x5 multiplier, PERFECT gates, procedural music.
5-7. Teach pops, touch pads, slow-mo death cam; camera lowered, decor out of the corridor,
     opaque kicker, gorge profile, rope-laced raft.
8-11. Damage flash, crew rebuild, TIME TRIAL ghost, slipstream lanes, cross-currents, time gems,
     spike reefs, rivers 12-14; thalweg pull, curved-hump kicker, bedded boulders, stroke splash +
     FOV kick + hull squash, wake opacity floor, menu CTA.
12. Art pass: fake env reflection, flipped depth ramp, ONE sun vector, designed canyon palette,
     whole-plant instances, fatter gates, HUD chip rework.
13. New content: AIR TRICKS, THE NARROWS, SALMON, ROCKSLIDE, rivers 15-17, occlusion fade.
14. **Bank geometry was never displaced** (only its colours) — `ribbon()` now takes `yoff`; cliff
     slabs solved against the real profile and bedded outward; call-outs clamp to 86vw.
15. Full-playthrough polish: live RIVER GOALS card, itemised win panel, camera tracks the air,
     standing-wave ramp lifted out of near-black, blown-out specular trimmed, one `dispY()` for
     geometry+colours+decor+slabs, three slab size classes, hint strip 13px/78%.
16. Bugs/feel: the dead first 1.5 s cut and cancelled by the first stroke; camera 8.7 m back with
     lead + kick; steering bank/yaw up 2x; mute now goes through one master bus; the kicker tint bug
     ("hole in the water"); an everywhere flow field; call-out bands de-collided; the trick read-out
     moved off the hull; the wipe-out card itemised with a coaching tip.
17. Art direction: **nothing in the game had ever cast a shadow** (the shadow camera was resized with
     no `updateProjectionMatrix()`, and the walls shaded the whole river). Fixed, plus a
     ShadowMaterial catcher plane on a clone of the water ribbon at y=0.18. Key light moved 55-70 deg
     off the camera axis, fills cut to 0.95 and moved to the shade side, exposure 1.22 -> 1.06,
     deeper S curve, remapped water depth ramp + downstream current furrows, sky haze kept at the
     horizon colour, fog pulled in to 110/400.

## Round 18 (this round) — NEW CONTENT: strainers, eddies, drops + rivers 18-20
Playing menu -> L1 -> strokes -> gate -> kicker -> trick -> narrows -> salmon -> rockslide ->
spike reef -> win/lose with ~14 screenshots. The ten worst things I could see, and what I did:
1. **THE CLIFF SLABS WERE FLOATING IN MID-AIR.** Every wall in the game was a smooth sheet with
   up to 4 m of rock hanging off it: the wedge centre sat `off + dp*0.34` OUTSIDE the solved
   surface and the wedge itself is ~`0.9*dp` wide, so it protruded `1.24*dp`. This is the single
   biggest reason the game looked unfinished for four rounds. Now buried to `off - 0.46*dp`, so
   only a lip breaks the face. Every screenshot after this change is unrecognisably better.
2. **The river had no content past level 17** — 17 rivers, all of them the same seven hazards
   shuffled. Added THREE new mechanics and THREE new rivers (18 Strainer Alley, 19 Eddy Field,
   20 Falls Line) plus a Gauntlet graduation (strainers run 1, eddies run 2, drops run 4).
3. **NEW HAZARD — STRAINER / LOG JAM (`L.dam`).** Three lashed trunks + five diagonal braces +
   nine sharpened stakes bristling upstream + red/white hazard banding + a red lamp and pennant at
   each end. It spans the FULL channel, so it is the one obstacle in the game you cannot steer
   around — you must **HOP** it. That gives the existing hop button a real job. Telegraph: a bright
   chevron field on the water 17 m upstream, a boil of spray against the face, and a teach pop at
   52 m. Clearing it = +190, x2 chain, a boost top-up.
4. **NEW HAZARD — EDDY (`L.eddy`).** A spinning suction pool (swirl decal, funnel, foam rim, three
   orbiting branches) placed against one bank. It does not capsize you; it applies tangential spin
   + an inward pull + a shove toward the bank, drains boost and speed, and shakes the lens. Paddle
   out of the ring and you get +160 "SPUN FREE". Live-tracked in the goals card.
5. **NEW SET PIECE — THE DROPS (`L.drop`).** A rock step across the canyon with an additive white
   curtain of falling water, mist at the bottom, a launch ramp out of the lip and a HIGH star arc.
   Hitting it throws you (`vy 9.4 + speed`) for +320 "SEND IT!". Bigger shake, bigger kick, spray.
6. **Nothing told you a river had a new mechanic.** The RIVER GOALS card had three fixed lines.
   It now has a fourth that is generated from the level's hazards and ticks live: "Clear every log
   jam 2/4", "Spin free of the eddies 3/5", "Send it off every drop 1/8".
7. **Call-outs printed on top of each other.** World float text was clamped to top >= 168px and the
   big call-out sits at 27% (194px), so every gate read "GATE +150 +3s" straight through
   "GATE +3s". Floats now live in a 300px-anchored band, between the call-out and the raft.
8. **Hazards were placed independently and stacked.** A drop could land 6 m behind a log jam, which
   fired two teach pops at once and was undodgeable. Placement is now a rejection sampler with a
   clearance table per hazard pair.
9. **The strainer read as a dock.** A neat horizontal stack of logs with a floating row of red
   rectangles in front of it. Now diagonal bracing, a brighter bark, the banding painted ON the
   trunk and the stakes tilted upstream.
10. **Twenty rivers no longer fit the level grid.** Three rows of six overflowed the panel; past 18
    entries the grid switches to `#levels.wide` — seven columns and tighter cards — and the menu
    chips teach the three new mechanics.

Verified with shot.mjs: menu (20 rivers, no overflow), L18 strainer approach + hop, L19 eddy,
L20 drop approach + send + landing, gauntlet, win panel, lose panel, plain (no `#all`) load.
**Zero console errors, 59-62 fps.**

## Still weak (honest — round 19 starts here)
- **THE DROP still reads as "a big white lump across the river"** rather than a waterfall. The rock
  step is too wide and too dark, the curtain is a flat additive plane, and from 40 m out you cannot
  tell a drop from a kicker. It needs a real ledge with a lip you can see over, and the mist needs
  to sit BELOW the lip.
- **The strainer is still the weakest of the three**: at speed it is a dark band. It needs the
  white water piled UP against it and a taller stake crown so the silhouette reads at 60 m.
- **The eddy has no telegraph on the water.** The swirl decal is only legible once you are in it;
  from 50 m out it is invisible. It needs a painted warning ring + arrows upstream.
- **Water still has no whitewater around the new obstacles** — the instanced foam collars were not
  extended to dams/eddies/drops, so they sit on glassy water.
- **Balance is still unverified**: nobody has played 20 rivers start to finish. Par times and the
  "60% of gates" goal are a guess, and I have not checked that a strainer-dense river is fair.
- **The sun-side wall is still a smooth dune** with things bolted to it, even after the slab fix.
  Erosion gullies in `dispY()`, or a welded terrace ribbon that IS the wall, is the real fix.
- Shadow catcher is still one flat plane at y=0.18 (no wave-crest follow, no distance fade); the
  raft's own contact shadow is weak next to the large tree shadows.
- Sky has no cloud shadow and no god rays; foliage is still blob lollipops; boulders are grey lumps.
- Camera roll still goes very extreme on a bank scrape (the spike-reef shot was ~40 deg over).
- Gauntlet is still one long up-front build (~0.3 s hitch); no gamepad; ghosts have no wake.
- Drift logs still read as bars at distance; dead code MAT.cliff / MAT.rampEdge / GEO.lantern.
