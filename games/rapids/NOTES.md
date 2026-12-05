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
  bright scrolling downstream current lines, manual fog. Plus instanced whitewater patches
  (`MAT.rapids`, `TEX.rap` streak texture) anchored in the current. Palettes in `WEATHER`, bank `PAL`.
- Sky = one ShaderMaterial: gradient, haze, sun glow, fbm clouds, stars (night), lightning; + sun sprites.
- **Two instanced distant ridge layers** (`buildWorld`) so the canyon never ends in a hard edge on the sky.
- Post: EffectComposer -> RenderPass -> UnrealBloom -> grade (vignette, saturation, warm tint, boost
  speed-streaks + chromatic aberration, damage rim, grain) -> OutputPass.
- Hazards: rocks, bark logs, drifting logs, whirlpools (capsize + mash), kicker waves, star tokens,
  supply crates, boost pads, gates, start/finish arches.
- Terrain: 10-point bank profile x canyon factor `CL`, strata-shaded vertex colours, instanced boulder
  belt, trees/conifers/bushes/reeds/pebbles with per-instance HSL jitter, all pushed away from the
  camera corridor.
- **Score:** `addScore()` applies `G.mult`; `bumpRun(n)` raises the multiplier every 5 clean events and
  drives the CHAIN bar; `hurt()`/`missGate()` reset it. `setMult()` owns the chip + teach pop.
- **Music:** `musUpdate()` schedules an 8th-note groove (kick, hats, bass, pentatonic arp) from Web Audio;
  tempo rises with boost and Gauntlet distance. `M` or the HUD SOUND button mutes.
- **Gauntlet:** `gauntletCfg(run)` builds a random 1.7-2.6 km river; gates are checkpoints (+8.5 s);
  `G.maxZ` is the distance record.
- `window.DBG` getters are test triggers; **URL self-test**: `#all&fps&t=l0@0,g1@2200,flip@900`.
  `window.RAP` exposes state for harnesses.
- Camera: one code path with a `dm` (demo/menu) branch. In play it is a **low chase cam at y≈3.8-4.1**,
  i.e. just under the gate banners, 8.9-10 m behind. `G.slowmo` gives death/finish slow motion.

## Rounds 1-5 (condensed)
1. Bugs/feel: menu on boot, start banner, stroke rhythm pads, foam collars, progress readout,
   GET READY->GO, camera on bends, readable gates, slow-mo win/lose.
2. Art overhaul: water rewritten as a shader, real whitewater, 10-point bank profile + ground texture,
   tree silhouettes, sky shader, bloom + grade, raft/crew rebuild, arched gates, themed HUD.
3. Content: 3 new rivers, drifting logs, kicker waves + star arcs, supply crates, whirlpool capsize,
   warmer dawn/sunset, per-level canyon factor, boulder belt, camera raised.
4. Depth: Gauntlet mode, gates refill the clock, x1->x5 multiplier, PERFECT gates, procedural music,
   rapids in sections, best time + NEW RECORD, FOV kick on impacts.
5. Playthrough polish: menu card fits the viewport, raft/camera scale, water shading balance, streak
   whitewater, dark wet logs, bank strata, storm desaturated, CHAIN chip + teach pop, touch pads +
   sound button, slow-motion death cam with the hazard named on the panel.

## Round 6 (this round) — camera, framing, HUD and the first ten seconds
Shot 20+ frames first (menu, GET READY, first strokes, gate pass, capsize, whirl, night, storm,
gauntlet, win, lose, R-restart, real keyboard). The 10 worst problems and the fixes:
1. **The camera flew straight through the gate arch** — a yellow tube and a pennant filled the whole
   screen for ~0.3 s on every gate. The chase cam sat at y≈5.9, exactly in the banner/pennant band.
   -> camera height is now a single `camY` (≈3.8-4.1, no hidden `+1.2`) and the gate banner, pennants
   and night lamps were raised to y 5.1-5.75 so the camera passes cleanly underneath.
2. **The raft was small, low and half off-screen.** The old camera was `dist 11.2 / hgt 5.35 +1.2`.
   -> `dist 8.9 + spd*0.10`, `camY 3.8 + spd*0.022`, look-ahead raised to 26 m. The raft now fills the
   lower third and the paddles read; the horizon still has room for the river.
