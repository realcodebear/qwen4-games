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

## Round 20 (this round) — full-playthrough polish, and the score economy was broken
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
- **Score economy rebuilt (problems 1-3).** Two new payout curves next to `G.mul`:
  `smul() = min(G.mul, 5)` for everything that pays PER SECOND, and
  `emul() = 1 + (min(G.mul,12)-1)*0.22` (max x3.4) for one-off EVENTS, so the jackpot stack still
  feels huge but cannot run away. Then the rates: flow trickle 41/s -> **14/s**, tube 90/s ->
  **26/s** with combo capped at 3, tube-hold exit bonus `360+190t` -> `240+70t`, CLOSE CALL
  `90+4*spd` -> `50+1.5*spd`, trick points x0.8, chain 260 -> 150, stomp `180+90h` -> `120+60h`,
  section bonus `1100*mul` -> `650*min(mul,3)`, pearl `900*mul` -> `900*min(mul,4)`.
  Measured after: a full autoplay run of beach 2 finishes on **~15,000** (was 31,673).
- **Targets and 3-star bars re-measured, not re-guessed** (problem 1). One normalisation pass over
  `LEVELS` right after the table: `goals.score *= 1.5`, `star3 *= 2.15`. Beach 2 is now target
  11,250 / 3-star 40,850 — a clean autoplay run gets 2 stars and 3 stars is a real chase.
- **Pickups sit on the water (problem 4).** Shell run fp clamped to 0.84 and lift scaled by
  `(1 - 0.75 fp^2)`; pearl to 0.84 with the same falloff; gates to 0.88 with `(1 - 0.55 fp)`.
- **Pop column re-flowed (problem 5).** Newest pop is appended on top (was inserted at the bottom,
  where it collided with the pops below), gap 5 px -> 13 px, anchor 46 % -> 48 %, max 4 on screen.
- **Wipeout reason sanitised (problem 6)** — debug/empty reasons render as "you ate the wave".

### Verified with shot.mjs (zero console errors on every run)
Menu; Turtle Cove / Palm Point / Surfer Lane rides; carve + pump + aerial + landing; close-out at
30 m with the telegraph and face-pressure meter; wipeout banner and respawn; win panel
("Clean Set", 2 stars, grade C); fail path; four separate full autoplay runs used to measure the
score curve.

### Still weak — start the next round here (be honest)
- **The wave face is STILL a smooth cyan sheet** (problems 7, carried three rounds now). It is the
  single biggest thing standing between this and a polished look. The shader has all the right
  terms; what is missing is CONTRAST at 20-60 m and a light source in frame.
- **The rider still reads as a blob** (problem 8). Needs an elbow, a carve-driven arm pose and a
  readable board lean at chase-cam distance.
- **The close-out still has no shading gradient** (problem 9).
- **Frame rate is still unmeasured** (problem 10). Add an fps readout to `__surf.dbg()` and check.
- **Score curve is tuned for AUTOPLAY, not for a human.** A first-time player will land far less
  than 15 k on beach 2 and may fail beach 1's target. Play it by hand and re-check beach 1-3.
- **`barrels` sometimes holds two entries at the same z** (`barrels:[20,20]`, `[0,0,5]` in the
  probes) — spawnBarrel appears to fire twice in one frame; harmless but it doubles tube chances.
- **Barrel Jam and Score Attack are still reskinned levels**: no separate scoring rule, no mode HUD.
- **The lip curl is still soft** (R18 carry-over): no hard overhanging silhouette against the sky.
- **No per-beach replay hook** beyond stars and best score — no challenge list or medals to chase
  on a beach you have already 3-starred.
