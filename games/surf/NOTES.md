# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Ride the face (A/D carve up & down, W pump,
S stall/duck), launch off the lip with Space for spins/flips/grabs, duck into barrels,
collect golden shells for combo. **9 beaches + an endless Score Attack mode**, 1-3 stars,
boards + wetsuits unlock. `#all` unlocks everything. Sets & lulls vary the wave down the line.

## Round 1 — bugs, camera, game feel
Killed the dead attract-mode bug, rebuilt the chase rig, gave the wave a real lip + sets
and lulls, re-based scoring, fixed the dead Space launch, spins count in 180s, hazards,
shells magnetised, bigger wipeout, HUD reworked.

## Round 2 — art direction: lighting, water, materials, HUD
Re-lit and re-textured the water (ripple normals, form shading, cast shadow, striations),
moved the sun to a low side key, sky/fog/exposure/saturation up, rebuilt the lip curl,
procedural sand texture, tighter camera, translucent menu, trick HUD fix, softened far swell.

## Round 3 (this round) — camera that shows the world + real new content
### The 10 worst problems I saw in shot.mjs frames
1. **The tropical set was invisible during play.** The wave wall (9-16 m) sat between the
   camera and the beach, so 50% of every frame was flat open sea and 25% empty sky. Palms,
   huts, parasols, lighthouse and cliffs only appeared during an aerial.
2. **The camera floated absurdly above the rider on big waves** (levels 5-7 + sets), pushing
   him into the bottom 15% of the frame, half cut off.
3. **Nothing new after beach 1.** 7 levels were reskins: same 4 static hazards, same goals.
4. **Hazards had zero telegraph.** Rocks/jellies/log-sized things are 1-2 px until they hit you.
5. **No rhythm.** The ride was a flat 60-90 s of identical scoring; nothing to build to.
6. **The wake trail rendered as a hard-edged opaque white quad** right under the board.
7. **Shell halos blew out** to giant yellow donuts as they approached the camera.
8. **The menu grid was 7 identical cream cells**; no sense of a bonus mode or escalation.
9. **The night/dusk idea was unused** — every beach was the same midday palette.
10. **Score Attack / long-run play did not exist** — no "one more try" mode, no global best.

### What I changed
- **Camera rewritten around "ride just above the lip"** (the big one). The rig now targets
  `crestY + 1.45`, clamped to `py + 5.6` so monster sets can't throw the rider off screen,
  with the look point pulled inboard (`side2 -2.2`) and pitched lower (`up 0.45`). Result:
  you look **down the face and over the lip** — the whole tropical set (palms, huts, parasols,
  lighthouse, cliffs, beach shadows) is in frame the entire ride, and the wave reads as a
  ribbon of water instead of a wall. Tube/aerial/wipeout rigs unchanged in spirit.
- **NEW MECHANIC — SET WAVES.** Every 22-38 s a set rolls through for 19 s: the whole wave
  scales up 22% (ocean + lip `scale.y`), an orange pulsing **SET WAVE x2** chip counts down
  with a draining bar, and **every point source doubles** (flow, tricks, tubes, shells).
  Banner + cheer + flash + shake on arrival. It is now a rhythm you play around, not a flat ride.
- **NEW HAZARD — DRIFTWOOD LOGS.** A 6.4 m rolling log with bark bands, branch stubs, a wake
  halo and a spin; it **drifts across the face** (`driftFp`), so unlike every old hazard it
  moves in the direction you have to dodge. Elliptical hit box, wood-chip burst on impact.
- **NEW MODE — SCORE ATTACK (endless).** No finish line: one endless wave, 3 wipeouts,
  escalating hazards, all 5 hazard types live from the start, stars from score
  (6k / 13k / 24k), best score in localStorage, own panel copy ("Legend of the Reef").
  Unlocks at 4 total stars; orange grid cell marked BONUS MODE.
- **TWO NEW BEACHES.** 8 *Driftwood Run* (logs as the headline hazard) and
  9 *Moonlight Reef* — a real **night level**: indigo sky, cool moonlight key, dimmer hemi,
  tighter fog, cool grade, glowing turquoise water. Looks completely different from beach 1.
- **HAZARD TELEGRAPH.** A bottom-centre warning pill shows the nearest threat within 90 m,
  its distance, and which way to move ("DRIFTWOOD 24 m · CARVE UP ▲" / "YOU ARE IN THE LINE"),
  turning red and blinking inside 26 m.
- Fixes: trail ribbon now fades in at the tail (no hard quad), shell halo shrunk and
  distance-attenuated, save arrays padded for the new levels, endless HUD shows distance
  ridden / shells collected / star pace instead of a distance target.

### Verified with shot.mjs
Menu (10 cells), beach 1/4/7/8/9 rides, set wave, Score Attack run + 3-star end panel,
wipeout + fail panel, `#all`. Zero console errors.

### Still weak — start the next round here (be honest)
- **The wave still has no volume.** From above it is a surface sheet; the lip is a white
  ridge, not a hollow barrel. There is no hood/curtain mesh over the rider in a tube.
- **The lower-left third of the frame is a smooth cyan gradient.** Near-field ripple detail
  still dies out; the face needs higher-frequency chop and a darker, more saturated trough.
- **The rider is still a doll.** He stands bolt upright; no crouch, bent knees or board angle
  that reads at speed, and arms stick straight out. Needs a real pose pass.
- **Beach props look scattered and floaty.** The dark rocks on the sand read as debris,
  parasols/huts have no contact shadows, and the sea stacks are white-ringed blobs.
- **Score targets are still estimated, not measured** by a bot that actually plays the level.
  I have not verified that any beach is winnable at 3 stars.
- **Set waves are visual + a multiplier only.** They should also change the wave shape
  (bigger lip, more barrels) and spawn a reward line of shells.
- **Audio is sparse**: no music bed, no crowd, no carve whoosh on a direction change,
  and the set wave has no audio build-up.
- **Logs and jellies share the same "static blob" read at distance**; the telegraph pill
  helps but the objects themselves need silhouettes that read at 80 m.
- **No difficulty options / no practice mode**, and no per-level leaderboard beyond best score.
