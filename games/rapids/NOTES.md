# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, and in the air the same rhythm **spins the raft for
trick points**. Plus the **GAUNTLET** (endless random river, gates refill the clock) and **TIME TRIAL**.
**Core loop:** 17 rivers (60-130 s) + endless Gauntlet. Thread slalom gates (+150, PERFECT +240, +3 s),
**thread the narrows** (+220), current boosts (+40), kickers through star tokens (+120 BIG AIR),
**spins FRONT/BACK/DOMBLE/TRIPLE (+160 x n²)**, crates, time gems (+5 s), slipstream lanes,
cross-currents, near-miss rocks (+25), log hops (+60 AIR), leaping salmon (-2 s), rockslide boulder
(+300), whirlpools / spike reefs / drifting logs / banks (3 hull hearts). x1->x5 chain. 1-3 stars,
best time + ghost per river; `#all` opens everything, `#tt` forces time trial.

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); water = custom ShaderMaterial (waves, analytic normals, thalweg depth
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog, round-16 fast-scroll
  flow field) + instanced whitewater.
- Banks: 13-point profile x canyon factor, geometry AND vertex colours displaced by ONE function
  `dispY(ad,z,y)`, instanced cliff slabs / spires bedded into the solved face, boulder belt, merged
  plant instances, reeds, pebbles, 2 ridge layers. One sun vector `_sd` drives light+sky+glitter.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks, rim
  damage, grain) -> OutputPass.
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes (master bus).
- Occlusion fade: logs / drift logs / kickers get cloned materials and fade over the 8 m behind hull.
- window.DBG getters are test triggers (`l0..l16, gau, nw1, sa1, sl1, air, trick, win, kill, ...`);
  `window.RAP` exposes scene/`hideSlabs`/`info`/`fps`; URL self-test `#all&t=l0@0,g1@2200[&fps]`.

## Rounds 1-15 (condensed)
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

## Round 17 (this round) — art direction: light, shadow, water, sky
The brief for this round was visual quality, and playing it (menu -> L1 -> strokes -> gate -> night)
showed the game was lit like a debug viewport. Ten problems, all fixed:
1. **NOTHING in the game had ever cast a shadow.** `sun.shadow.camera` was resized without
   `updateProjectionMatrix()`, and the canyon walls cast into a low sun so the whole river was
   inside the wall's shadow — every sample came back occluded. Fixed: explicit projection update,
   walls receive but do not cast, strata ledges/spires dropped from the caster set (they threw
   blanket blob shadows over the water). Verified with a red ShadowMaterial debug pass.
2. **The water could not receive shadows at all** (raw ShaderMaterial). Added a `ShadowMaterial`
   catcher plane on a clone of the water ribbon at y=0.18 (above the wave crests), cool blue-green
   tint at 0.46 — water shadows are not black. This one change grounds the raft, crew, rocks,
   trees and gates; it is the single biggest visual win in 17 rounds.
3. **The key light sat dead ahead**, so every surface facing the lens was in shade: two flat walls
   and a white river. Now a 3/4 side key per weather (`SUNA` table, 55-70 deg off the camera axis):
   one wall raked and warm, the other in cool shade, shadows stretched diagonally across the frame.
4. **The fills were a flat 1.75 wash** that erased all form. Cut to 0.95 and moved to the SHADE
   side of the gorge so the dark wall is lifted by skylight instead of going black; warm bounce
   kept on the key side. Night needed its own lift (bounce 1.48, +amb, hemi x1.14).
5. **Exposure 1.22 + a weak S-curve = milky, highlight-clipped frame.** Exposure 1.06, S-curve
   1.15 around 0.485 — real blacks, no blown sandstone.
6. **The river was one pale cyan sheet** with no depth reading. Depth ramp re-mapped (`pow(e,0.72)`,
   deeper deep-water), streak gain 1.22, saturation 1.30, plus new downstream "current furrows"
   that give the near water structure and sell speed without new geometry.
7. **The sky was grey-mauve in every corner.** Horizon haze was mixed toward the zenith blue and
   the gradient gamma (1.55) spent the visible sky halfway between peach and blue. Haze now keeps
   the horizon colour, gamma 1.10, tighter haze band, denser clouds, +34% chroma after ACES.
8. **Fog was too far out** (120/440) so the whole far canyon was milked out: 110/400-410.
9. Palette: dawn/day zenith deepened, shallow water cooled. Verified menu / L1 / strokes / gate /
   night with the `#all&t=` playthrough: zero console errors, 59 fps.

## Round 16 — bugs, controls, camera, game feel
Ten problems found by playing menu -> L1 -> L3 -> L17 -> kicker -> trick -> wipe-out -> gauntlet:
1. **Dead first 1.5 s.** GET READY held 1.35 s at 0.35x flow — the raft crawled and paddling felt
   pointless. -> 0.5 s at 0.72x, and **your first stroke cancels it outright** (sets `G.ready` so the
   GO! burst fires on the next frame). The run is moving the instant you touch A.
2. **The camera was 8.9-10.3 m back following at 7/s**, so the raft was a small toy in the lower
   middle and steering felt like it happened to someone else; a third of the frame was empty sky.
   -> 8.7 m back, follow 12/s, the lens **leads** the stroke by `P.vx*0.13`, dips on every clean
   paddle (`G.kick`), and the look-at point was raised so the horizon drops. Raft is ~25% larger and
   the frame banks with `P.vx`.
