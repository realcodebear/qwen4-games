# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
thread RIBBON GATES, ride DOLPHINS out of the trough, skim hazards for CLOSE CALLS that fill
FEVER, ride SET WAVE windows for x2.
**11 beaches + an endless Score Attack**, 1-3 stars, boards + wetsuits unlock, PRO mode,
localStorage saves. `#all` unlocks everything, `#auto` autoplays beach 1.

## Rounds 1-8 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets & lulls, fixed the dead Space
  launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2** art direction: ripple normals, form shading, low side sun, procedural sand, softer swell.
- **R3** camera re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; beaches 8-9.
- **R4** CLOSE CALLS + FEVER; wave/curl rebuilt so the camera is never inside it; HUD contrast;
  in-run difficulty ramp; audio bed + event stings.
- **R5** palette + light rebuild, camera rider-relative, solid white lip, bloom tamed, foam churn.
- **R6** LOW BOARD CAM, sets that peel, sky/fog de-washed, water re-textured, night foam glow.
- **R7** ocean palette for contrast, streaming foam trail, waves raised, instanced 3-tone clouds,
  6-tap radial speed blur, menu gear-grid duplication fixed.
- **R8** RIBBON GATES, DOLPHINS, KELP, beaches 8-9, TRICK CHAIN, halo/spray/banner fixes.

## Round 9 (this round) — FUN & DEPTH: the run finally has a shape
### The 10 worst problems in the shot.mjs frames
1. **A run was one flat 2 km of the same thing.** Nothing changed between metre 0 and the beach,
   so there was no rhythm, no memory of a run and no reason to care about metre 900.
2. **No within-run goals.** The only goals were the 3-5 static chips for the whole ride.
3. **No reason to re-ride a cleared beach.** Once a beach had 3 stars there was literally nothing
   left to do on it; the only pull was "unlock the next cell".
4. **The wave was a near-vertical cliff.** faceY = H*fp^2.15 with H up to 18 gives a ~4:1 surface
   slope near the lip, so from ANY camera outboard of the rider the frame was one flat teal wall
   and the tropical beach was never visible during play. This was the top complaint for 3 rounds.
5. **Sets quadrupled the wave** (waveEnv 0.26..1.12): a set turned the frame into a 30 m wall and
   hid everything; a lull made the wave ankle-deep. Neither state was playable-looking.
6. **The offshore horizon was littered with white blobs** — 22 islets each wearing a 1.9x white
   foam torus, which read as rubbish floating in the channel.
7. **Beach 1's first 10 s were empty water** (still true from R8) — the first shell arrived at ~9 s.
8. **Kelp was free to ignore**: it cost speed and nothing else, so a rational player just steered
   around it and it stopped being an obstacle.
9. **The left HUD panel was dead space** — "FEVER — SKIM HAZARDS FOR STYLE" never changed.
10. **The trick readout stayed on screen through a wipeout** ("360° RELEASE - LAND IT" over a
    tumbling rider), and there was no skill ceiling above "land the trick".

### What I changed
- **RUN SECTIONS (the big one).** Every ride is now cut into 4-7 named sections built at reset
  from the level's own content (gates -> THE PEEL, kelp -> THE SHOALS, dolphins -> THE PODS,
  logs -> DRIFTWOOD, plus THE BOWL, THE PACK, OPEN BEACH warm-up and SPRINT FINISH), shuffled but
  always opening and closing the same way. Each section carries its own **score multiplier,
  hazard density, shell rate, wave size, curl and a short bonus objective** ("THREAD 5 GATES").
  Entering one fires a banner + chime and stocks its own collectables; clearing its objective pays
  ~1100 x mul, refills fever, hit-stops, sparkles and counts toward a "sections cleared" stat.
  Score Attack cycles its 14-section list forever.
- **Section readout in the HUD**: "3/5  THE BOWL — RIDE 1 BARRELS 0/1", tick marks on the progress
  bar showing where each section starts, and the water itself visibly swells or drops for it
  (ocean + lip scale.y and the curl uniform now follow the section envelope).
- **Camera rebuilt around the wave.** The rig now backs off and climbs with both face height AND
  swell height, and looks further down the line (side2 -2.6 -> -1.1, ahead 19 -> 24 m). The wave
  now peels away down the line instead of walling in the lens.
- **Swell height rescaled (WH_SCALE 0.62) and waveEnv range cut to 0.58..1.06.** Same wave, but it
  is now a readable wall with a crest you can see over; the beach, huts and palms are in frame for
  most of a ride for the first time.
- **PRO MODE** (menu toggle, unlocks at 6 stars): hazards ramp x1.35-1.5, score x1.7, +1 star for
  finishing. A reason to replay any beach you have already cleared.
- **"PASSING YOUR BEST"** fires mid-run the moment you beat your saved score for that beach, with a
  cheer, pop text and fever.
- **STOMP**: land dead straight (spin/flip err < 0.30, low angular velocity) and fast = bonus,
  combo up, hit-stop, sparkle, ping. A skill ceiling above "just land it".
- **Kelp now bites**: a tangle throws the close-out wall 0.22 up the face immediately, and two
  tangles inside 9 s is a wipeout ("the kelp swallowed your board").
- **Opening content**: two shell arcs are spawned at 64 m and 112 m at reset and the first hazard
  accumulator is pre-loaded, so there is something to do in the first two seconds.
- **Horizon cleaned up**: 12 islets instead of 22, pushed out to 78-400 m, foam torus at 0.30
  alpha and 1.15x instead of 0.8/1.9x.
- **Left HUD panel is live**: it now reads "POINTS x1.4 · the shoals" (the current section
  multiplier) instead of a permanent instruction.
- Menu how-to rewritten to teach sections and the kelp rule; wipeOut() clears the trick HUD;
  results panel gained "stomped landings" and "sections cleared".

### Verified with shot.mjs
Menu, beach 1 opening (shells from frame one), beach 8 (Ribbon Gates) at 4 sample times through
two section changes, Dolphin Run jumped to 860 m (section 4/7 THE PACK), Score Attack at 4 km and
9 km (section cycling), a wipeout mid-air, and the win/results panel. **Zero console errors on
every run.**

### Still weak — start the next round here (be honest)
- **The wave face is still a smooth teal ramp.** It no longer walls in the frame, but up close
  there is still no curl, no thrown lip and no near-field structure in the 5-20 m band under the
  lens. The ocean shader needs a real crest/curl band, not more noise.
- **Section changes are announced but not felt.** The wave-size lerp is slow (0.55/s) and the
  hazard change is invisible until something spawns; there is no "the water changes colour / the
  light shifts" moment. Sections should have a visual signature.
- **PRO mode is thin** — a multiplier and a star. No mutators (fog, no-fever, one-life, giant
  shells), no separate leaderboard row, no visual change while riding.
- **STOMP is undiscoverable**: nothing in the HUD teaches it and there is no combo of it with the
  trick chain yet.
- **Close-call objectives can stall**: THE SHOALS/THE PACK ask for close calls, but if the level
  has few hazards you may never get one. No fallback objective.
- **Dolphins still read as dark silhouettes** against the trough; **threaded gates are gold blobs**
  at distance (both carried over from R8).
- **Cirrus is still nearly invisible.**
- **Audio has no section feedback**: the music bed never changes with the section or the fever
  level, so big moments are visual-only.
- **No between-beach meta**: no run streak, no daily challenge, no unlockable board art per beach.
