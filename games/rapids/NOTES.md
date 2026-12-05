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
  manual fog. Plus instanced whitewater patches (`MAT.rapids`, `TEX.rap` streak texture) anchored in the
  current. All palettes in `WEATHER` (sky/light) and the bank `PAL` table.
- Sky = one ShaderMaterial: gradient, haze, sun glow, fbm clouds, stars (night), lightning; + sun sprites.
- Post: EffectComposer -> RenderPass -> UnrealBloom -> grade (vignette, saturation, warm tint, boost
  speed-streaks + chromatic aberration, damage rim, grain) -> OutputPass.
- Hazards: rocks, bark logs, drifting logs, whirlpools (capsize + mash), kicker waves, star tokens,
  supply crates, boost pads, gates, start/finish arches.
- Terrain: 10-point bank profile x canyon factor `CL`, strata-shaded vertex colours, instanced boulder
  belt, trees/conifers/bushes/reeds/pebbles with per-instance HSL jitter.
- **Score:** `addScore()` applies `G.mult`; `bumpRun(n)` raises the multiplier every 5 clean events and
  drives the CHAIN bar; `hurt()`/`missGate()` reset it. `setMult()` owns the chip + the "CHAIN x2!" teach pop.
- **Music:** `musUpdate()` schedules an 8th-note groove (kick, hats, bass, pentatonic arp) from Web Audio;
  tempo rises with boost and Gauntlet distance. `M` or the HUD SOUND button mutes.
- **Gauntlet:** `gauntletCfg(run)` builds a random 1.7-2.6 km river (random weather, density scales with
  the run number); gates are checkpoints (+8.5 s); `G.maxZ` is the distance record.
- `window.DBG` getters are test triggers; **URL self-test**: `#all&fps&t=l0@0,g1@2200,flip@900` runs a
  scripted playthrough (`&fps` draws an fps counter). `window.RAP` exposes state for harnesses.
- Camera: one code path with a `dm` (demo/menu) branch — cinematic high drift on the menu, low close chase
  in play. `G.slowmo` gives death/finish slow motion.

## Round 1 — bugs, controls, camera, game feel
Menu never showed on boot; start banner blocked the camera; stroke rhythm invisible (added pads);
foam collars underwater; no progress readout; abrupt start (GET READY->GO); static camera on bends;
gates read as floating planks; win/lose popped instantly; misc tuning.

## Round 2 — art direction overhaul
Water rewritten as a shader (was flat plastic cyan); real whitewater; 10-point bank profile + mottled
ground texture; 3 tree silhouettes with colour jitter; new sky shader; bloom + grade chain;
raft/paddle/crew rebuild; turbulent wake; arched gates with banners, buoys, pennants; themed HUD.

## Round 3 — new content
3 new rivers (8-11); drifting logs, kicker waves + star arcs, supply crates; whirlpools capsize
(mash A/D); kicker rebuilt with crest tube + telegraph runway; star tokens re-drawn; warmer dawn/sunset;
per-level canyon factor + boulder belt; wake quad fixed; damage flash edge-weighted; camera raised.

## Round 4 — depth, rewards, juice
Gauntlet mode (endless random river, checkpoints, medals); gates refill the clock; x1->x5 run
multiplier; PERFECT gates; procedural music; fog pushed out so the river reads crisp; rapids come in
sections; best time per river + NEW RECORD; camera FOV kicks on impacts; HUD explains the systems.

## Round 5 (this round) — full playthrough polish
Shot ~18 frames first (menu, first seconds, gate pass, ramp, whirl, capsize, night, storm, sunset,
log jam, gauntlet start/mid, lose, win, pause, R-restart, real keyboard input). The 10 worst problems
and the fixes:
1. **The menu card overflowed the viewport** — the bottom two rows of level cards and the footer were
   cut off with no way to scroll. -> card is now `max-height:calc(100vh-28px)` + `overflow:auto` with a
   styled scrollbar, 4-column grid instead of a wrapping flex row, smaller type everywhere, and the
   feature list collapsed to six one-line tags. Everything fits at 1280x720 and scrolls on short screens.