3. **Steering had no visible authority.** `rotation.z=-P.vx*0.045` banked the hull 4 degrees at a
   full stroke. -> 0.105 plus a `P.vx*0.022` yaw, so the raft visibly leans and swings into every A/D.
4. **Muting was broken twice over**: it only zeroed the MUSIC gain (every splash/hit/chime kept
   playing) and un-muting assigned the gain to itself so sound never came back. The speaker emoji
   also rendered as tofu, leaving an empty circle in the corner. -> everything now goes through the
   single `mst` master bus, and the button is a drawn note glyph with a struck-through `.off` state.
5. **The kicker still read as a HOLE in the water** (round 15 tried to fix it in the texture only).
   Real cause: `MeshStandardMaterial` MULTIPLIES `map` by `color`, and MAT.ramp's `0x4a92b4` tint
   drove the foot to `#155079`. -> tint lifted to `0xdff2fb`; the wave is now a bright foam ramp.
6. **The near water was a glassy swimming pool**: the "rapids" banding only switches on in three
   150 m sections, so most of the first ten seconds had zero motion. -> a stretched, fast-scrolling
   two-octave flow field (`flw`/`flw2`) runs everywhere, brightest in the band under the camera.
   Speed is now felt without any new geometry.
7. **"GO!" printed on top of every call-out** (top 34% vs bigpop 27%) and the teach pop (22%) landed
   in the same band. -> GO! 45%, teach pop 55%, big call-out stays 27%.
8. **The trick read-out sat on the raft.** bottom:198px is exactly the hull on a 720px window. -> a
   compact horizontal chip under the progress bar (top 130px, clear of `#progtxt`).
9. **Every kicker left the lens level with the hull** (airY clamp 3.4 m, 0.60 of the jump) so the
   raft filled the frame with its red belly mid-flight. -> 4.2 m clamp, 0.95 tracking, look-at takes
   0.72 of P.y.
10. **The wipe-out card was one grey line and a number** while the win card itemised everything. ->
    a breakdown table (gates / distance % / best chain / crashes / score) plus a coaching tip chosen
    from the actual failure (ran out of clock vs crashed vs had hull left). Also: the night/storm
    cliff slabs were DARKER than the slope they hang on (black plates) — they now bias to the pale
    seam colour and sit 12-38% brighter; the night/storm gate lamp was a 3.4 m additive sprite into
    bloom that swallowed the arch — 1.7 m at 0.42 opacity; drift logs were 1 m diameter x 9 m
    **planks** — now a 1.7 m trunk with a lashed boom, branch stubs and big end caps, floated higher.

Verified after every edit with shot.mjs: menu, L1 start, strokes, kicker launch, air trick, L3
drift logs, L17 rockslide, wipe-out, win, gauntlet. **Zero console errors, 57-60 fps** (`#all&fps`).

## Still weak (honest, for round 17)
- **The sun-side wall is still a smooth tan dune** with objects bolted to it. Fewer/bedded/brighter
  ledges helped but the fix is still a welded terrace ribbon that IS the wall, or erosion gullies
  carved into `dispY`. Night/storm is much better, dawn/day is not.
- **Drift logs are better but still read as bars at distance** (the bark texture washes out); the
  Gauntlet-placed kickers are still not in the occlusion-fade list.
- **The narrows are still a pile of boulders, not a wall**, and the gap has no arrow / HUD line.
- **Landing a trick blows the raft out to white** — the additive landing burst is too close to the
  lens; needs a soft-sprite clamp or a smaller radius.
- **Balance is still unverified**: nobody has played 17 rivers start to finish; par times and the
  "60% of gates" goal are a guess.
- Salmon has no water shadow or spray trail; whirlpools have no pull-in telegraph.
- Crew are still toy figures, the raft is still a plastic donut; no clouds / cloud shadow.
- The Gauntlet is still one long up-front build (~0.3 s hitch); no gamepad; ghosts have no wake;
  dead code MAT.cliff / MAT.rampEdge / GEO.lantern.

## Still weak after round 17 (start here next round)
- **The shadow catcher is one flat plane at y=0.18**: shadows do not follow the wave crests, and
  the catcher does not fade with distance, so far shadows can look like smudges. Also the RAFT's
  own shadow is barely visible while distant tree shadows are large — the caster set is unbalanced
  (trees/boulders cast, the raft reads weak). Give the raft a dedicated soft contact shadow.
- **Sky is still the weakest surface**: no cloud SHADOW on the canyon, no god rays through the
  gorge, and the dawn zenith is still a little grey where ACES eats the chroma. Cloud layer is
  procedural noise only — it does not read as clouds up close.
- **Foliage is still blob lollipops** and the boulders are still grey lumps: they now sit in real
  light and shadow, but the shapes and the leaf material have not been redesigned.
- **Water still lacks whitewater near obstacles**: the instanced foam collars exist but the new
  furrow field made the calm water busier, so the contrast between "calm" and "churn" is weaker.
- Everything else from the previous list (narrows read, drift logs at distance, gauntlet kicker
  occlusion, trick-landing white-out, balance, ghost wake, dead code) is unchanged.
