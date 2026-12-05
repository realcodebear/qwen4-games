# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden RINGS,
thread RIBBON GATES, ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE
windows for x2, fight out of RIP CURRENTS, grab the PEARL — and now **dodge the CLOSE-OUT**, a
wall of whitewater that spans the face with no line through it.
**15 beaches + 2 bonus modes** (Score Attack endless, Barrel Jam challenge), 1-3 stars, boards +
wetsuits unlock, PRO mode, localStorage saves. `?all` / `#all` unlocks everything; `?lvl7`
preselects, `?play` starts, `?auto` autoplays, `?win` results. `window.__S.surge(hi, z)` forces a
close-out, `window.__S.nanScan()` scans every geometry for NaN positions.

## Rounds 1-17 (condensed)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead
  Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2-R6** art direction (ripple normals, form shading, low side sun, procedural sand); camera
  re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; CLOSE CALLS + FEVER;
  wave rebuilt so the camera is never inside it; palette + light rebuild; LOW BOARD CAM; night foam.
- **R7-R10** ocean palette, streaming foam trail, instanced clouds, radial blur; RIBBON GATES,
  DOLPHINS, KELP, TRICK CHAIN; RUN SECTIONS (own multiplier + objective + banner), PRO mode,
  live HUD, content density, results stats.
- **R11-R12** THREE-QUARTER SURF CAM, faceFpAt() camera-height fix, the lip always throws, board
  and rider proportions, spray doubled, wipeout rig; four horizon landmasses, sea-glass HUD.
- **R13** RIP CURRENT + PEARL/PEARL RUSH, THE CHANNEL, beaches 12-13, menu fit to 720 px,
  `?all/?lvl/?play/?auto` debug switches.
- **R14** pop column, combo fuse bar, JUDGE GRADE S/A/B/C/D + coaching line + unlock callout,
  fail panel that names the gap, rated level grid, rip churn rebuilt, sound on every beat.
- **R15** wipeout cam re-rig, splash rescale, aerial cam tightened, hazards lightened, HUD hidden
  behind the verdict, one number format, win titles.
- **R16 THE CAMERA WAS THE GAME.** New base rig looks DOWN THE LINE so the wave reads as a wall
  peeling away; lens height is the face meter; carve banks the horizon; mist/droplets rescaled.
- **R17 ART DIRECTION.** Three-lobe ocean specular (the face is liquid, not vinyl), offshore swell
  bands + whitecaps, chroma set to zero, collectibles rebuilt as GOLD RINGS, rider arms/hair fixed,
  cloud fresnel, wet basalt rocks, gold pops with a dark stroke, translucent menu.

## Round 18 (this round) — NEW CONTENT: THE CLOSE-OUT
Focus was real new content that every old system keeps working.

### The 10 problems I set out to fix / found this round
1. **Every hazard was a POINT.** Thirteen beaches, nine hazard types, and all of them were solved
   the same way: thread a line. There was no obstacle that changed how you ride.
2. **The late beaches were only "more of the same, faster".** Big Wave Day is beach 13 with every
   knob turned up; nothing new arrives after beach 12.
3. **There was one bonus mode.** Score Attack (endless) — no second way to play, nothing to chase.
4. **The section vocabulary was fixed.** Nine section types, and the run always opened warm and
   closed sprint with the same middle shuffled.
5. **`unlocked()` was hardcoded to `mode === 'endless'`**, so any second mode would have been
   silently locked behind a beach that never opens.
6. **The close-out had no visual language of its own** — the first build was three transparent
   vertical stripes (a horizontal edge mask applied to a repeating texture) and read as nothing.
7. **`Math.pow(negative, 2.15)` produced NaN** in the surge geometry: 4 meshes with NaN positions
   and a `computeBoundingSphere` console error. Found with a new `__S.nanScan()` helper.
8. **`spawnOne()` grabbed the pool before it knew the kind**, so `grab('surge')` threw
   `pools.surge is not iterable` on the first surge.
9. **`buildPools()` runs before `const G` exists**, so the surge pool cannot call `waveHAt()` at
   build time — it must use a nominal height and be re-scaled per frame.
