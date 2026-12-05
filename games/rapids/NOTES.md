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
6. Camera/HUD: chase cam lowered, decor out of the corridor, two ridge layers, bank = spring.
7. Art direction: opaque kicker wave, gorge bank profile, fog/grade/exposure retune, rope-laced raft.
8. Damage flash retune, camera-vs-gate pull, crew rebuild, pop-up clamping, TIME TRIAL ghost,
   slipstream lanes, cross-currents, time gems, spike reefs, rivers 12-14.
9-11. Cliff rocks noise-displaced; water plane narrowed; thalweg pull; kicker became a curved hump;
   boulders bedded; strokes got splash + FOV kick + hull squash; wake opacity floor; menu CTA.
12. Art direction pass: fake env reflection, flipped depth ramp, ONE sun vector, designed canyon
   palette, whole-plant instances, decor on the displaced surface, fatter gates, HUD chip rework.
13. New content: **AIR TRICKS** (spin lock + live read-out + FRONTSPIN/DOUBLE/TRIPLE), **THE NARROWS**
   (rock walls + one gap), **SALMON** (leaping fish, -2 s), **ROCKSLIDE** (hunting boulder, +300),
   rivers 15-17, per-object occlusion fade, teach pops.

## Round 14 (this round) — the canyon was a smooth dune
Ten problems found by playing (menu, L1 start, gate, kicker, narrows, salmon, slide, capsize, death,
win — 20 screenshots):
1. **THE BANK GEOMETRY WAS NEVER DISPLACED.** `ribbon()` pushed `t.y` straight into the position
   buffer; only the *vertex colours* used the `nse()` noise. So the whole canyon was a perfectly
   smooth ruled surface (a sand dune) while every colour band, every tree and every rock was placed
   against a displaced version of it. -> `ribbon()` takes a `yoff` callback and the banks pass
   `bankYo`. This single change turns the frame from a dune into a rugged gorge and makes the
   existing decor line up. Biggest visual win in the game.
2. **The cliff slabs floated in mid-air** (reported every round since 8). Two separate bugs:
   (a) they solved the wall with the wandering `cw` offset, which the *geometry* never applies —
   up to 2.4 m of pure error; (b) `bed = off - dp*0.72` moved them toward the river, i.e. IN FRONT
   of the face, when the rock mass is at greater |d|. -> solve against the real profile, and bed at
   `off + dp*0.55`.
3. **The slabs were black blobs** on every level: TEX.rock (~0.55 grey) times a darkened instance
   colour = under half the albedo of the bank beside them. -> bright warm base colour + instance
   colour 1.15-1.6x of the bank palette.
4. **Long call-outs ran off both screen edges** ("PADDLE A / D IN THE AIR TO SPIN!" was cropped and
   unreadable, "MASH! 0/6" overlapped a gate banner). -> `bigPop()` now scales 52->24 px by string
   length and clamps to 86vw.
5. **The trick read-out sat dead centre on top of the raft and crew**, hiding the water you must
   read while spinning. -> moved to `bottom:150px`, between the paddle pads.
6. **The rockslide was silent and invisible** once the first call-out faded — the boulder is behind
   a 9 m-back camera, so you literally could not see the threat, and at 6 m it filled a third of
   the frame with grey. -> low rumble + sub thump while it hunts, a red `#rearwarn` band that grows
   up the bottom with the live gap in metres, and the mesh drops out inside 12 m (churn, shake,
   rumble and the band carry it from there).
7. The waterline clamp that used to live inside the colour callback had to be lifted out into
   `bankYo` so geometry and colour stay identical (a mismatch here shows the water plane through
   the bank).
8. Debug surface added: `window.RAP.scene()/hideSlabs()/hideSpires()/names()` — three rounds were
   lost guessing which InstancedMesh was floating; now it is one eval.
9. Verified still working after every edit: menu, L1 start, gates, kicker + star arc, trick landing
   ("BACKSPIN! +319"), narrows, salmon, rockslide, capsize, timeout panel, win panel. Zero console
   errors on all runs.
10. Did NOT get to (ran out of time, see below): the narrows gap indicator, a per-level goal chip,
    a win-panel score breakdown, and the passed-log plank.

## Still weak (honest, for round 15)
- **The cliff slabs still read as shelves stuck on the face, not strata.** They are bedded now but
  they are icosahedron blobs; a real fix is a displaced ridge ribbon welded to the bank profile,
  or at least contact-shadow decals at their base. The sun-side wall is still a big smooth tan
  slope because the flat fill light kills all its form.
- **Storm/night palettes are still too dark on the shade-side wall** — the slabs go near-black
  again there because `PAL.rock2` is very dark and the fill is cool.
- **A passed log can still end up as a plank across the frame** (the 8 m fade misses drift logs and
  kickers placed by the gauntlet); logs also read as flat yellow boards, not bark.
- **No goal framing beyond "GATES 0/4".** No target score, no objective chips, no star criteria
  shown during play; the win panel gives no score breakdown. This is the biggest remaining
  "fun/depth" gap and it is untouched.
- **Tricks are still tuned by feel**; no verification that a kicker can reach a double or triple,
  and no trick is required for 3 stars.
- **The salmon has no shadow on the water** and no spray trail; at night it is a dark shape.
- **The narrows are still a pile of boulders, not a wall**, and the gap is easy to miss at speed —
  still no warning arrow / HUD line.
- **Balance is unverified**: nobody has played 17 rivers start to finish; par times are a guess.
- **No clouds / cloud shadow**; lightning only affects the fill light. Crew are still toy figures;
  the raft is still a plastic donut.
- **The Gauntlet is still one long up-front build** (~0.3 s hitch); no gamepad; ghosts have no wake;
  dead code MAT.cliff / MAT.rampEdge / GEO.lantern.
