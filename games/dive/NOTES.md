# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x), BURN the jet pack for 2x points, grab gold coins to refill
the jet, ride updrafts, dodge crows / storms / whirlwinds, pop the chute, stick the bullseye on the
beacon pad. 10 drops + endless SKY RUN, 1-3 stars + S/A/B/C rank, 4 suits, endless top-3 leaderboard,
`#all` unlocks all.

## Round 6 — focus was bugs / controls / camera / feel in the first 10 seconds

The 10 worst things I saw (start screen, first 3 s, mid-fall, hazards, chute, win, SKY RUN):

1. **THE PLAYER WAS UNFINDABLE.** In 4 of 8 review frames I could not locate the character. At
   PSC 1.72 he was a 30 px dark speck on a green field, and the camera put him at y=296 — dead
   centre, exactly under the DROP banner, the combo chip and the warning chip.
2. **"LINE UP — YOU'LL MISS THE GATE" fired in the FIRST SECOND of every drop.** The prediction was
   `p + v*t` 1.25 s ahead; at t=0 the velocity is zero, so it is always outside the rim. The game
   accused the player of failing before he had done anything, on every level, every time.
3. **PERFECT! and +2000 x22 spawned as two stacked floats AT the gate** — i.e. exactly where the
   player had just been. The most important moment of the game blanked the middle of the screen.
4. **Crows were 7 m-wide black monsters** filling a quarter of the frame. The 30 m lens guard never
   fired, because the chase camera already sits 35 m behind the player.
5. **Storms were 20 m-wide dark grey boulders** with a 6 m kill radius, so a rock twice the size of
   the danger crushed you and looked like a rendering error.
6. **Gust corridors were 12 opaque white additive bars, 9 m long**, sprayed across the frame. It
   read as scratches on the lens. The "speed streaks" were still drizzle over green fields.
7. **The gate column was an overlapping orange slinky.** All 30 gates rendered at full strength at
   ~1.2 radii apart; you could not tell which gate was next, and the popped gate scaled to 1.55x
   right in front of the camera.
8. **A real BUG: a giant pale ring floated in the sky over every landing.** `const bp=V.set(...)`
   aliased the scratch vector, so each following `V.set(bp.x,bp.y+n,bp.z)` read the already-modified
   y. The confetti marched up to 27 m and the 22 m shockwave ended up 29 m in the air.
9. **The finale was a pale wash.** The pad beacon was a 26 m-wide, 460 m-tall translucent tube at
   .17 opacity, and the mown clearing was a 76 m pale disc with concentric rings — a spotlight stain.
10. **"OFF THE PAD · 114 m" while hovering directly over the pad.** The chute crosswind (3.4 m/s²)
    over a 5 s fall pushed the predicted touchdown off screen, so the reticle you were told to read
    was not in frame.

## What I changed

- **Camera + character (the big one).** PSC 1.72 → 2.3 and the rig flattened: lookY −10 → −7,
  back 31 → 29. The player now sits just below frame centre with sky above and the fall line below,
  and the HUD centre column is empty. Added a two-layer rim-glow sprite (depthTest off, .2/.1
  opacity — the first attempt at .55 washed him into a white smudge).
- **The warning is now driven by the thing the player controls**: it fires only if BOTH the velocity
  projection AND the aim point are outside the rim, only after a 1.6 s grace, and with a .35 s
  hysteresis so the chip cannot flicker. Moved from top-centre to a compact pulsing chip under the
  score, top-right. Text: "OFF LINE — STEER INTO THE GATE".
- **One float per gate**, merged (`PERFECT +800 ×4`) and thrown 150 px right / 120 px up so it never
  lands on the character.
- **Crows scaled to .42 with a red hazard ring**; lens guard 30 → 62 m. **Storms scaled to .62**,
  lightened to cloud grey, given the same hazard ring; lens guard 34 → 95 m. Both now read as
  "threat marker", not as objects.
