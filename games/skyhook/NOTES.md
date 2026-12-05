# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES, collapse VOID WELLS, skate the ICE RUNWAYS for
score, and survive skies that change the RULES. WASD move, SPACE jump, Q/E turn camera, P pause.
**15 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.
Test hashes: `#all` unlocks every sky, `#lose` drops the clock so the fail panel can be shot.

## Round history (compressed)
- **R0-R5**: 6 levels -> pendulum rope -> star saves / level select / skins -> art pass -> pads,
  wisps, updrafts, drifting isles, ENDLESS mode; camera rewrite, score/flow, web-audio music,
  landing prediction, the correct PERFECT rule (bottom of the swing).
- **R6-R8**: generated 9-14-isle S-curved courses; sky shader + shader sun; SKY GATES, STORM MINES.
- **R9-R10**: perf (~800 -> ~60 draw calls), SKY FLOW meter, gate pillars + edge arrow, mine
  telegraph, 3 named challenges per sky; far-isle "mesa" rewrite, glow tune-down, HUD declutter.
- **R11**: the hooked-camera rewrite, the crumble NaN, the sky-rescue reel-in, the establishing
  shot, the clock retune, HUD layout.
- **R12**: art direction — sky shader rewrite, lighting contrast, player ink outline, grade pass.
- **R13**: VOID WELLS, ICE SHELVES, the first four RULE MUTATORS (gale / short rope / heavy /
  no glide), 3 new skies, endless rule escalation, shock rings and cloud sea tuned down.
- **R14**: cloud deck rewrite, THE SKY LINE (route drawn ring to ring), wells as puzzle+goal+
  sound, ICE RUNWAYS + SKATE, 3 more mutators (7 of 15 skies change a rule), the clock bites.
- **R15**: the beacon beam and the gate curtain stopped being white walls, the cloud sea became a
  floor, the light rig lost 30 %, the SKY LINE became a bead route, courses +30 % longer, the
  clock budget tightened, the HUD and the start screen were rebuilt, the sky select fits 720.

## R16 — CAMERA, CONTROLS AND THE FIRST TEN SECONDS
### The 10 worst things I saw (shot.mjs: start, select, sky 1 launch, manual hook, auto run,
### sky 13 VOID GARDEN, endless, WIN panel, LOSE panel)
1. **A CLICK IN THE MIDDLE OF THE SCREEN DID NOTHING.** The hook only took a ring under the
   crosshair's aim circle; anywhere else was a dry click. At level start the only in-range ring
   sits 20 m away near the TOP of the frame, so most first clicks were dead. The first ten
   seconds — the ones that decide whether someone keeps playing — were mostly "nothing happened".
2. **THE CHAIN SYSTEM HAS BEEN DEAD SINCE ROUND 4.** `latch()` set `S.combo=0` on every hook and
   the chain only grows on a PERFECT release, so the combo was mathematically capped at 1:
   "PERFECT x7" could never print, the CHAIN chip could never pass x1, and chain scoring did not
   exist. This also meant the 3rd star was free.
3. **THE WORLD READ TINY AND THE FRAME WAS 70 % EMPTY.** A 3.4 m ring 25 m away, 4-5 m isles, a
   56° lens at 7.8 m: the player was ~35 px and the course a thin diagonal of specks.
4. **THE FRAME WAS PITCHED WRONG.** The look point was a fixed +1.4 m (always level) while every
   course climbs, so rings parked under the timer chip and the bottom third was the isle you had
   already left. The camera also chased the instantaneous velocity, so it whipped on every arc.
5. **THE RETICLE WAS INVISIBLE ON A RING.** Gold corner brackets sitting exactly on the gold
   torus = the act of aiming destroyed the one cue that told you which ring you had.
6. **THE CAPE WAS A FLAT RED BOARD** stapled behind the character's head (a 0.72x0.95 plane, no
   taper, no sweep) — the ugliest thing on the player at every camera angle.
7. **TWO PILLS AT THE BOTTOM SAYING THE SAME THING**, stacked on top of the character: the level
   tip ("Hold the mouse button to hook a gold ring") under the prompt ("HOLD TO HOOK").
8. **THE CLOUD DECK WAS EITHER MUDDY GREY OR (after my first attempt) A BLACK HOLE** — near-white
   behind the isles at first, and a hard straight horizon edge across the whole width.
9. **THE TIMER/PAR CHIPS SAT ON TOP OF THE RINGS** you were aiming at, with no way out.
10. **AN UPDRAFT COLUMN THE CAMERA WAS STANDING INSIDE WAS AN OPAQUE WHITE WALL** (sky 13) — the
    beacon-beam bug class, still unfixed — plus 320 px cream shock bullseyes over the player on
    every release and an 8° camera roll that made the horizon look broken.

