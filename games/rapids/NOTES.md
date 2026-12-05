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
- River = generated ribbon(); aEdge drives the water shader. Water = custom ShaderMaterial: waves +
  analytic normals, **thalweg depth ramp (dark centre / bright shallow edges)**, 3 fbm layers, bank
  foam, rapids sections, **fake env reflection (sky above / canyon wall below, fresnel)**, sun path +
  glitter, near-field micro detail, fog. Plus instanced whitewater patches; wakeMesh is the speed cue.
- Banks: 13-point profile x canyon factor CL, strata vertex colours (3 frequencies: base / pale
  sandstone seam / dark crevice), instanced noise-displaced rock chunks bedded into the face, boulder
  belt, trees (merged 4-tier conifer + lobed broadleaf), shrub clusters, reeds, pebbles, 2 ridge layers.
- **One sun vector** (`_sd`, low and downstream) drives the directional light, the sky disc and the
  water glitter, so the canyon is backlit and a light path runs down the middle of the river.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks, rim damage,
  grain) -> OutputPass.
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes.
- window.DBG getters are test triggers; URL self-test #all&t=l0@0,g1@2200,flip@900[&fps].

## Rounds 1-11 (condensed)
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
10. Cliff chunks became noise-displaced rocks; camera clamped under gate banners; wake opacity raised;
    pop-ups staggered; DOM confetti on win; autumn trees.
11. Water plane narrowed + shore noise floored (blue polygon gone); thalweg pull so an idle raft stops
    grinding the bank; camera stays on the raft on bends; kicker became a curved hump; boulders
    noise-displaced and bedded; strokes got a real splash + FOV kick + hull squash; wake opacity floor
    raised; star pop-ups merged; menu CTA + level highlight; shadow-side fill light; storm rain retuned.

## Round 12 (this round) — art direction pass
Shot menu -> L1 play -> gate -> kicker -> idle -> capsize -> dawn/noon/night/storm/sunset -> gauntlet ->
win -> lose, reviewed all 20 PNGs. The ten worst problems and the fixes:
1. **The water was a flat plastic blue sheet with no reflection.** -> the shader now reflects a fake
   environment: sky where the normal points up, dark canyon wall where it points sideways/down,
   fresnel-weighted, tinted toward the water colour, plus a reflected sun streak.
2. **The depth ramp was inverted** — deep navy against the banks, pale cyan in the middle. -> flipped:
   dark thalweg down the centre, bright shallow shelves at the edges, and a mild saturation lift.
3. **Three different sun directions** (light behind the camera, sky disc ahead-right, water glitter
   behind-left) so nothing agreed about where the light came from. -> one `_sd` vector, low and
   straight downstream, drives light + sky disc + water path. The canyon is now backlit with rim-lit
   cliff tops and a glitter path down the river.
4. **The banks rendered as chocolate / molten orange.** -> new designed canyon palette per weather
   (cool slate + warm sandstone, desaturated), three strata frequencies, and the palette is stored
   BRIGHT because the material multiplies it by TEX.ground (~0.70) — that squaring is why everything
   read dark. Sunset/dawn palettes desaturated so warm light tints the rock instead of replacing it.
5. **Vegetation was pure-green lollipops.** -> one instance is now a whole plant: a merged 4-tier
   conifer and a 5-lobe noise shrub; broadleaf canopies are 2-4 lobes. Foliage palette darkened and
   cooled, autumn instances are a warm multiplier.
6. **Decor was bolted to the undisplaced profile** (trees on cliff faces / floating). -> `bankY(ad,z)`
   now solves the displaced surface and `plantable()` rejects any offset whose local slope is > 0.62,
   redrawing up to six times; boulders use the same solver.
7. **instanceColor squared the darkening** (colour x colour) so rocks and shrubs were half brightness.
   -> variation now seeds white.
8. **The gate was a wire-thin arch with bead buoys** — no weight at 40 m. -> fatter mast + additive
   glow shell, thicker poles, bigger striped buoy, lit cap sprite and a foam skirt on the water.
9. **The HUD had debug-ish bits**: a wide "SOUND" pill in the score column, an unlabelled pink heart
   row, a flat grey progress slab. -> sound is a round icon toggle, hull is a labelled chip, the
   progress bar is an inset track with a glowing gradient fill and a travelling sheen.
10. **The shadow side of the canyon went black** once the sun moved downstream. -> sky-side fill
    raised to 1.75 (night 1.55) and ambient lifted; the night palette lightened so the walls read as
    moonlit rock rather than cut-outs.

## Still weak (honest, for round 13)
- **The cliff chunks still read as separate angular slabs** rather than part of the face — they need
  to share the wall's vertex colour and get a contact-shadow decal at their base.
- **A faint white streaky decal appears over the far bank in some frames** (seen top-right on rivers
  4 and 1). Not yet traced — probably a mis-scaled foam/rapids apron.
- **The sky has no visible clouds** at dawn/day (the fbm band is too subtle) and no cloud shadow.
- **The crew are still toy figures** — arms stroke and the hull squashes, but bodies do not lean in.
- **The raft is still a plastic donut**: no fabric texture, no wet sheen, no waterline dirt.
- **Balance is unverified**: nobody has played 14 rivers start to finish; par times are a guess.
- **The Gauntlet is still one long up-front build** (~0.3 s hitch) rather than chunk streaming.
- **No gamepad support**; no touch gesture for leaning.
- **Ghost trails**: bare hull, no wake or splash, and the HUD does not say what it beat.
- Lightning only affects the fill light, not the sky or a bolt mesh. Dead code: MAT.cliff,
  MAT.rampEdge, TEX.lantern/GEO.lantern.
