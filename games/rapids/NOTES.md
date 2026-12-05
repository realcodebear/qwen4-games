# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost. Plus the **GAUNTLET**, an endless random river where every
gate you thread is a checkpoint that refills the clock and the current speeds up the further you get.
**Core loop:** 11 rivers (60-120 s) + the endless Gauntlet. Thread slalom gates (+150, PERFECT +240, +3 s),
grab current boosts (+40), ride a kicker wave through star tokens (+120, BIG AIR), grab supply crates
(hull repair / +250), near-miss rocks (+25), hop logs (+60 AIR), dodge rocks / whirlpools / drifting logs /
banks (3 hull hearts). Clean runs stack a x1->x5 score multiplier.
1-3 stars + best time per river, best distance + medal in the Gauntlet, `#all` opens everything.

## Structure
- `games/rapids/index.html` — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated `ribbon()` (water strip + banks); `aEdge` attribute drives the water shader.
- **Water = custom ShaderMaterial**: vertex waves + analytic normals, depth ramp, 3 scrolling fbm layers,
  bank foam, churning rapids sections alternating with calm pools, crest highlight, fresnel, sun glitter,
  bright scrolling downstream current lines, manual fog. Plus instanced whitewater patches
  (`MAT.rapids`, `TEX.rap` streak texture) anchored in the current. Palettes in `WEATHER`, bank `PAL`.
- Sky = one ShaderMaterial: gradient, haze, sun glow, fbm clouds, stars (night), lightning; + sun sprites.
- **Two instanced distant ridge layers** (`buildWorld`) so the canyon never ends in a hard edge on the sky.
- Post: EffectComposer -> RenderPass -> UnrealBloom -> grade (vignette, saturation, warm tint, boost
  speed-streaks + chromatic aberration, damage rim, grain) -> OutputPass.
- Hazards: rocks, bark logs, drifting logs, whirlpools (capsize + mash), kicker waves, star tokens,
  supply crates, boost pads, gates, start/finish arches.
- Terrain: 10-point bank profile x canyon factor `CL`, strata-shaded vertex colours, instanced boulder
  belt, trees/conifers/bushes/reeds/pebbles with per-instance HSL jitter, all pushed away from the
  camera corridor.
- **Score:** `addScore()` applies `G.mult`; `bumpRun(n)` raises the multiplier every 5 clean events and
  drives the CHAIN bar; `hurt()`/`missGate()` reset it. `setMult()` owns the chip + teach pop.
- **Music:** `musUpdate()` schedules an 8th-note groove (kick, hats, bass, pentatonic arp) from Web Audio;
  tempo rises with boost and Gauntlet distance. `M` or the HUD SOUND button mutes.
- **Gauntlet:** `gauntletCfg(run)` builds a random 1.7-2.6 km river; gates are checkpoints (+8.5 s);
  `G.maxZ` is the distance record.
- `window.DBG` getters are test triggers; **URL self-test**: `#all&fps&t=l0@0,g1@2200,flip@900`.
  `window.RAP` exposes state for harnesses.
- Camera: one code path with a `dm` (demo/menu) branch. In play it is a **low chase cam at y≈3.8-4.1**,
  i.e. just under the gate banners, 8.9-10 m behind. `G.slowmo` gives death/finish slow motion.

## Rounds 1-6 (condensed)
1. Bugs/feel: menu on boot, start banner, stroke rhythm pads, foam collars, progress readout,
   GET READY->GO, camera on bends, readable gates, slow-mo win/lose.
2. Art overhaul: water rewritten as a shader, real whitewater, bank profile + ground texture,
   tree silhouettes, sky shader, bloom + grade, raft/crew rebuild, arched gates, themed HUD.
3. Content: 3 new rivers, drifting logs, kicker waves + star arcs, supply crates, whirlpool capsize,
   warmer dawn/sunset, per-level canyon factor, boulder belt, camera raised.
4. Depth: Gauntlet mode, gates refill the clock, x1->x5 multiplier, PERFECT gates, procedural music,
   rapids in sections, best time + NEW RECORD, FOV kick on impacts.
5. Playthrough polish: menu card fits, raft/camera scale, water shading balance, streak whitewater,
   dark wet logs, bank strata, storm desaturated, CHAIN chip + teach pop, touch pads + sound button,
   slow-motion death cam with the hazard named on the panel.
6. Camera/framing/HUD: chase cam lowered to y≈3.8 so it stops flying through the gate arch (banners
   raised to 5.1), raft made bigger in frame, decor pushed out of the camera corridor, first gate moved
   to z=56, two instanced distant ridge layers, HUD re-laid out (pads in the corners, boost bar alone
   at the bottom), `#bigpop` call-outs, bank grinding turned into a spring, water/albedo retune,
   capsized raft lightened so it still reads.

