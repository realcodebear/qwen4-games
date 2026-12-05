# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost. Plus the **GAUNTLET** (endless random river, gates are
checkpoints that refill the clock) and **TIME TRIAL** (race the ghost of your best run).
**Core loop:** 14 rivers (60-120 s) + endless Gauntlet. Thread slalom gates (+150, PERFECT +240, +3 s),
grab current boosts (+40), ride a kicker wave through star tokens (+120 BIG AIR), grab supply crates
(repair / +250), collect **time gems** (+5 s, +80), hold a **slipstream lane** (+30 and boost),
paddle against **cross-currents**, near-miss rocks (+25), hop logs (+60 AIR), dodge rocks / spike reefs /
whirlpools / drifting logs / banks (3 hull hearts). Clean runs stack a x1->x5 multiplier.
1-3 stars + best time + a saved ghost per river; best distance + medal in the Gauntlet; #all opens
everything, #tt forces time trial on (test aid).

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); aEdge drives the water shader. Water = custom ShaderMaterial
  (waves + analytic normals, depth ramp, 3 fbm layers, bank foam, rapids sections, glitter, fog)
  plus instanced whitewater patches; wakeMesh (TEX.wake) is the speed cue behind the raft.
- Banks: 13-point profile x canyon factor CL (wet shore -> scree -> cliff -> talus -> plateau),
  strata vertex colours, instanced noise-displaced rock chunks bedded into the face, boulder belt,
  trees/conifers/bushes/reeds/pebbles, two ridge layers.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks,
  rim-only damage tint, grain) -> OutputPass.
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes.
- window.DBG getters are test triggers; URL self-test #all&t=l0@0,g1@2200,flip@900.
  window.RAP exposes state. #tt turns time trial on.

## Rounds 1-10 (condensed)
1. Feel/bugs: menu on boot, stroke rhythm, foam collars, progress bar, GET READY->GO, slow-mo.
2. Art overhaul: water shader, real whitewater, bank profile, sky, bloom+grade, themed HUD.
3. Content: 3 rivers, drifting logs, kicker waves + star arcs, crates, whirlpool capsize.
4. Depth: Gauntlet, gates refill the clock, x1->x5 multiplier, PERFECT gates, procedural music.
5. Playthrough polish: teach pops, touch pads, slow-motion death cam naming the hazard.
6. Camera/HUD: chase cam lowered, decor out of the corridor, two ridge layers, bank = spring.
7. Art direction: opaque kicker wave, gorge bank profile, fog/grade/exposure retune, rope-laced raft.
8. Damage flash retune, camera-vs-gate pull, crew rebuild, pop-up clamping, signature cards,
   TIME TRIAL ghost, slipstream lanes, cross-currents, time gems, spike reefs, rivers 12-14.
9. Kept the file working; the weak list carried over.
10. Cliff chunks replaced axis-aligned planks with noise-displaced rocks; camera clamped under gate
    banners; wake opacity raised; pop-ups staggered; DOM confetti on win; autumn trees.

## Round 11 (this round) — bugs, controls, camera, game feel
Ten problems found by shooting menu -> play -> gate -> kicker -> idle -> capsize -> night/storm ->
gauntlet -> win -> lose, then fixing all ten and re-shooting.
1. **A flat blue polygon covered the left bank in the Gauntlet.** The bank's shoreline noise had a
   +/-3.2 m amplitude, so near the waterline the shore sank *under* the water plane (which ran out to
   HW+9) and the water showed through the cliff. -> water ribbon narrowed to HW+4.2 and the noise is
   damped (x0.22) with a hard y floor of 0.14 for anything below y=3.2.
2. **An idle raft ground along a bank for seconds.** Nothing pulled it back, so on a bend the raft
   pinned to the shore, the camera lost it and a cross-current could never be escaped. -> the flow
   now has a thalweg: P.vx += sign(cx-P.x)*min(1,|d|/6)*2.8*dt, so the current pulls you back to the
   fast line down the middle.
