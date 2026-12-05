# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden RINGS,
thread RIBBON GATES, ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE
windows for x2, fight out of RIP CURRENTS, grab the PEARL — and dodge the CLOSE-OUT, a wall of
whitewater that owns half the face with no line through it.
**15 beaches + 2 bonus modes**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?auto` autoplays,
`?win` results. `window.__S.surge(hi,z)`, `__S.surgeInfo()`, `__surf.dbg()`, `__S.nanScan()`.

## Rounds 1-19 (condensed)
- **R1-R6** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead
  Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework; art direction
  (ripple normals, low side sun, procedural sand); SET WAVES x2; driftwood; Score Attack;
  CLOSE CALLS + FEVER; palette rebuild; LOW BOARD CAM.
- **R7-R10** ocean palette, streaming foam trail, instanced clouds, radial blur; RIBBON GATES,
  DOLPHINS, KELP, TRICK CHAIN; RUN SECTIONS (own multiplier + objective + banner), PRO mode,
  live HUD, results stats.
- **R11-R12** THREE-QUARTER SURF CAM, camera-height fix, the lip always throws, rider
  proportions, spray doubled, wipeout rig; horizon landmasses, sea-glass HUD.
- **R13-R14** RIP CURRENT + PEARL RUSH, beaches 12-13, menu fit to 720 px, debug switches;
  pop column, combo fuse, JUDGE GRADE S-D + coaching line, fail panel, rated level grid.
- **R15-R16** wipeout cam re-rig, splash rescale, HUD hidden behind the verdict, one number format;
  **THE CAMERA WAS THE GAME** — base rig looks DOWN THE LINE, lens height is the face meter,
  carve banks the horizon.
- **R17** ART DIRECTION: three-lobe ocean specular, swell bands + whitecaps, chroma to zero,
  gold rings, rider arms/hair, cloud fresnel, wet basalt rocks.
- **R18** THE CLOSE-OUT as a hazard class (high/low bands, telegraph chip, beach 14, Barrel Jam).
- **R19** made the close-out fair and the aerial a ladder: the wall became a FOAM MASS with a
  front face and a 230-puff bank, a painted DANGER BAND says which half is blocked, a FACE
  PRESSURE METER in the chip, a 34 m READ WINDOW slow-mo, an earned LAST-SECOND CARVE bonus, a
  SKETCHY LANDING tier between "nailed it" and "ate it", and a fail panel that names ONE gap.

## Round 20 — full-playthrough polish; the score economy was broken
Focus: start screen to win/lose to restart, zero console errors, steady frame rate, rough edges.

### The 10 worst problems, found by playing 8+ screenshots end to end
1. **The score economy was completely broken.** Autoplay of beach 2 finished on **31,673** against
   a 7,500 target and a 19,000 3-star bar. The bar hit 100 % inside ten seconds and every beach
   from 1 upwards was a 3-star formality. There was no curve at all.
2. **The root cause was the multiplier stack applied to EVERY payout.** Set x2 · fever x2 ·
   section x1.4 · pearl x3 = **12x**, and the per-second scores used it raw: the tube paid
   `90 * combo(6) * 12 = 6,480 points PER SECOND`, and one CLOSE CALL at combo 6 was ~7,800.
3. **The flow trickle was the second sink.** `(3 + 13*high + 25*swing)` = 41/s base, x1.66 combo,
   x12 mul = **~800/s just for existing on the wave** — more than the whole level target in 10 s.
4. **Shells, pearls and gates floated in the sky.** They are placed at an `fp` on the face with a
   flat Y lift; near the lip the face is nearly vertical, so "up the face" and "up in Y" are the
   same vector and every high pickup hung above the crest against the sky (visible in every shot).
5. **Three payouts on one frame printed on top of each other.** The pop column is `column-reverse`
   with a 5 px gap and the pops float upward 46 px, so a trick + chain + stomp collided into one
   unreadable block ("360 SPIN +1,520" printed through "STOMPED +900").
6. **The wipeout banner leaked an internal token** — `wipeOut('debug')` from the test hook put
   "WIPEOUT / debug" on screen; any empty reason printed a bare "WIPEOUT".
7. **The wave face is still a smooth cyan sheet** (R17/R18/R19 carry-over) — 50-60 % of the frame
   with no readable structure at 20-60 m; the near-field detail dies and there is no sun in frame.
8. **The rider is a red-and-black blob** at chase-cam distance: no elbow, no carve-driven arm pose,
   so the character the brief asked for reads as a sticker.
9. **The close-out reads as a white puff column with a hard vertical seam** where it meets the face
   (R19 carry-over) — no shading gradient across the mass.
10. **Frame rate is still assumed, never measured** — there is no fps readout and no way to tell
    whether the surge puffs, the trail ribbon and the bloom pass hold 60.

### What I changed
- **Score economy rebuilt.** `smul() = min(G.mul,5)` for PER-SECOND payouts and
  `emul() = 1 + (min(G.mul,12)-1)*0.22` for one-off EVENTS; flow trickle 41/s -> 14/s, tube
  90/s -> 26/s, close call `90+4*spd` -> `50+1.5*spd`, trick points x0.8, pearl `900*mul` ->
  `900*min(mul,4)`. Targets re-measured in one pass (`goals.score *= 1.5`, `star3 *= 2.15`).
  Beach 2 autoplay went 31,673 -> ~15,000.
- **Pickups sit on the water** (fp clamped, lift falloff), **pop column re-flowed** (newest on
  top, 13 px gap, max 4), **wipeout reason sanitised**.

### Still weak after R20 (carried into R21)
Smooth cyan face, blob rider, no close-out shading gradient, unmeasured frame rate, autoplay-tuned
score curve, duplicate `barrels:[z,z]`, reskinned bonus modes, soft lip curl, no medals.

## Round 21 (this round) — bugs, camera and game feel
Focus: the first ten seconds must feel responsive and clean. 20 screenshots, live camera sweep,
object-hiding probes. Zero console errors on every run; **62 fps measured**.

### The 10 worst problems, found by looking at the PNGs
1. **The camera put the rider at 45 px** in a frame whose left half was empty offshore sea.
2. **The lip was a giant smooth white plastic pipe** across half the screen in the first second.
3. **The whole right half of the frame was one smooth turquoise sheet** (four rounds carried).
4. **Thin white "scribbles"** scattered over the water — sun-sparkle spikes firing in single
   pixels, then bloomed and radially smeared into little commas with pink fringes.
5. **FEVER was at 69 % and combo x6 five seconds into beach 1** — the opening had nothing to
   build to and the jackpot stack was running before the first objective.
6. **Score pops printed at 26 % across** — a quarter of the way into empty sea, far from the
   rider who earned them, and identical `+400` lines stacked on top of each other.
7. **Payouts still ran away**: 3,216 at 7.8 s against a 9,800 target, one PEARL worth 3,600.
8. **The aerial "LAND IT" bar and the trick readout were low-contrast grey on cyan**, and the
   trick panel wrapped its subtitle onto two lines at the very left edge.
9. **No fps measurement at all** — 20 rounds of "keep 60 fps" with nothing to check it against.
10. **The wave's white edge, the curl and the face were all the same value**, so nothing in the
    frame had a silhouette.

### What I changed
- **CAMERA RE-RIG (problem 1).** Swept the rig live with `__surf.cam()` and kept the winner:
  6.4 m back / 2.8 m up / 24 m ahead / lookX -5.6 / lookY -1.0 / fov 66 — close, low, pitched
  slightly down. The rider went 45 px -> ~115 px, the horizon dropped to the top third and the
  wave now towers beside him. The face-pressure modifiers that were tuned for a rig twice as far
  back are scaled to 45 %, the lens lerp is faster (6 -> 9/s) and the carve bank is now driven by
  the KEY as well as the face velocity, so the horizon tips on the press, not a third of a second
  later. Aerial / tube / wipeout rigs were left alone (they override the base completely).
- **THE CURL IS THIN NOW (problem 2).** Radius 3.0 m -> 1.85 m, alpha capped at 0.92, hard fade
  from 5 m (was 2.5 m), and the alpha is driven by a FOURTH octave of lace so it breaks into
  plumes with sky and water through it instead of a solid tube. Its colour is now shaded — jade
  at the root, blue in the body, blown white only in the plumes.
- **Aliasing killed (problem 4).** The sun spike went from `pow(ndh,300)*3.6` to
  `pow(ndh,110)*2.1` (a 300 spike fires in isolated pixels), the glitter/spark noise frequencies
  were halved and their amplitudes cut by ~60 %, the near-field "fleck" runners lost half their
  contrast, and the ripple-normal amplitude came down 4.2/3.2 -> 3.0/2.2. The water still glints;
  the confetti is gone.
- **FEVER and COMBO reined in (problems 5, 7).** One `FEVER_SCALE = 0.5` inside `addFever` (all
  13 call sites) and `COMBO_MAX = 5`. Beach 1 now opens at 6-18 % fever and combo x3-x4 at five
  seconds; the meter is a mid-run reward again.
- **Pops moved onto the rider (problem 6).** Anchor 26 %/48 % -> 47 %/44 %.
- **Wave face given grain (problem 3, partial).** The thru-glow (a pure function of vFace, the
  thing that flattens the face) was cut, striation depth went 26 % -> 40 % and 16 % -> 30 %, and
  two new mottling octaves plus a "back of the wave" churn block were added after it.

### Verified with shot.mjs (zero console errors on every run)
Menu; first second of the ride; carve + pump; aerial, LAND IT and landing; the new rig at five
different values; object-hiding probes (trail / points / sprites / lip / ocean) to hunt the
squiggles; forced wipeout and recovery; win panel; a 70 s autoplay run to 12,900 points.

### Still weak — start the next round here (be honest)
- **The right half of the frame is STILL a smooth turquoise sheet.** This is round five of the
  same complaint. I proved it is the ocean mesh (uMid/uShallow tint turned it), I proved it is
  NOT the lip, the trail, the particles or the sprites, but every mottling term I added barely
  moved it. NEXT ROUND: render a debug view that COLOUR-CODES vFace per pixel, find out which
  vW.x band that region actually is, and only then write the term. Do not guess again.
- **The beach is only ever visible in a LULL** (verified on beach 4: palms, parasols, huts and
  lighthouses all read beautifully). In a set the crest hides the whole shore side, so the
  tropical half of the brief is missing from most of every ride. Either flatten the crest a
  little in high sets or swing the rig outboard when the wave is big.
- **The rider is still a red blob** at chase distance. Camera fixes made him 2.5x bigger, but he
  still has no elbow, no readable hand pose and a board that reads as a yellow banana.
- **The LAND IT bar and the trick panel are still low contrast** and the trick subtitle still
  wraps at the left edge (problems 8, not fixed — ran out of time).
- **The score curve is still tuned on autoplay.** Autoplay ends beach 1 at 12,900 (target 9,800)
  but lands zero tricks; a human will land far more. Re-measure by hand.
- **The lip curl still has no hard overhanging silhouette** against the sky (R18 carry-over).
- **Barrel Jam and Score Attack are still reskinned levels**; **no per-beach medals**; the
  **duplicate `barrels:[z,z]` spawn** is still there.