- **Updrafts rebuilt**: four fat cyan torus rings read exactly like gates. Now six thin ribbon rings
  (r 3.4, tube .1) in a rising spiral — unmistakably lift, not a gate. This was the single biggest
  readability win in SKY RUN.
- **Whirlwind shrunk** (funnel 11x34 → 6.5x22, warn ring 15 → 9.5, halo 30 → 20, ribs re-spaced).
- **Gates**: only the next six exist (`r.mesh.visible=ahead<=5`); pop scale 1.55 → 1.22.
- **Ground**: palette rewritten for VALUE not detail (deep woodland → bright straw → dark ploughed
  soil), every field now gets a hard dark hedgerow plus a light inner edge, crop rows darkened.
  Fog bites: near = 10% of far (was 22%), far = 1050+1.15*y. This is the first round the ground
  stopped reading as one flat green sheet.
- **Litter gone**: hay bales 90 → 16, pushed to 420 m+; near-path cloud puffs pushed from 46-90 m to
  78-148 m out (at 46 m they filled a corner of the frame with a hard-edged pale slab).
- **Pad beacon** 26 m → 9 m wide, opacity .17 → .02-.07 and it now FADES as you approach instead of
  strengthening. Mown clearing 38 → 24 m and matched to the field value.
- **Speed streaks are OFF** (`lLines.visible=false`). Four rounds tried; every version read as rain.
  Speed now sells through the jet flame, trail, FOV kick and vignette.
- **Chute crosswind** 3.4+.55/level → 1.9+.34/level, so the whole finale stays in frame and the
  reticle is always on screen.
- **Balloons**: brighter palette (no purple — it washed to eggplant), 2.1-3.4 m, hung 135-245 m off
  the line instead of 78-168.
- **SKY RUN thinned** (3/3/3/3 hazards → 2/2/2/2) and start invulnerability 1.4 → 2.6 s. The
  autopilot went from CRASHED at 16 s to 33 s / 1160 points.
- **endLevel vector-aliasing bug fixed** with a dedicated scratch vector; stale shockwaves are
  cleared when the cinematic starts.

## Still weak (start the next round here)

- **Levels 1-3 are a pushover and the scoring is silly.** The autopilot threads 16/16 for ~30 k
  points with S rank and never touches a coin ("Coins 0" on every run). Level 1 should teach, not
  hand out 3 stars, and the numbers should not be 30000 when SKY RUN's 3-star target is 7000.
- **No coins were ever collected in any test run.** The jet economy is still unproven; coins sit
  near the line but the autopilot never needs the jet.
- **The gate column still overlaps a little** at the bottom of frame. I cut it from 30 gates to 6
  but the vertical gap is still ~1.2 radii, so consecutive rings touch when seen at a shallow angle.
  Reducing the gate radius is the real fix and I did not dare, because it makes 7-10 harder.
- **Ground close-up is coarse**: at 20-60 m one field texture tile is 1 km, so the landing zone is a
  few enormous flat blocks with 2 m crop stripes. A second, finer ground detail texture near the pad
  would fix it.
- **No music bed at all**, and no tension audio outside the endless countdown. Two rounds running.
- **Whirlwind is still the weakest hazard** — smaller now, but it is a cone with orbiting cubes and
  the suction is invisible until you are inside it. Notes have said this three rounds.
- **No frame-time instrumentation.** I never proved 60 fps with 22 balloons + 11 turbines + bloom.
- **Touch steering is still untested**; `window.__dbg()` is still in the file — keep it.
- **The path dots read as a white corkscrew** over bright ground; the gold→cyan idea is right but
  the dots are too small and too white.
- **Balloon silhouettes still read a bit like fruit** at 150 m, though they are much less loud.

Old rounds, still true: shockwaves are camera-facing rings; stars are ring-% only on normal drops;
gusts only bite inside their visible tube (good); the camera rig must stay a shallow look-down (round
3's fix — do NOT steepen it, round 6 flattened it further and that was correct); the menu backdrop is
a low orbit looking up the column (round 4) and must not go back to looking down; do not re-enable
the speed streaks without a genuinely new idea.