3. **The camera threw the raft to the edge of the frame on bends** (worst during a capsize — the hull
   sat half on the beach). -> the look-at blended 38% of the river centre 26-40 m AHEAD; it is now
   16% of a point 19-25 m ahead, so the lens stays on the raft and still shows the bend.
4. **The kicker wave was a pale cardboard rectangle** standing in the river (straight wedge + a white
   box lip + a cylinder crest). -> GEO.ramp is now a curved hump: a 12x10 grid, profile t^1.45 and a
   cosine side taper so the width dies at both ends; the crest is a 24-piece InstancedMesh of foam
   puffs and both flanks get foam aprons. Texture top pulled off pure white, body tinted 0x4a92b4.
5. **Rocks were pale 20-face potatoes** floating in the channel (colour 0xcdc8bd on an icosahedron,
   sitting *on* the water). -> noise-displaced 80-face boulder, flattened bed, darker palette
   (0xa79d8e day), sunk to y=0.10, plus a dark waterline collar decal and a wider foam ring.
6. **Every stroke felt weightless.** The splash appeared at a fixed offset from the hull, not where
   the blade is, and nothing else reacted. -> the splash is placed in the raft's own yaw frame, gets
   a ring + droplets + an upward plume, a clean stroke kicks the camera FOV (G.kick 0.5), squashes
   the hull (P.squash, scale y -11%) and adds a little shake + a splash noise.
7. **The wake vanished in daylight** (white foam on bright water, opacity floor 0.10) so the river
   read as a flat plane at low speed. -> opacity floor 0.34 with a 0.8 cap, tighter scale, plus a
   permanent bow-spray particle so there is always motion at the nose.
8. **Three "STAR +360" pop-ups printed on top of each other** on a kicker arc, and a landing printed
   "AIR +714" *and* "BIG AIR!" at once. -> star pickups merge into one running tally ("2 STARS +720",
   font grows), and a landing uses either the float or the big pop, never both.
9. **The menu was 14 identical grey cards with no way in** and the hint strip sat on top of the
   progress read-out. -> a huge pulsing PADDLE CTA naming the river it will start, the next level is
   highlighted in the grid (5 columns now), and the hint strip moved to the bottom above the pads
   with a new on-screen HOP button for touch.
10. **The shadow-side bank went black at dawn/sunset and the storm was mud.** -> a cool sky-side fill
    light from -x at 0.75 for low sun (+0.22 ambient), +0.24 ambient everywhere, storm/night fog
    pushed out to 110-430 m with brighter sun and hemi. Storm rain is now short, thin, additive and
    slanted (it used to be long opaque grey slashes that read as scratches on the lens) and lightning
    now flashes the fill light with a delayed thunder crack.

## Still weak (honest, for round 12)
- **Decor is still bolted to the cliff face.** Conifers and bushes are placed from the *undisplaced*
  profile, so some trees sit on a vertical wall or float in front of an outcrop (rivers 4 and 13).
  Placement should solve the displaced surface like the ledge chunks do.
- **The dawn/sunset bank is over-saturated** — the rock palette plus the warm sun turns the right wall
  into a solid orange mass. Needs a desaturated palette and more strata variation.
- **The water has no reflection** of the canyon and the near-field band under the camera is flat.
- **The crew are still toy figures** — arms stroke and the hull squashes, but bodies do not lean in.
- **Balance is unverified**: nobody has played 14 rivers start to finish; par times are still a guess
  (time*0.72). The new thalweg pull may make the early rivers too easy.
- **The Gauntlet is still one long up-front build** (~0.3 s hitch) rather than chunk streaming.
- **No gamepad support.**
- **Ghost trails**: the ghost is a bare hull with no wake or splash, and the HUD does not say what it
  beat.
- Lightning only affects the fill light, not the sky or a bolt mesh — it reads as a brightness bump.
- Dead code: MAT.cliff, MAT.rampEdge, TEX.lantern/GEO.lantern.
