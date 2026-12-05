# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating islands to the golden beacon before the countdown dies; grab orbs,
build PERFECT chains and beat par for 3 stars. WASD move, SPACE jump, Q/E turn camera,
P pause, M music. **10 skies** (each with its own palette) + an **ENDLESS "SKY RUN"**.

## Round history (compressed)
- **R0–R2**: 6 levels → pendulum rope → star saves / level select → art direction pass
  (key light, bloom + ACES, rebuilt islands, shrine beacon, cable rope).
- **R3**: content — launch pads, storm wisps, updrafts, drifting isles, ENDLESS mode.
- **R4**: 10 sky palettes, camera rewrite, score/flow systems, web-audio music, wisp ZAP.
- **R5**: playthrough-polish — the swing actually swings, sky/palette rewrite, landing
  prediction, correct PERFECT rule (bottom of the swing), rope visible, meta (suits/stars).
- **R6 (this round)**: **LOOK + LEVELS + CAMERA/FELT round.** The game stopped being a black
  void with a light leak, the courses stopped being 6-second straight lines, and the camera
  stopped whipping around on every swing.

## R6 — the 10 worst things I saw (playing it with shot.mjs, 12+ screenshots)
1. **The world was a black void.** Every sky rendered as near-black indigo with a peach
   light-leak in the corner. Fog was `0x2b1a42`-ish and the sky uniforms were deliberately
   ~0.01 linear, so there was no atmosphere at all — just darkness with a glow.
2. **The sun was a 100 px blown-white blob** with a huge additive halo, parked top-left in
   every single frame, and it BLOOMED (threshold 0.72) so it smeared peach haze over the
   entire lower half of the screen. It also sat in the play area competing with the rings.
3. **Levels were 6 seconds long.** Sky 1 is 5 isles / 120 m; the test autopilot beat it in
   6.0 s (par was 45 s). No challenge, no curve, no reason to replay.
4. **The course was a straight column down the middle-right.** 5 isles at x≈0 meant the left
   50 % of every frame was empty sky and the whole run was one straight line.
5. **Distant scenery was a forest of flat dark triangles.** The "far isles" were cylinders
   tapering to a point, so from any angle they read as broken floating cones, not islands.
6. **The camera whipped round twice per swing.** `camYaw` chased the instantaneous velocity
   and on a pendulum that direction reverses constantly — disorienting and you lost the rings.
7. **The player was a 20 px speck** in a frame that was 70 % empty. No sense of speed, no
   sense of height, nothing to read.
8. **Orbs were impossible to collect.** Placed off the actual flight path — the autopilot
   finished levels at **0/3 and 0/6**, so the "collect every orb" star was unreachable.
9. **Camera roll / weight**: nothing banked, nothing leaned. Fast motion had no weight.
10. **The lose panel said nothing useful** ("orbs 0/6 · score 0") — no progress, no distance
    left, nothing to make you press RETRY.

## R6 — what I changed
- **ATMOSPHERE REWRITE.** New sky shader: bright warm wedge on the sun azimuth, cool violet
  elsewhere, a *narrow* bright hairline at y=0 that falls away fast below (the old flat peach
  wash across the bottom is gone), soft stratus bands, dither to kill banding. Fog is now
  derived from the sky's own horizon colour (`near 110 / far 820`) instead of near-black.
  Hemisphere + ambient + fill rebalanced, exposure 1.18 → 1.04, island rock deepened (`ra*0.46`)
  so the isles read as solid silhouettes with lit tops instead of pale paper.
- **BLOOM FIXED**: threshold 0.72 → **0.95** (only rings/orbs/gem/trails bloom now), strength
  raised to compensate. Sun sprite 19→9, halo 96@.075 → 52@.05, sun moved to (-0.92, 0.10, -0.62)
  so it frames the course instead of sitting in it.
- **COURSE GENERATOR (`genCourse` + `CCFG`)**. Every sky is now generated along an **S-curved
  path** (sine x-amplitude 5→15, per-level rise/descent) with **7→12 isles**, one ring and one
  orb per gap, and a real difficulty curve — each sky adds one new idea on the last:
  1 first swing · 2 climb · 3 descent + drifting rings · 4 wind · 5 crumble · 6 gauntlet ·
  7 launch pads · 8 drifting isles · 9 wisps + updrafts · 10 everything.
  Levels are now 120→300 m, par 41→69 s, limit ≈ par×1.55. Sky 1 is a 7-isle course (was 5).
- **ORB MAGNET**: orbs fly to you within 16 m and the pickup radius is 2.7. The autopilot now
  finishes sky 1 at **6/6** and sky 5 at 5/8 — the third star is reachable.
- **CAMERA**: yaw now holds its heading while hooked (3.0 → 0.55 blend) so a swing reads as one
  clean motion; distance 11.0 → 8.4 and height 4.6 → 3.4 so the player and the isle you are
  leaving actually fill the frame; **new camera bank** (`camRoll`) into the swing/strafe.
- **VFX**: pooled expanding **shockwave rings** (latch, PERFECT ×2, hard landing), a harder
  landing (bigger dust burst, dust ring, shake scaled to impact), squash 0.65 → 0.5 on hard hits.
- **DISTANT SCENERY rebuilt**: blunt islands (wide lit cap + lip + stubby body + short root),
  11 of them, pushed below and behind the course and scaled 20–46, flat-shaded and fog-tinted.
- **Lose panel** now reports **% of the crossing**, best chain and metres left to the beacon.
- **Menu camera** raised and pulled back (y 11.5→17, look-at y 2→7) so the menus show the
  isle chain against the sunset instead of the dark underside of one rock.
- **Palette fix**: OLIVE ASH (sky 5) was a muddy grey-brown smear; retuned to a warm orange dusk.

## Verified with shot.mjs (zero console errors in every run)
Start card, level select + suits, sky 1 start / hooked / swinging / PERFECT, orb collection,
sky 5 crumbleway, sky 7 pads, sky 10 (12 isles, 256 m), endless, win panel, lose panel.

## Still weak (honest — R7 starts here)
- **The flight band is high.** Players (and the bot) cruise ~15 m above the isles, so the
  isles you are crossing sit at the bottom of the frame and the ground-plane reads far away.
  A lower ring line + a stronger soft ceiling would put the action in the middle of the frame.
- **Distant isles still read as cones** at some camera angles. They are better but they are
  not *scenery* yet — no trees, no silhouette variety, no near-field parallax objects.
- **The left half of the frame is still empty** on many skies. The S-curve helps but the
  camera still frames the course from one side only; a course that banks left/right in view
  (or scenery placed on both sides at mid distance) is the next win.
- **Par times are still estimates** — the bot crosses sky 1 in ~11 s against a 41 s par, so
  the 3rd star is probably too easy for a good player and too hard for a beginner.
- **No touch controls**, and aim assist is mouse-only.
- **The ZAP counterplay is still undiscoverable** — nothing in the HUD teaches it.
- **Sound is unchanged since R4** and sits oddly under the faster swing rhythm; there is no
  audio feedback at all for the shockwave/landing punch I added this round.
- **Suits are still a hue shift**, not designed silhouettes.
- **No endless difficulty selection**; endless milestones are the only reward there.
