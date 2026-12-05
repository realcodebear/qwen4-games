# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost. **New in round 4: the GAUNTLET**, an endless random
river where every gate you thread is a checkpoint that refills the clock and the current speeds up
the further you get — the "one more try" mode.
**Core loop:** 11 rivers (60-120 s) + the endless Gauntlet. Thread slalom gates (+150, PERFECT +240,
+3 s), grab current boosts (+40), ride a **kicker wave** through **star tokens** (+120, BIG AIR),
grab **supply crates** (hull repair / +250), near-miss rocks (+25), hop logs (+60 AIR), dodge rocks /
whirlpools / drifting logs / banks (3 hull hearts). Clean runs stack a **x1→x5 score multiplier**.
1-3 stars + best time per river, best distance + medal in the Gauntlet, `#all` opens everything.

## Structure
- `games/rapids/index.html` — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated `ribbon()` (water strip + banks); optional `aEdge` attribute drives the water shader.
- **Water = custom ShaderMaterial**: vertex waves + analytic normals, depth ramp, 3 scrolling fbm
  layers, bank foam, **rapids that come in churning sections alternating with calm pools**, crest
  highlight, fresnel, sun glitter, manual fog. Plus **instanced foam patches** (`MAT.rapids`)
  anchored in the current per level. All palettes in `WEATHER`.
- Sky = one ShaderMaterial: gradient, haze, sun glow, fbm clouds, stars (night), lightning; + sun sprite pair.
- Post: EffectComposer → RenderPass → UnrealBloom → grade (vignette, saturation, warm tint, boost
  speed-streaks + chromatic aberration, damage rim, grain) → OutputPass.
- Hazards: rocks, bark logs, drifting logs, whirlpools (capsize + mash), kicker waves, star tokens,
  supply crates, boost pads, gates, start/finish arches.
- Terrain: 10-point bank profile × canyon factor `CL`, instanced boulder belt, trees/conifers/bushes/
  reeds/pebbles with per-instance HSL jitter.
- **Score system (r4):** `addScore()` applies `G.mult`; `bumpRun(n)` raises the multiplier every 5
  clean events, `hurt()`/`missGate()` reset it. `G.kick` is the camera FOV punch.
- **Music (r4):** `musUpdate()` schedules an 8th-note groove (kick, hats, bass, pentatonic arp) from
  Web Audio; tempo rises with boost and Gauntlet distance; `M` mutes.
- **Gauntlet (r4):** `gauntletCfg(run)` builds a random 1.7-2.6 km river (random weather, density
  scales with the run number); `startLevel('g')`; gates are checkpoints (+8.5 s); `G.maxZ` is the
  distance record; flow ramps with distance. `save.gBest`, `save.gruns`.
- `window.DBG` test hooks are getters as well as functions (`DBG.gau`, `DBG.low`, `DBG.tp2`, …).

## Round 1 — bugs, controls, camera, game feel
Menu never showed on boot; start banner blocked the camera; stroke rhythm invisible (added ◀▶ pads);
foam collars underwater; no progress readout; abrupt start (GET READY→GO); static camera on bends;
gates read as floating planks; win/lose popped instantly; misc tuning.

## Round 2 — art direction overhaul
Water rewritten as a shader (was flat plastic cyan); real whitewater added; banks got a 10-point
profile + mottled ground texture; trees/bushes/rocks got 3 distinct silhouettes with colour jitter;
new sky shader (the blown-out sun blob is gone); bloom + grade post chain; raft/paddle/crew rebuild;
new turbulent wake; arched gates with banners, buoys, pennants; themed HUD chips and level cards.

## Round 3 — new content
3 new rivers (8-11); drifting logs, kicker waves + star arcs, supply crates; whirlpools now capsize
(mash A/D); kicker rebuilt with crest tube + telegraph runway; star tokens re-drawn; warmer dawn/sunset;
per-level canyon factor + boulder belt; wake quad fixed; damage flash edge-weighted; camera raised.

