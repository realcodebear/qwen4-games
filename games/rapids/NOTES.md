# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, and in the air the same rhythm **spins the raft for
trick points**. Plus the **GAUNTLET** (endless random river, gates refill the clock) and **TIME TRIAL**
(race the ghost of your best run).
**Core loop:** 17 rivers (60-130 s) + endless Gauntlet. Thread slalom gates (+150, PERFECT +240, +3 s),
**thread the narrows** (+220), grab current boosts (+40), ride a kicker through star tokens (+120 BIG AIR),
**spin for FRONTSPIN / BACKSPIN / DOUBLE / TRIPLE (+160 x n²)**, grab crates (repair / +250),
collect time gems (+5 s, +80), hold a slipstream lane, paddle against cross-currents, near-miss
rocks (+25), hop logs (+60 AIR), **dodge leaping salmon** (-2 s), **outrun a rockslide boulder** (+300),
avoid whirlpools / spike reefs / drifting logs / banks (3 hull hearts).
Clean runs stack a x1->x5 multiplier. 1-3 stars + best time + a saved ghost per river; best distance +
medal in the Gauntlet; `#all` opens everything, `#tt` forces time trial.

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); water = custom ShaderMaterial (waves, analytic normals, thalweg depth
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog) + instanced whitewater.
- Banks: 13-point profile x canyon factor, **geometry AND vertex colours noise-displaced** (r14),
  strata colours, instanced cliff slabs bedded into the solved face, boulder belt, merged plant
  instances, reeds, pebbles, 2 ridge layers. One sun vector `_sd` drives light + sky + glitter.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks, rim
  damage, grain) -> OutputPass.
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes.
- Occlusion fade: logs / drift logs / kickers get cloned materials and fade over the 8 m behind the hull.
- window.DBG getters are test triggers (`l0..l16, gau, nw1, sa1, sl1, air, trick, win, kill, ...`);
  `window.RAP` exposes scene/`hideSlabs`/`info`; URL self-test `#all&t=l0@0,g1@2200,flip@900[&fps]`.

## Rounds 1-13 (condensed)
1. Feel/bugs: menu on boot, stroke rhythm, foam collars, progress bar, GET READY->GO, slow-mo.
2. Art overhaul: water shader, real whitewater, bank profile, sky, bloom+grade, themed HUD.
3. Content: 3 rivers, drifting logs, kicker waves + star arcs, crates, whirlpool capsize.
4. Depth: Gauntlet, gates refill the clock, x1->x5 multiplier, PERFECT gates, procedural music.
5. Playthrough polish: teach pops, touch pads, slow-motion death cam naming the hazard.
6-7. Camera lowered + decor out of the corridor; opaque kicker; gorge profile; rope-laced raft.
8. Damage flash, camera-vs-gate pull, crew rebuild, TIME TRIAL ghost, slipstream lanes,
   cross-currents, time gems, spike reefs, rivers 12-14.
9-11. Cliff rocks noise-displaced; thalweg pull; kicker = curved hump; boulders bedded; strokes got
   splash + FOV kick + hull squash; wake opacity floor; menu CTA.
12. Art pass: fake env reflection, flipped depth ramp, ONE sun vector, designed canyon palette,
   whole-plant instances, decor on the displaced surface, fatter gates, HUD chip rework.
13. New content: **AIR TRICKS** (spin lock + read-out), **THE NARROWS**, **SALMON**, **ROCKSLIDE**,
   rivers 15-17, per-object occlusion fade, teach pops.

## Round 14 — the canyon was a smooth dune
- **The bank geometry was never displaced** (only its vertex colours were), so the whole canyon was
  a smooth ruled surface while every colour band, tree and rock was placed against a displaced one.
  `ribbon()` now takes a `yoff` callback and the banks pass `bankYo`.
- Cliff slabs solved against the guessed wandering `cw` offset (up to 2.4 m of error) and were bedded
  toward the river: they floated in front of the face. Now solved against the real profile and bedded
  outward; also re-coloured (TEX.rock x a dark instance colour made them black blobs).
- Call-outs clamp to 86vw; the trick read-out moved off the raft; the rockslide got rumble + a live
  `#rearwarn` band because it was invisible from a 9 m-back camera.
