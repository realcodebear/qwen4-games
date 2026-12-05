# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, and in the air the same rhythm **spins the raft for
trick points**. Plus the **GAUNTLET** (endless random river, gates are checkpoints that refill the
clock) and **TIME TRIAL** (race the ghost of your best run).
**Core loop:** 17 rivers (60-130 s) + endless Gauntlet. Thread slalom gates (+150, PERFECT +240,
+3 s), **thread the narrows** (+220), grab current boosts (+40), ride a kicker through star tokens
(+120 BIG AIR), **spin for FRONTSPIN / DOUBLE / TRIPLE (+160 x n²)**, grab crates (repair / +250),
collect time gems (+5 s, +80), hold a slipstream lane, paddle against cross-currents, near-miss
rocks (+25), hop logs (+60 AIR), **dodge leaping salmon** (-2 s if one smacks you), **outrun a
rockslide boulder** (+300), avoid whirlpools / spike reefs / drifting logs / banks (3 hull hearts).
Clean runs stack a x1->x5 multiplier. 1-3 stars + best time + a saved ghost per river; best
distance + medal in the Gauntlet; `#all` opens everything, `#tt` forces time trial.

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); water = custom ShaderMaterial (waves, analytic normals, thalweg depth
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog) + instanced whitewater.
- Banks: 13-point profile x canyon factor, strata vertex colours, instanced noise-displaced rock
  chunks, boulder belt, merged conifer/broadleaf/shrub instances, reeds, pebbles, 2 ridge layers.
  One sun vector `_sd` (low, downstream) drives light + sky disc + water glitter.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks, rim
  damage, grain) -> OutputPass.
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes.
- **Occlusion fade:** logs / drift logs / kickers get cloned materials and fade out over the 8 m
  behind the hull so the chase camera never runs into a giant plank.
- window.DBG getters are test triggers (`l0..l16, gau, nw1, sa1, sl1, air, trick, win, kill, ...`);
  URL self-test `#all&t=l0@0,g1@2200,flip@900[&fps]`.

## Rounds 1-12 (condensed)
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
12. **Art direction pass:** fake env reflection in the water, flipped depth ramp, ONE sun vector,
   designed canyon palette (stored bright — the material multiplies by TEX.ground), whole-plant
   instances, decor placed on the *displaced* surface with a slope test, instanceColor seeding fixed,
   fatter gates, HUD chip rework, shadow-side fill light.

## Round 13 (this round) — NEW CONTENT
Ten problems found by playing (menu, L1 start, gate, kicker, storm, night, L13, narrows, salmon,
slide, win panel — 14 screenshots) and the fixes:
1. **The game had one mechanic repeated 14 times.** -> new skill mechanic: **AIR TRICKS**. The first
   stroke in the air locks a spin direction, the existing alternate rhythm feeds it; a live HUD
   read-out (`#spin`) shows degrees + a bar that lights up when the hull will square up. Land a
   whole number of turns for FRONTSPIN / BACKSPIN / DOUBLE / TRIPLE (160 x n²) and a x2 chain bump;
   land mid-spin and it is a SLOPPY LANDING (boost gone, hard shake). Hops now count as air time.
2. **No new hazards since round 8.** -> **THE NARROWS**: rock walls close the canyon to a single
   4-5 m gap, red/green marker posts downstream of the rocks, a glowing target line and boiling
   white water in the squeeze; the current funnels you toward the gap; threading it pays +220 and a
   x2 chain, missing it slams you into the wall. Spaced 70 m apart so two never read as one.
3. -> **SALMON**: fish arc across the channel on a cycle, telegraphed by a ripple ring on the water
   and a splash when they break the surface. A smack costs 2 s, the chain and all boost (no hull
   damage). Merged fish geometry (forked tail, dorsal, pectorals) with a silver belly and eyes.
4. -> **ROCKSLIDE**: a boulder arms behind you with a "ROCKSLIDE!" call-out, then hunts you down the
   canyon — faster than the current for ~7 s, then it falls back. Dust, churn, bow wave, proximity
   camera shake and rumble; survive it for +300 and a x2 bump. Scree scars mark where they come from.
5. **Three new rivers to carry the new ideas:** 15 Salmon Run (dawn), 16 The Narrows (sunset),
   17 Rockslide (storm, all three hazards). The Gauntlet graduates too: salmon from run 1, narrows
   from run 2, slides from run 3.
6. **A log or kicker the raft had just passed ended up as a giant plank across the bottom of the
   frame** (the lens is 9 m back). -> per-object material clones + an 8 m fade-out (`occl` list).
7. **The narrows walls read as black blobs** against the canyon. -> same bright rock family as the
   banks (the bank palette is stored bright because the shader multiplies by TEX.ground), taller
   striped markers standing downstream of the rocks, night/storm lamps only.
8. **The boulder read as a black ball on the bank.** -> brighter wet rock, a bow-wave foam decal, a
   dark waterline collar and a dust halo.
9. **The menu no longer fitted 17 rivers** — the last row was cut off. -> six tighter columns,
   compact cards, subtitle updated; the whole roster now fits at 720p.
10. **The salmon was a flat red paper cutout** (the belly clone stuck out sideways, one big triangle
    tail). -> re-modelled, two-lobed tail, smaller, desaturated with metalness so it reads wet.

Also: first-encounter teach pops for the narrows and the salmon, the play hint now mentions spinning,
a menu tag for the trick bonus, and per-level resets for every new object.

## Still weak (honest, for round 14)
- **The cliff chunks still read as separate angular slabs** rather than part of the face (carried
  from round 12 — still the single biggest art problem). They need the wall's vertex colour and a
  contact-shadow decal at their base.
- **The narrows are a pile of boulders, not a wall.** They need a real ridge mesh (a displaced
  ribbon welded to the bank profile) so the gap is a slot cut through rock, not a space between
  potatoes. The gap is also easy to miss at speed — a warning arrow / HUD line is missing.
- **The salmon has no shadow on the water** and no spray trail; at night it is a dark shape.
- **The rockslide is silent** (it reuses the whirlpool sound) and there is no screen-edge warning
  when it is right behind you — you only learn from the first call-out.
- **Tricks are tuned by feel, not playtested**: a hop with three strokes lands ~1 turn; nothing
  verifies that a kicker can reach a double or a triple, and no trick is required for 3 stars.
- **A faint white streaky decal appears over the far bank** in some frames (untracked since r12).
- **No clouds, no cloud shadow**; lightning still only affects the fill light.
- **The crew are still toy figures** and the raft is still a plastic donut (no fabric, no wet sheen).
- **Balance is unverified**: nobody has played 17 rivers start to finish; par times are a guess.
- **The Gauntlet is still one long up-front build** (~0.3 s hitch) rather than chunk streaming;
  no gamepad support; ghost trails have no wake; dead code MAT.cliff / MAT.rampEdge / GEO.lantern.