## Round 4 (this round) — depth, rewards, juice
Played ~16 screenshots first (menu, first seconds, paddling, gate, water, gauntlet start/mid/death,
win panel). The 10 worst problems and the fixes:
1. **No "one more try" beyond 11 fixed rivers.** → **GAUNTLET mode**: an endless, randomly generated
   river (random weather, random bends/width), a purple card at the top of the level select, best
   distance + medal (bronze <900 m, silver <1600 m, gold) saved in localStorage, and a new run every
   time you die (density and flow scale with the run number).
2. **The clock was a passive drain — threading gates had no mechanical reward.** → every gate is now a
   **checkpoint that refills the clock** (+3 s a river, +8.5 s in the Gauntlet) with a "+3s" pop, so a
   clean line literally buys you more river. This is the core risk/reward of both modes now.
3. **No score streak, no reason to keep a clean run.** → **x1→x5 run multiplier** fed by gates, stars,
   crates, boosts, air and near-misses; a HUD chip that glows gold at x3+ and pops on every bump;
   reset by a crash or a missed gate. All score events route through `addScore()`.
4. **Gates were binary — no skill expression.** → **PERFECT** gate (within 1.25 m of centre) pays 240
   instead of 150, throws a gold ring, a bigger burst, two multiplier steps and a camera kick.
5. **No music at all** — the river was silent apart from splashes. → procedural Web Audio groove
   (kick, hats, triangle bass, pentatonic arp) that speeds up with boost and Gauntlet distance and
   drops to a quiet bed on the menus; `M` toggles it, announced with a GO-pop.
6. **The whole world was washed out by fog** (near plane 30-44 m): mid-ground and sky read milky. →
   fog pushed out (near 46-80, far 230-340) and the water palette deepened per weather; the river now
   reads crisp from the raft to the horizon.
7. **The river was still a smooth canal — no rapids.** → the water shader now runs **churning sections
   alternating with calm pools**, and every level gets an InstancedMesh of foam patches anchored in the
   current, so whitewater has a place instead of being uniform noise.
8. **Levels had no time record to chase.** → best time per river is saved and shown on the level card
   and the win panel, with a **NEW RECORD!** title; score and stars are unchanged.
9. **Impacts had no punctuation.** → camera FOV kick (`G.kick`) on crashes, perfect gates and wipeouts,
   stronger shake + longer hit-stop on damage.
10. **The HUD did not explain any of the new systems.** → checkpoint distance readout in the Gauntlet,
    multiplier chip, updated hint line ("gates refill the clock · M sound") and a menu tag about the x5.

Also fixed while shooting: `save` upgrade path for old localStorage (crash on `save.bestT[i]`), the
gauntlet lose panel now offers RUN IT AGAIN and reports the medal, `G.li=-1` handled everywhere.

## Still weak (honest, for round 5)
- **Gauntlet is a very long level, not streamed chunks** — there is a finish arch at the end and the
  world is built up-front (a 1.7 km build hitches for ~0.3 s). True chunk streaming would make it
  endless and remove the hitch.
- **The multiplier is invisible until x2** and nothing on screen teaches "chain these"; a tutorial
  pop ("x2!") the first time it fires would land it.
- **No touch controls, no gamepad**, and the music has no mute button in the HUD (M only).
- **Banks are still one ribbon per side** — no side-channels, no rock walls meeting the water, no
  drop/waterfall section; the silhouette is better but still a single profile.
- **The dawn/sunset sky is still muddy pink-grey** near the horizon and the sun is a white blob.
- Raft is small in frame and the crew read as two coloured bottles; a bigger raft with visible arms
  and paddles would sell the rhythm better.
- Level curve is still script-tuned and untested: gates now pay time, so the early rivers may be too
  generous and 10-11 too brutal; it wants a play-test pass.
- Water still lacks rain splashes on the storm weather, mist/god rays and an animated scrolling wake.
