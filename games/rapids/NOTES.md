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
1-3 stars + best time + a saved ghost per river; best distance + medal in the Gauntlet; `#all` opens
everything, `#tt` forces time trial on (test aid).

## Structure
- `games/rapids/index.html` — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated `ribbon()`; `aEdge` drives the water shader. Water = custom ShaderMaterial
  (waves + analytic normals, depth ramp, 3 fbm layers, bank foam, rapids sections, glitter, fog)
  plus instanced whitewater patches. Sky = one ShaderMaterial + sun sprites.
- Banks: 10-point profile x canyon factor `CL` (wet shore -> scree -> cliff -> talus -> plateau),
  strata vertex colours, **instanced ledge slabs + crags bolted onto the face** (round 8),
  boulder belt, trees/conifers/bushes/reeds/pebbles with per-instance HSL jitter, two instanced
  distant ridge layers.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks,
  **rim-only damage tint**, grain) -> OutputPass.
- Hazards: rocks, **spike reefs**, bark logs, drifting logs, whirlpools, kicker waves, star tokens,
  supply crates, **time gems**, boost pads, **slipstream lanes**, **cross-current bands**, gates, arches.
- Score: `addScore()` x `G.mult`; `bumpRun()` / `setMult()`; `hurt()`/`missGate()` reset it.
- Music: `musUpdate()` 8th-note groove, tempo follows boost + gauntlet distance. `M` mutes.
- Camera: one path with a `dm` branch; low chase cam y≈3.8-4.1, and it **pulls toward the channel
  centre near a gate so it threads the arch** instead of flying through a pole (round 8).
- `window.DBG` getters are test triggers; URL self-test `#all&t=l0@0,g1@2200,flip@900`.
  `window.RAP` exposes state. `#tt` turns time trial on.

## Rounds 1-7 (condensed)
1. Feel/bugs: menu on boot, stroke rhythm, foam collars, progress bar, GET READY->GO, slow-mo.
2. Art overhaul: water shader, real whitewater, bank profile, sky, bloom+grade, themed HUD.
3. Content: 3 rivers, drifting logs, kicker waves + star arcs, crates, whirlpool capsize.
4. Depth: Gauntlet, gates refill the clock, x1->x5 multiplier, PERFECT gates, procedural music.
5. Playthrough polish: teach pops, touch pads, slow-motion death cam naming the hazard.
6. Camera/HUD: chase cam lowered, decor out of the corridor, two ridge layers, bank = spring.
7. Art direction: opaque kicker wave, gorge bank profile, fog/grade/exposure retune, fill lights,
   rope-laced raft, HUD scrims, outlined pop-ups.

## Round 8 (this round) — NEW CONTENT + the ugly stuff
Ten problems found by shooting the game (menu, first seconds, gate, kicker, capsize, storm hit,
night, gauntlet, new content) and the fixes:
1. **The damage flash turned the whole world pink.** Two causes: the grade pass added
   `vec3(1,.16,.22)*uDmg` from r>0.12 (i.e. everywhere) and the `#flash` DOM gradient only went
   transparent at 46% of the corner radius. -> the grade term is now a **rim** (`smoothstep(.36,.74,r)`)
   and `#flash` is an ellipse that is clear to 62%. Night/storm hits are readable again.
2. **The camera flew through gate poles/banners** whenever the raft was pushed to the bank
   ("GATE 1" filling half the screen). -> the camera x now blends up to 50% towards the channel
   centre while the next gate is 2-34 m ahead, so it threads the arch and the banner reads.
3. **The kicker wave was still a giant white blob** (additive aprons + bloom). -> aprons are no
   longer additive and are much dimmer, the crest/lip/ramp materials lost their emissive blow-out,
   and the sideways-looking telegraph chevrons were replaced by a soft warm warning band.
4. **The gorge wall was still a smooth dune.** -> new instanced **ledge slabs** (3 strata bands per
   side, following `bankY()` so they sit on the face) plus occasional **crags** breaking the skyline,
   all with per-instance rock colour. The wall finally reads as rock.
5. **The crew were two coloured bottles with party hats.** -> life jackets over a dark torso, a rope
   strap, a neck, sleeves on the arms, a proper helmet (dome + brim) and dark paddle blades.
6. **Pop-ups ran off the screen edge** ("ROCK" clipped). -> floats are clamped inside the frame with
   half their measured width, and vertically inside the HUD scrims.
7. **`GO!`/teach text was enormous** (74 px x2.2 scale covered the screen). -> 46 px, 1.5x pop, and
   the CHAIN teach pop uses a small variant.
8. **Pickups sat in the camera's face** (a gem/starsprite right in front of the lens). -> gems and
   star tokens hide once the raft is 4 m past them.
9. **The level cards were the same 4 words for every river** and showed no target time. -> each card
   now shows its *signature* content and a **par time**; best time + ghost flag underneath.
10. **Nothing new happened after river 4** — the game had no reason to be replayed. -> see below.

### New content this round
- **TIME TRIAL / GHOST.** Every river records your line (`save.traces[i]`, 10 Hz) and keeps the
  fastest one; the next attempt renders a translucent cyan ghost raft down the same water with a
  GHOST chip in the HUD reading **+/- metres** against it. Toggle on the menu ("TIME TRIAL OFF/ON"),
  `#tt` for testing. Works with the existing best-time stars.
- **Slipstream lanes** (`obstacles.lanes`): a green-arrow ribbon of fast water; hold it and the
  current grabs you (+30, boost climbs, streaming foam).
- **Cross-current bands** (`obstacles.crosses`): a purple lateral shove with big painted arrows and
  channel buoys — you must paddle against it.
- **Time gems** (`obstacles.gems`): a faceted cyan crystal, +5 s to the clock and +80.
- **Spike reefs** (`obstacles.spikes`): clusters of jagged spires with a foam collar and a glow,
  narrower but deadlier than a boulder.
- **3 new rivers**: 12 Riptide Alley (cross-currents), 13 Spike Reef (spike reefs, night),
  14 Slipstream (16 lanes) — all old rivers keep their layouts and now also carry gems and lanes.

Verified: menu, dawn/day/night/storm/sunset, gauntlet, all new content, TT ghost replay, lose and
win panels load with **zero console errors** at 60 fps.

## Still weak (honest, for round 9)
- **The ledge slabs read as terraces/steps** rather than natural strata — they are axis-aligned boxes
  on a regular 3.2 m grid. Randomising the z-step, adding rotation about the radial axis and breaking
  them into 2-3 chunks per band would sell it.
- **Trees are still blobs.** The conifer tiers exist but the broadleaf lobes are still icosahedrons;
  no autumn/bare variety, and trees near the camera corridor still look oversized.
- **The Gauntlet is still one long up-front build** (~0.3 s hitch) rather than chunk streaming.
- **No gamepad support**, and there is still no on-screen hop button for touch.
- **The new content is not balanced.** Cross-currents can shove you into a bank at speed and nobody
  has played 14 rivers start to finish; par times are a guess (`time*0.72`).
- **Ghost trails**: the ghost is a bare hull with no wake or splash — it should leave a foam trail so
  you can read where it took the line, and the HUD should say what it beat.
- **Water still has no reflection** of the canyon and no rain splashes on the surface in storm.
- `MAT.cliff` is still unused and can be deleted; `TEX.lantern`/`GEO.lantern` likewise.
- The hint strip still sits under the progress bar and can collide with the first gate banner.