10. **Objectives read "RIDE 1 BARRELS"** and the menu how-to never mentioned the new threat.

### What I changed
- **THE CLOSE-OUT (new hazard class, `surgeH` / `surgeL`).** A rolling wall of whitewater built as
  a face-hugging sheet in unit-face coordinates (same trick as the rip), spanning trough to lip and
  standing `SURGE_RISE = 0.50` of the live wave height tall **inside its danger band** and almost
  flat outside it — so you can SEE which half of the face it owns. Two layers (a dark back sheet
  and a bright front sheet), a painted boiling-foam canvas texture scrolled upward, an additive
  haze sprite, and mist/spark particles thrown off the crest while it is still up the line.
- **Two reads, both existing verbs.** High surges (fp .36-1.02) force you DOWN, low surges
  (-.02-.60) force you UP; the alternative is always a clean launch — clearing it needs
  `y - face > waveH*0.5`, which a full Space off the lip gives. Dodging pays 260 (shaved) or 420
  (air dodge) times combo and multiplier, +26 fever, a close call, hit-stop and a whoosh.
- **Telegraph.** `CLOSE-OUT 48 m · GO LOW ▼ or SPACE` in a white warning chip — the only hazard
  whose chip contains the answer instead of a distance alone. First close-out of a session always
  fires a teaching banner.
- **Beach 14 — Whiteout Alley** (`surges: 1.5`, logs + rocks + surfers): the close-out beach.
- **Barrel Jam — CHALLENGE MODE** (unlocks at 9 stars): curl 2.45, `jam: true`, 1500 m, goal 8
  tubes, and a NEW section type `THE JAM` (mul 1.85, curl 2.35, obj 2 barrels) so the run is
  jam-bowl-jam-pack-jam-sprint instead of the usual tour.
- **The close-out is also in Big Wave Day (0.8) and Score Attack (0.7)**, so the new mechanic is
  in the endgame and in endless, not only on one beach.
- **Mode plumbing generalised**: `MODE_LABEL` / `MODE_NEED` tables drive the menu tile text and
  the unlock rule, so a third mode is a data change.
- Small fixes: pluralised section objectives, results stat "close-outs dodged", how-to line
  explains the close-out, `__S.surge()` / `__S.nanScan()` debug aids.

### Verified with shot.mjs (zero console errors on every run)
Menu with 15 tiles, beach 14 ride, forced high and low close-outs at range, the wipeout the close-out
causes, Barrel Jam ride, the results panel with the new stat.

### Still weak — start the next round here (be honest)
- **THE CLOSE-OUT STILL DOES NOT READ AS A WALL.** Because the camera looks down the line and the
  face is nearly edge-on, the sheet projects to a white patch near the crest, not an overhanging
  mass. The fix is geometry, not texture: the wall should stand off the face toward the trough and
  curl over (a lip-shaped extrusion), or be reinforced with a bank of 3D foam puffs along its crest
  like the rip's `ripPuffGeo`. This is the single biggest remaining win.
- **The dodge is binary and easy to farm.** `SHAVED IT` fires whenever the wall passes within 2.8 m
  of z even if you were never in danger; it should require the band to have actually covered you.
- **No HUD pressure meter.** A chip telling you the answer is good; a bar showing how much of the
  face is blocked, and a slow-motion "read" window when the wall is 30 m out, would make it a set
  piece instead of a rock with a bigger hitbox.
- **The lip curl is still soft** (R17 carry-over): no hard overhanging silhouette against the sky.
- **Right half of the frame is still a smooth cyan gradient** mid-face; the mid-field detail dies.
- **No sun in frame**, so the glitter path has no visible source.
- **Arms read as T-pose stubs** at chase-cam distance; they need an elbow and a carve-driven pose.
- **60 fps is assumed, not measured**, and the ocean shader grew again in R17.
- **Score targets have never been re-tuned** against the real flow rate; x3-x5 combos still arrive
  inside 4 s.
- **Barrel Jam is a reskinned level, not a mode**: no separate scoring rule, no jam-specific
  HUD, no unlock reward beyond a star.