2. **The raft was tiny and the crew unreadable; the camera sat too high** so the river looked like a
   model railway. -> raft scaled 1.16, camera pulled to `dist 11.2 / hgt 5.35` with the look-at raised,
   so the paddlers, the paddles and the wake all read in the lower third.
3. **The water was milky pastel cyan** — everything (crests, banks, streaks, foam) mixed toward white.
   -> rewrote the shading balance: depth ramp is now a real smoothstep to the deep colour, base albedo
   darkened (`0.58+streak*0.82`), foam thresholds raised everywhere, crest foam gated by the rapids
   section mask, fresnel sky mix cut 0.45->0.28. The river now has depth and the whitewater sits in
   sections instead of being uniform noise.
4. **The instanced foam patches read as floating white clouds.** -> new `texRapids()` (stretched,
   flow-aligned streaks with a soft round mask), patches stretched 2.2-4x along the current and no
   longer randomly spun, opacity 0.33.
5. **The logs were bright yellow planks** that read as furniture, not hazards. -> bark texture rewritten
   dark and wet with algae blotches, end grain and knot colours darkened to match.
6. **The canyon banks were one flat brown wall** meeting a flat sky. -> per-vertex strata banding +
   height shading in `cfn`, rock palettes desaturated for dawn/day, sky horizon haze cut so the dawn and
   sunset skies are no longer muddy grey-pink.
7. **Storm weather looked like bright daylight** with neon-green banks. -> storm palette desaturated
   (grass, rock, sand, water deep/shal, sun intensity) so it reads as a grey squall.
8. **The x-multiplier was invisible until x2 and nothing taught it.** -> CHAIN chip is always on screen
   with a progress bar to the next tier, pops on every bump, and fires a one-time "CHAIN x2!" teach pop.
9. **No touch controls and no sound button** (M only) — mobile was unplayable. -> the A/D pads are now
   pointer targets, tapping the water still hops, and there is a SOUND/MUTED chip in the HUD.
10. **Losing was abrupt and the lose panel was wrong** — the panel popped in 800 ms with no drama,
    offered NEXT RIVER for a level you never finished, and hid the score. -> 1.1 s slow-motion death cam
    (0.75 s on a win), the float text now names the hazard (ROCK!/LOG!), the lose panel shows score,
    best and an `R` instant-restart hint, and NEXT RIVER only appears on a win.
Also: the menu backdrop is now a slow cinematic drift (high camera, wide look-ahead, lateral swing)
instead of the raft jammed against a bank; every `hurt()` reason is surfaced.

## Still weak (honest, for round 6)
- **The near bank on a bend is still a big flat mass.** The strata banding helps but the outer profile is
  one smooth ribbon; rock walls that meet the water, side-channels or a drop/waterfall section would do
  more than any colour tweak. Distant ridge silhouettes would kill the hard wall/sky edge.
- **The Gauntlet is still a long up-front build, not streamed chunks** — a 1.7 km build hitches ~0.3 s and
  there is a finish arch at the end. True chunk streaming is the right fix.
- **Water motion is texture-only**: no scrolling wake, no rain splashes in storm weather, no mist/god rays.
- **No gamepad support**; touch works but the pads are small and there is no hop button on touch.
- **Level curve is still script-tuned**: gates now pay time, so rivers 1-4 are probably generous and
  10-11 brutal. Nobody has played 11 rivers start to finish — a real balance pass (and per-level target
  times shown on the card) is still missing.
- **The crew still read as two coloured bottles at a distance**; arms/paddles only read up close.
- Score pop-ups can overlap each other and the gate banner; the float pool is only 10 and reuses the
  oldest slot, so a busy stretch loses pop-ups.