- Debug surface: `window.RAP.scene()/hideSlabs()/names()`.

## Round 15 (this round) — full-playthrough polish (24 screenshots)
Ten problems found by playing menu -> L1 -> kicker -> win -> wipe-out -> restart -> gauntlet:
1. **No goal framing at all**: the only objective on screen was "GATES 0/4". Nothing said what a
   star costs. -> a live **RIVER GOALS** card under the gate chip: three criteria (finish / 60% of
   the gates / no crashes) with a hollow circle that flips to a green tick the moment it is met,
   hidden in the Gauntlet and in the menu demo.
2. **The win panel gave one grey line and a number** — no idea where the score came from. -> it now
   itemises River score / Time bonus (with the seconds left) / Hull bonus / **TOTAL**, plus gates,
   crashes, elapsed and bests.
3. **Every kicker left the camera UNDER the raft** staring at its red belly (`airY` was clamped to
   1.4 m of a 6 m launch). -> the lens now tracks the air to 3.4 m and the look-at takes 66% of P.y.
4. **The standing wave read as a HOLE in the water** — its texture faded to near-black navy (#0a3550)
   at the foot against a bright river. -> the whole ramp gradient is lifted into the river's own cyan
   family, with a denser foam lip; it now reads as a ramp you want to hit.
5. **A blown-out white specular hole** ate a third of the frame whenever the sun sat behind the
   canyon. -> glitter/spec trimmed (pow 340, 0.75+glitter*1.7, wall-reflected sun smear 0.55->0.34).
6. **The bank was still a dune**: one low-frequency noise term. -> ONE displacement function
   `dispY(ad,z,y)` (geometry, colours, decor, slabs and the cliff solve all call it) with a new
   `ridgeYo` term, so nothing can drift off the surface again.
7. **The ledge slabs read as bright cardboard shards** stuck on the wall: uniform size, uniform
   brightness 1.15-1.6x the bank. -> three size classes (thin strata / chunky outcrop / big block),
   fewer of them, a jagged wedge geometry with a flattened bedding top, bedded deeper, and a colour
   that mixes in the pale seam colour as a **brightness floor** (on night/storm PAL.rock2 is near
   black and the ledges became black holes punched in the wall).
8. **The hint strip was 11px at 50% opacity** and unreadable over busy water. -> 13px at 78%.
9. **The trick read-out sat on top of the kicker** you had to read while spinning. -> bottom 198px.
10. Restart loop verified end to end: wipe-out -> TRY AGAIN and `R` both rebuild the river, reset
    hearts/goals/score. Zero console errors on every run (menu, L1, kicker, win, lose, restart,
    gauntlet, `#all`).
NOTE: a `row=(l,v,c)=>...` helper with a `'"'` string in a ternary broke the module parse
("missing ) after argument list") and cost 15 minutes; the working form is `brow(l,v,c)` with the
colour as a plain parameter. Bisect by copying the game to `<game>/ztest.html` and shooting that.

## Still weak (honest, for round 16)
- **The walls still read as debris on a slope, not strata.** Fewer/bedded/darker ledges helped but
  the sun-side wall is still a big smooth tan ramp with objects bolted to it. The real fix is a
  welded ridge/terrace ribbon that IS the wall, or erosion gullies carved into `dispY`.
- **Drift logs read as flat boards** and can still cut across the frame; they sit at y=0.4 and the
  bark texture is washed out at distance. Kickers placed by the Gauntlet are not in the occlusion
  fade list.
- **The narrows are still a pile of boulders, not a wall**, and the gap has no warning arrow/HUD line.
- **Balance is unverified**: nobody has played 17 rivers start to finish; par times and the new
  "60% of gates" goal are a guess.
- Salmon has no water shadow or spray trail; whirlpools have no pull-in telegraph.
- Crew are still toy figures, the raft is still a plastic donut; no clouds / cloud shadow.
- The Gauntlet is still one long up-front build (~0.3 s hitch); no gamepad; ghosts have no wake;
  dead code MAT.cliff / MAT.rampEdge / GEO.lantern.
- FPS not measured this round (no profiler pass); slab count went DOWN so it should be faster.