### R16 — what I changed
- **NO DEAD CLICKS.** `fallbackRing()` + `focusTarget()`: if the crosshair is on nothing, the
  hook takes the best in-range ring DOWN-COURSE. The crosshair still chooses when several rings
  are close, but a click is never wasted. A click at screen centre now swings you 20 m.
- **THE GHOST RETICLE.** When the crosshair is not on a ring, a 40 % ghost bracket shows the ring
  a click WOULD take — the forgiveness is visible before you press.
- **THE CHAIN IS ALIVE.** `latch()` no longer zeroes the combo; only a bad release, a hit or a
  fall breaks it. Scores were rescaled (chain multiplier capped at x8) because x70 chains put a
  20 s sky at half a million points.
- **ONE `focusTarget()`** now feeds the camera yaw, the pitch and the HUD fade. The camera chases
  the objective instead of the velocity, the look point lifts with the climb (11 % of the height
  gap, clamped), the lens is 54° and the camera 7.8 m out at 2.3 m — the player is ~2x the size
  and the next ring sits in the middle third instead of under the clock.
- **SCALE.** Ring torus 1.7 -> 2.05 m with the bolts and swirl scaled with it, isle radii +28 %
  (launch plate 4.2 -> 5.0, runway 8.5 -> 10.5), orbs +30 % with a 3.3 m magnet.
- **RETICLE SIZED TO THE RING.** The bracket box is computed from the torus radius and the
  distance, so it frames the hole, and it carries a hard black drop-shadow so it reads on gold.
- **CAPE** rebuilt as a tapered, swept cloth strip (0.40 x 0.82, 3x6 segments) hanging from the
  shoulders in a dark crimson; the wave shader retargeted to the new geometry.
- **HUD AIM CORRIDOR**: the centre chips fade to 20 % when the objective projects behind them.
- **ONE BOTTOM PILL**: the tip owns the strip for 6.5 s, then fades and the prompt takes over.
- **CLOUD DECK**: lit tops cut to ~60 %, gaps deeper, warm-tinted, and the horizon blend is
  `smoothstep(0.020,-0.070,y)` instead of a 12 m instant step — no more straight edge.
- **UPDRAFTS FADE INSIDE 26 M** of the lens (view-depth term in the shader): a landmark again.
- **ESTABLISHING SHOT** is 1.0 s (was 1.5) and eases from behind-above the launch isle into the
  play framing; camera roll halved; shock rings capped at 0.62 m of growth at 0.26 alpha; the
  MENU vista moved up and back (26 m / 50 m out) so the start screen sits on the sunset instead
  of on the dark underside of the launch isle, and its overlay is lighter.
- **3rd CHALLENGE IS NOW SKILL**: non-gate/non-well skies ask for a PERFECT CHAIN x5 instead of
  "no falls", so 3 stars is a goal instead of the default outcome.

## Verified with shot.mjs (zero console errors in every run)
Start · sky select (#all) · sky 1 launch + manual centre-click hook + mid-swing + WIN + 3 stars ·
auto run of sky 1 (chain x80, 113 k) · sky 13 VOID GARDEN (updrafts, wells, gates, HEAVY) ·
ENDLESS smoke test · LOSE panel (#lose).

## Still weak (honest — R17 starts here)
- **THE COMPOSITION STILL DRIFTS.** The S-curve puts the course in the left third on some swings
  and the right third on others; the camera looks along the bearing to the next ring, which is
  correct but leaves a big empty half-frame. A look-ahead that biases toward the middle of the
  next three rings (not just the nearest) would centre the route.
- **THE LEVEL IS STILL ~20 s FOR A GOOD PLAYER** (13-25 s for the bot). Par 32-46 s is never a
  threat for anyone who chains. Real lengthening needs longer gaps or a checkpoint-per-idea
  structure, not more isles of the same.
- **THE BOT STILL NEVER TOUCHES A WELL, A RUNWAY OR AN ICE ISLE**, so the R13/R14 content is
  unproven. The autopilot should be taught to dive through wells and skate runways.
- **NO TOUCH CONTROLS** and no gamepad; the hook is mouse-only (the fallback helps a lot, but a
  phone still cannot aim).
- **THE GATE CURTAIN STILL READS AS A GLASS PANEL** with a hard rectangular border — it is the
  last UI-looking object in the world.
- **SOUND IS STILL THIN**: no skate sound, no GALE wind that reacts to the mutator, no
  well/gate combo stinger, and the chain has no rising pitch as it climbs.
- **THE SKY LINE BEADS ARE DIM** at 40 m+ and the route behind the player is at 12 % rather than
  gone, so a long chain leaves a trail of beads over the whole frame.
- **FALL RESCUE IS SILENT**: the -2/-3/-6 s penalties pop a float text but there is no
  "you lost 6 seconds" beat on the clock chip itself.
