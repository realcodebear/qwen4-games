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
- Banks: 10-point profile x canyon factor CL (wet shore -> scree -> cliff -> talus -> plateau),
  strata vertex colours, **instanced noise-displaced rock chunks bedded into the face** (round 10 —
  they used to be axis-aligned boxes that read as floating cardboard), boulder belt, trees/conifers/
  bushes (26% now turn autumn) / reeds / pebbles with per-instance HSL jitter, two ridge layers.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks,
  rim-only damage tint, grain) -> OutputPass.
- Hazards: rocks, spike reefs, bark logs, drifting logs, whirlpools, kicker waves, star tokens,
  supply crates, time gems, boost pads, slipstream lanes, cross-current bands, gates, arches.
- Score: addScore() x G.mult; bumpRun() / setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes.
- Camera: low chase cam y=3.8-4.1; **airborne height is clamped to 1.4 m for the lens** and it pulls
  toward the channel centre near a gate, so a kicker can never lift it into a banner (round 10).
  A passed gate hides 8.5 m behind the raft.
- window.DBG getters are test triggers; URL self-test #all&t=l0@0,g1@2200,flip@900.
  window.RAP exposes state. #tt turns time trial on.

## Rounds 1-8 (condensed)
1. Feel/bugs: menu on boot, stroke rhythm, foam collars, progress bar, GET READY->GO, slow-mo.
2. Art overhaul: water shader, real whitewater, bank profile, sky, bloom+grade, themed HUD.
3. Content: 3 rivers, drifting logs, kicker waves + star arcs, crates, whirlpool capsize.
4. Depth: Gauntlet, gates refill the clock, x1->x5 multiplier, PERFECT gates, procedural music.
5. Playthrough polish: teach pops, touch pads, slow-motion death cam naming the hazard.
6. Camera/HUD: chase cam lowered, decor out of the corridor, two ridge layers, bank = spring.
7. Art direction: opaque kicker wave, gorge bank profile, fog/grade/exposure retune, rope-laced raft.
8. Damage flash turned the world pink (grade term everywhere + a DOM gradient) -> rim-only; camera
   flew through gate poles -> channel-centre pull; kicker white blob -> dimmed aprons; crew rebuilt
   (jackets, helmets, paddles); pop-ups clamped in frame; gems/stars hide once passed; per-river
   signature cards + par times. Added TIME TRIAL ghost (10 Hz trace, +/- metres chip), slipstream
   lanes, cross-current bands, time gems, spike reefs, rivers 12-14.
9. Round 9 kept the file working; the "still weak" list it left is mostly still true (see below).

## Round 10 (this round) — full-playthrough polish
Ten problems found by shooting menu -> play -> gate -> kicker -> night -> gauntlet -> win -> lose:
1. **The canyon walls were floating cardboard boxes.** The round-8 ledge slabs were axis-aligned
   BoxGeometry planks with hard shadows, some hanging over the water. -> replaced with a
   **noise-displaced 20-tri rock chunk** (IcosahedronGeometry(0.62,0) warped by nse()), ~85% buried
   (bed = off - dp*0.72), random roll/yaw jitter, tighter colour band. The gorge reads as rock now.
2. **The camera flew into gate banners on kickers.** A kicker lifts P.y and camY added P.y*0.4, so
   the lens rose to banner height and "GATE 3" filled the screen with a pole in your face.
   -> airborne term clamped to 1.4 m, and a passed gate's whole group hides 8.5 m behind the raft.
3. **The wake was invisible** (MAT.wake.opacity capped at 0.2) so the river read as a flat blue
   plane with no motion. -> opacity now scales to 0.62 with speed and the mesh is wider.
4. **Score pop-ups printed on top of each other and clipped the frame edge** ("CURRENT +40" half off
   screen). -> simultaneous pop-ups stagger up *and* sideways, the clamp accounts for the scale-up
   and keeps them out of the HUD scrims (top range 168 px .. h-108).
5. **The win panel was bare** — the 3D confetti sits behind the blurred card, so finishing had no
   payoff. -> pooled DOM confetti layer (#confetti, 80 recycled elements, CSS cfall), a card pop
   animation and a gold-bordered win card.
6. **Every tree was the same green blob.** -> vary() takes an autumn hue; ~26% of broadleaves now go
   amber/russet, the rest vary in value.
7. First pass at the new chunks was a **pile of potatoes** (too big) -> size range pulled back to
   1.1-2.4 m depth so the wall stays a wall.
8. Pop-up vertical range collided with the top HUD scrims -> clamped.
9. Verified the whole loop after every edit: menu, rivers 1/5/8/13/14, night gauntlet, kicker, gate
   thread, win, wipe-out — **zero console errors** on every run.
10. Kept #all / #tt / the &t= self-test and every DBG trigger working.

## Still weak (honest, for round 11)
- **The rock wall is still "potatoes".** Better than planks but the chunks are smooth 20-face blobs,
  so the face reads as boulders, not stratified cliff. Next: flatten them along the bedding plane
  into shelves, add a dark contact decal under each lip, and alternate strata colour per band.
- **The left bank goes almost black at dawn/sunset** — the fill light only follows the raft, so the
  far wall loses all detail. Needs a shadow-side bounce light or lifted ambient.
- **The water still has no reflection** of the canyon, no rain splashes in storm, and the near-field
  band under the camera is flat.
- **The crew are still toy figures** — arms stroke but bodies do not lean in, and there is no blade
  splash where the paddle enters the water.
- **The menu is a wall of 14 identical grey cards**: no preview, no CONTINUE CTA, muddy blurred
  backdrop. It needs hierarchy.
- **The Gauntlet is still one long up-front build** (~0.3 s hitch) rather than chunk streaming.
- **No gamepad support**, and still no on-screen hop button for touch.
- **Balance is unverified**: nobody has played 14 rivers start to finish; par times are a guess
  (time*0.72) and cross-currents can still shove you into a bank at speed.
- **Ghost trails**: the ghost is a bare hull with no wake or splash, and the HUD does not say what
  it beat.
- Dead code: MAT.cliff, TEX.lantern/GEO.lantern. The hint strip can still touch a gate banner in the
  first few seconds.
