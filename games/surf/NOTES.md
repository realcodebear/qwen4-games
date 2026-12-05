# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Ride the face (A/D carve, W pump, S stall/duck),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
**thread RIBBON GATES**, **ride DOLPHINS out of the trough**, dodge **KELP** (soft hazard),
skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE windows for x2.
**11 beaches + an endless Score Attack**, 1-3 stars, boards + wetsuits unlock, localStorage saves.
`#all` unlocks everything. `#auto` autoplays beach 1.

## Rounds 1-7 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets & lulls, fixed the dead Space
  launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2** art direction: ripple normals, form shading, low side sun, procedural sand, softer swell.
- **R3** camera re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; beaches 8-9.
- **R4** CLOSE CALLS + FEVER. Wave/curl rebuilt so the camera is never inside it. Shells rebuilt.
  HUD contrast. In-run difficulty ramp. Audio bed + event stings.
- **R5** palette + light rebuild, camera made rider-relative, solid white lip, bloom tamed,
  foam churn, offshore whitewater, saturated sky, HUD overlap fixed.
- **R6** LOW BOARD CAM, sets that peel 0.26→1.12, sky + fog de-washed, water re-textured,
  crest spray x4, bigger aerials, near-lens cull, night foam glow, menu/results layout fixes.
- **R7** art pass: ocean palette for real contrast, the broken 34-sample wake ribbon rebuilt as a
  streaming 12 m foam trail, waves raised ~35%, camera tightened, clouds rewritten as an instanced
  3-tone shader, cirrus added, spray feathered + lens fade, camera-relative near-lens cull,
  contact shadow, 6-tap radial speed blur, menu gear-grid duplication fixed.

## Round 8 (this round) — NEW CONTENT: gates, dolphins, kelp, 2 new beaches, trick chains
### The 10 worst problems I saw in shot.mjs frames
1. **Content was thin and homogeneous.** 9 beaches were the same 5 hazard types with different
   numbers; after Driftwood Run (R3) nothing new existed. Levels differed only by `wave`/`baseSpeed`.
2. **No reason to go low on the face.** The optimal line was always "sit at fp 0.7"; the trough was
   dead space with nothing to reward it.
3. **Only one positive interaction in the whole game** (shells). Everything else punished you, so
   the risk/reward curve was one-dimensional.
4. **No consequence variety.** Every hazard was a wipeout, so mistakes all felt identical.
5. **Trick system had no chaining.** Land two airs back to back and you got the same as one; the
   air was an island in the loop.
6. **Hazard halos were huge additive smudges.** The rock halo was a 9 m sprite at 0.85 alpha — in
   frame it was a warm blurry blob in the corner, and the log halo the same.
7. **Lip spray filled the sky with white dots.** `lipSpray()` fired 4 particles every frame
   (~240/s, 1.4 s life) so the sky was littered with 12 px white discs = dust motes, not sea spray.
8. **Objective chips overflowed.** Adding a 4th/5th goal wrapped "TRICKS 0 / 5" onto two lines and
   broke the panel.
9. **The start banner was 40 px and wrapped over the sky**, hiding the wave for the first seconds.
10. **The menu how-to never mentioned anything past beach 3**, so the new content was invisible.

### What I added (all old content untouched and still working)
- **RIBBON GATES** (new object type + mechanic). Turquoise rings standing on the face, spawned in
  slalom runs of 3-4 that zig-zag up and down the wall. Thread one and the ring turns gold, you get
  `170 + 90*streak` points and +11 fever; miss one and it goes grey and the streak resets.
  3+ in a row fires a "LINE x3" banner. New `gates` level field, new HUD chip, new warn line
  (cyan panel, with the carve direction), 14-object pool.
- **DOLPHINS** (new friendly creature + mechanic). A pod breaches out of the trough on a 3.4-4.6 s
  cycle so they are always visible: a parabolic leap, nose-up out, tail-first in, with a splash,
  lip mist and a foam ring pulsing on the water while they wait. Hit one **in the air** = DOLPHIN HIT
  (+700, +30 fever, combo up). Hit one **on the water** = DOLPHIN LAUNCH — a free aerial (+240).
  This is the first thing in the game that makes you *want* to drop down the face.
- **KELP** (new soft hazard). Dark frond beds drifting across the face. Hitting one does NOT wipe
  you out: it tangles the board — speed x0.62 then x0.72 for 1.6 s, carve authority 1→0.35, combo
  and fever knocked back, green debris streaming off the board. A new *kind* of mistake.
- **Two new beaches**: **Ribbon Gates** (8, gate-heavy slalom, gates goal 18) and **Dolphin Run**
  (9, kelp + dolphin pods, 3 dolphin-hit goal). Both wired into unlocks, the level grid, goals,
  stars and the results panel. Moonlight Reef and Score Attack also gained kelp/dolphins/gates, so
  the endless mode ramps into the new content too. 11 beaches + endless.
- **TRICK CHAIN**: landing a second trick inside 7.5 s of the first pays `260 x chain` and fires a
  banner; `best chain` is a new results stat.
- Results panel gained **gates** and **best chain** stats; `goalsMet` now also requires the gate and
  dolphin goals on the beaches that have them.

### Fixed
- Rock/log halos cut to 5 m at ~0.35 alpha (no more warm smudge in the corner of the frame).
- `lipSpray` throttled to 2 particles every 3rd frame with shorter lives; max point size 74→52 px.
- Objective row is now `nowrap` with smaller chips — 5 goals fit on one line.
- Banner headline 40→30 px with a max-width, so the start-of-run goals no longer blank the sky.
- Menu how-to rewritten to teach gates / dolphins / kelp.

### Verified with shot.mjs
Menu with and without `#all` (12 cells), 20 s of autoplay on Ribbon Gates (gates threading, gold
rings, 5/18 chip), dolphin pods breaching in the trough, kelp beds, a wipeout run to the results
panel, a win panel, and a scripted carve+air input run. **Zero console errors on every run.**

### Still weak — start the next round here (be honest)
- **The wave still does not read as a wave while you ride it.** From the chase cam the face is one
  smooth teal ramp with a faint white smear at the crest; there is no curl, no thrown lip and no
  structure in the 5-25 m band under the lens. This is still the single biggest visual weakness and
  it needs an ocean-shader rebuild (near-field swell lumps, a real crest band, glitter path).
- **Dolphins are dark silhouettes** against dark trough water; they read as sharks until they are
  close. They need a lighter body, a white belly stripe facing camera, or a sun-glint.
- **Threaded gates turn into gold blobs** — the ring itself is thin, so at distance the halo dominates.
- **Aerial cam still loses the wave**: from up high the wave is a narrow ribbon and the beach is a
  flat sheet, so tricks feel disconnected from the water.
- **Kelp is easy to ignore** — it costs speed but never threatens a wipeout, so a rational player
  just steers around it and forgets it exists.
- **The menu backdrop is half open water** with props floating oddly on the right; the attract cam
  should orbit the rider with the wave and the beach both in frame.
- **Gates/dolphins have no 3D telegraph on the water** (only the HUD text tells you they are coming).
- **Beach 1's first 10 s are still empty** of hazards and shells.
- **Score targets still come from one autoplay run**; a good player clears beach 1 with 3 stars too
  easily, and dolphin/gate goals were never play-tested by hand.
- **Cirrus is still nearly invisible**; commit or drop it.
