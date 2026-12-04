# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, thread the slalom gates and hit the
star target before the timer dies. **9 mountains**, each introducing one new idea.

- Hook in 10 s: already at 120 km/h with snow spraying off the board.
- Loop: gate (+250) + ring (+200/+350) + boost (+120) + powder (+150) + trick score vs countdown;
  bail = tumble + -4 s; 1-3 stars from score targets + time bonus, best saved per mountain,
  `#all` unlocks, `#lvlN` / `#lvlNnear` debug hooks, `DBG.start(i)`.
- Controls: <-/-> carve, ^ tuck, SPACE hold=ollie, in the air <-/-> spin, ^/v flip, SHIFT grab,
  R restart, Esc menu.

## Round history
- **R0**: first build (heightfield mountain, instanced trees/rocks, gates, kickers, ollie+air
  trick model, pooled particles, menu/level-select/save shell).
- **R1**: feel rewrite — carve model, chase cam, landing grades + trick names + chain multiplier,
  HUD rebuild, kickers, powder bowls, moguls, audio.
- **R2**: art direction — per-mountain light rig, sky + sun billboard, procedural snow albedo +
  normal map, layered peaks, snow-laden spruces, rebuilt rider + kicker, glass HUD, new menus.

## R3 (this round) — NEW CONTENT + the wash fix
### The 10 worst problems (12 shot.mjs screenshots)
1. **The whole game was milk.** Bloom threshold was 1.05 and the sunlit snowfield is far brighter
   than that, so *everything* bloomed: no contrast, no depth, grey-blue mush on every level.
2. **Peaks were floating cardboard.** Flat grey triangles either sitting on the snow line or, once
   moved, hanging in the sky (the hill falls 400 m over a run and the massifs had a fixed base y).
3. **Piste was a blank white sheet** — no drifts, no form, no near-camera detail at all.
4. **Gates were fat pale-cyan pillars** with a big pale billboard curtain; they dominated the frame.
5. **Nothing on the ground required the ollie** — the jump mechanic was optional decoration.
6. **Speed streaks were world-space white lines on the snow** = scratches/damage.
7. **All 6 levels felt the same** (gates + kickers + trees). No collectibles, no dynamic hazard.
8. **Level cards were identical grey boxes**; you could not tell what a mountain was about.
9. **HUD star pips were invisible** (dark-on-dark) and the objective of a level was never stated.
10. **Powder patches were a colour tint + flags**; the "bowl" had no geometry, and the mounds that
    were later added filled the screen with a pale dome when the camera passed through one.

### What I changed — content
- **3 new mountains (9 total, 3x3 grid)**: `4 Blue Ice`, `6 Log Jam` (11 logs), `8 Avalanche Run`.
  Every old mountain kept and got the new elements threaded in (logs 2-4, ice 2-3, rings 2-3,
  boost strips 1-3), with the star targets re-tuned upward.
- **Fallen logs** span the whole piste: the only way past is a charged ollie (or a kicker pop).
  Bark + snow cap + orange hazard stripe + big end flags. Crash `LOG!` if you are under 1 m up.
- **Blue ice patches**: baked into the terrain vertex colour *and* a shiny cracked-surface disc.
  Grip drops to ~24 %, steering authority to 34 %, friction nearly gone, wobble kicks in — you
  have to set the line before you enter it.
- **Air rings**: floating tori over the kickers (+350, air) and low rings on the piste (+200).
  New HUD chip `○ n/m`, spark burst + ring flash + rising chime; feeds the chain multiplier.
- **Boost strips**: green chevron pads, +7.5 m/s and +120, green spray wash, camera kick, whoosh.
- **Avalanche** (mountain 8): a chasing slab with rubber-banding (it hovers 16-46 m back and
  surges), a red chase meter with a live metre readout, a white blowing-snow wash that ramps with
  proximity, snow streaming past the lens, rumble + shake, and a real fail state (`AVALANCHE!`,
  -4 s, it drops back 60 m).
- **Level idea banner**: each run opens with a 4 s gold banner naming the new mechanic.
- **Level select**: mechanic badges (`LOG JAM`, `BLUE ICE`, `AIR RINGS`, `⚠ AVALANCHE`, `MOGULS`),
  gate/length line on the cap, locked cards keep their colour instead of going fully grey.

### What I changed — look
- **Bloom threshold 1.05 -> 1.85-1.95** (1.15 at night): the snow no longer blooms, only emissives
  and the sun. One-line change, the single biggest improvement of the round.
- Lighting/exposure retuned (hemi .92->.70, sun 3.1->3.5, exposure 1.02->0.94), sky bottom stop
  de-whitened, per-level fog pulled in (60/300) and fog colours deepened -> real light/shadow-side
  snow and a readable horizon.
- **Peaks**: 3 rings at 700/1150/1750 m, 2-3 overlapping cones each, base sunk to
  `-pz*slope-14` so they stand *in* the hillside instead of floating; hazed 55-72 % toward the
  horizon colour; camera far plane 900 -> 3400 so the outer rings exist at all.
- **Drift mounds** (InstancedMesh, ~55 per 100 m) with the snow normal map: wind form near the
  camera, kept off the racing line and clear of gates/kickers/trees.
- **Powder bowl** is now a rim of 12 low mounds around a tinted hollow (rideable middle, and the
  camera can never be inside one).
- **Gates slimmed** (pole .1->.1 m, 3.7 m tall, dark base + bright band + small cap), curtain
  opacity .34 -> .15, flags shrunk. **Speed streaks re-cut as camera-space dashes** (short, at the
  frame edges, opacity .2) instead of scratches on the snow.
- HUD: pips bigger/brighter with glow, avalanche chip, ring chip, idea banner, snow wash layer.

Verified with shot.mjs: start, 9-card select, levels 1/3/4/6/7/8/9, ice, logs (crash), rings
(collected, counter ticks), boost, avalanche meter, win panel, fail panel — **no console errors**.

## Still weak (be honest — R4 starts here)
- **The avalanche is heard and read, never seen.** It is behind the camera by definition; the
  tension is carried entirely by the HUD chip, the white wash and the shake. A rear-view inset, a
  mirror, or making the slab crest *over* the ridge ahead would sell it.
- **Mid-ground is still empty** on straights: 40 % of the frame is sky and the next 30 % is blank
  snow until the next gate. No framing props (cliff bands, rock arches, a lodge, lift pylons).
- **Trees are still one silhouette** at three scale classes, no wind sway, no fallen logs standing
  as scenery (the new logs are gameplay only), no boulder clusters on the banks.
- **Ice reads as a pale disc, not as ice** — no reflection, no blue depth, no sound of skating;
  the gameplay effect is stronger than the visual.
- **Level-select caps are still CSS gradients**, not thumbnails of the real mountains.
- **No landing aid in the air** (rotation dial / landing shadow ring): grades are still guesswork.
- Trick scoring is untuned against a human (only the scripted autopilot has played it); the
  autopilot cannot ollie, so logs/rings are effectively untested by it.
- Sound is unverified by ear; no music or per-level ambience. No touch/gamepad controls.