3. **Trees and boulders 2.6-4 m from the waterline were 3x the raft** and sat inside the camera
   corridor, so a canopy filled half the frame. -> decor belt pushed to `HW+5.5..HW+28`, tree scale cut
   ~35%, bank boulders moved out and shrunk, and two smaller shrub belts added close in so the shore is
   not bare. Nothing large is ever inside ~9 m of the camera path now.
4. **The first 12 seconds of every level were empty water** — first rock at z=60, first gate at z=106,
   first boost pad at z=90. -> first gate at z=56 (~5 s in), three rocks seeded from z=30, and a
   guaranteed current-boost pad at z=30-38. The run now has something to grab immediately.
5. **The canyon wall ended in a hard straight edge against the sky** and read as a paper cutout.
   -> two instanced cone ridge layers at 104-260 m, hazed toward the sky colour, every 26 m on both
   sides. The wall now has distant mountains behind it in every weather.
6. **The HUD was a mess of overlaps**: the D pad sat under the SOUND chip, the boost bar was hidden
   behind the hint strip, the CHAIN chip was a dim orphan under the hearts and the progress bar was a
   10 px grey line with no readout. -> pads moved to the bottom corners (68 px, pointer targets),
   boost bar alone at bottom centre, SOUND moved to the top right, CHAIN to the left column under
   GATES, progress bar 420x15 with live gate ticks and a `27 / 430 m` readout, and the hint strip
   moved under the bar and auto-fades after 9 s.
7. **Nothing loud happened on a gate, big air or a capsize.** -> new `#bigpop` centred call-out
   (PERFECT! / GATE +3s / BIG AIR! / CAPSIZE!) with a spring scale animation on top of the existing
   float text and ring burst.
8. **Grinding a bank was a dead end** — the raft stuck to the wall, lost all speed and only played a
   scrape sound. -> the bank is now a spring: it kicks you back into the current
   (`vx -= sign*7.5`), keeps a little speed, sprays gravel and shows a pulsing `! BANK!` chip.
9. **The water was a flat pastel sheet** with white paper-cloud foam patches around every rock.
   -> depth ramp retuned to a real smoothstep, albedo contrast up (`0.46+streak*1.06`), brighter
   scrolling downstream current lines, foam-decal collars shrunk 5.2->3.5 and opacity 0.75->0.40,
   rapids patches tinted and dropped to 0.24, wake trail widened and cut to 0.20 so it reads as a
   trail instead of two dashed stripes.
10. **A capsized raft was an invisible black crescent** (roll 90°, near-black `raftDark`, and the
    crew/paddle spun away in yaw). -> `raftDark` lightened to a wet grey, roll target 62° with a
    smaller yaw offset and a lower seat so the tube, the crew and the paddle all still read, plus a
    continuous churn of foam while you mash.
Also: `#all` menu re-verified at 1280x720, 58-60 fps on storm/night/gauntlet, zero console errors.

## Still weak (honest, for round 7)
- **The near bank is still a smooth ribbon.** Strata + shrubs + ridges help, but there are no vertical
  rock faces meeting the water, no side-channels, no drop/waterfall set-piece. This is the single
  biggest remaining art gap.
- **Balance is still untested.** Nobody has played 11 rivers start to finish since gates started paying
  time and the first gate moved to z=56. Rivers 1-4 are probably generous, 10-11 brutal, and the level
  cards still do not show a target time.
- **Water motion is texture-only** — no scrolling wake behind the raft, no rain splashes in storm,
  no mist or god rays at dawn.
- **The Gauntlet is still one long up-front build** (~0.3 s hitch) with a finish arch; true chunk
  streaming is the right fix.
- **No gamepad support**; touch works but there is still no on-screen hop button.
- **The crew still read as two coloured bottles at a distance**; arms/paddles only read up close.
- **Score pop-ups can still overlap** the gate banner and each other; the float pool is 10 and reuses
  the oldest slot, so a busy stretch loses pop-ups.
- **The low camera means a raft hugging a bank can hide behind near-bank boulders** for a moment.