## Round 7 (this round) — art direction pass: gorge, light, colour, effects
10 problems found by shooting the game (menu, first 10 s, gate, kicker, capsize, storm, night, gauntlet)
and the fixes:
1. **The kicker wave was a translucent white glass box** floating in the river — the single most
   debug-looking thing in the game. -> `texRamp` repainted as opaque standing water (deep teal at the
   foot, churning foam only in the top fifth, dark vertical grooves), `MAT.ramp` made opaque/non-additive,
   the orange lip bar turned into a white foam roll, two additive foam aprons added at the foot and the
   spill, and the wave now throws real spray particles every frame while you are near it.
2. **The banks were smooth brown/green cones** — no gorge at all, the "wall" ended in a dune.
   -> the bank profile was rewritten: wet shore -> scree -> a near-vertical cliff face (3 m of run for
   10+ m of rise) -> talus ledge -> grass plateau, with the cliff line wandering along the river and a
   wandering noise height. Decor was re-zoned onto the plateau/talus so trees no longer grow on the face.
3. **Everything was washed out and flat.** -> fog pulled back (near 78->120, far 330->440) and its colour
   de-milked, hemi/ambient lowered for real directional contrast, and the grade pass gained a filmic
   S-curve, cool-shadow/warm-highlight split toning, stronger saturation (1.08->1.20) and a deeper vignette.
4. **The shade-side cliff was a black hole** (sun ahead, walls backlit). -> two new no-shadow fill lights:
   a sky `bounce` from behind the camera and a warm `bounce2`, both re-tinted per weather.
5. **The whole palette was candy** (light grey rocks, saturated green, orange-red raft). -> bank/rock/sand
   palettes rebalanced per weather, rocks darkened and de-blued, boulders shrunk ~35%, raft rubber made
   wetter and deeper orange.
6. **The raft was a plain orange donut.** -> grab rope laced around the tube (two rings + 10 stanchions),
   10 segment seams, darker floor, wetter material.
7. **HUD clutter:** the CHAIN chip was absolutely positioned and floated as a dim orphan under GATES, and
   the hint strip was a wide bright bar under the progress bar. -> CHAIN is back in the left column flow
   and dimmer at x1; the hint is smaller, dimmer and rounded; a top and bottom scrim was added behind the
   HUD so the chips read against a bright sky.
8. **Score pop-ups overlapped each other and were low-contrast grey.** -> `.float` got a hard 4-way
   outline plus a glow, and simultaneous pop-ups now stack upward and grow slightly.
9. **The far end of the river white-outed** into a flat cream blob. -> fog range/colour fix above plus a
   less aggressive warm grade; the canyon now stays readable to the finish arch.
10. **Exposure was muddy after the contrast pass** — first attempt crushed the banks to near-black.
   -> `toneMappingExposure` 1.05 -> 1.22, S-curve softened to 1.09, warm lift cut to +0.12.
Verified: dawn/day/night/storm/sunset + Gauntlet all load with **zero console errors**, 60 fps.

## Still weak (honest, for round 8)
- **The cliff faces are still geometrically smooth.** The profile now makes a real gorge, but the rock
  texture barely reads at distance and there are no ledges, overhangs, scree fans or vertical striations.
  A displacement/normal pass on the wall rows (or instanced ledge slabs) is the next big art win.
- **The shade-side wall is lit but flat** — the bounce lights fix the black hole but not the shape; the
  face still needs per-band value variation that survives the grade.
- **Trees and bushes are still green blobs.** Shape variety (layered conifer tiers, a second leaf mesh,
  autumn/bare trees on some rivers) is untouched.
- **The water is still texture-only**: no scrolling wake behind the raft beyond the static decal, no
  rain in storm, no mist/god rays at dawn, no reflection of the canyon in the channel.
- **Balance is still untested.** Nobody has played 11 rivers start to finish since the first gate moved
  to z=56 and gates started paying time; the level cards still show no target time.
- **The Gauntlet is still one long up-front build** (~0.3 s hitch) rather than chunk streaming.
- **No gamepad support**; touch works but there is still no on-screen hop button.
- **The crew still read as two coloured bottles at a distance.**
- `MAT.cliff` is now unused (the reshaped bank profile replaced the separate wall mesh) — harmless,
  but it can be deleted.
- The `GO!` banner still sits over the horizon and can collide with the first gate banner.

