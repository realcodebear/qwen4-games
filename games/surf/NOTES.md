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

## Round 9 — FUN & DEPTH: the run got a shape
RUN SECTIONS (4-7 named sections per ride, each with its own multiplier, hazard density, wave
size and a bonus objective, banner + chime + payout on entry and clear), section readout + tick
marks in the progress bar, camera backs off with face height, swell rescaled, PRO mode, "passing
your best", STOMP landings, kelp that bites, opening shell arcs, cleaner horizon, live left HUD
panel. Left the wave face still a smooth ramp and sections still announced rather than felt.

## Round 10 — content density (from the previous NOTES state)
More in-run variety, section envelopes driving the water, trick-chain HUD cleanup, wipeout clears
the trick HUD, results panel stats. Still weak: the wave read as a low ridge from every camera.

## Round 11 (this round) — CAMERA, SCALE AND READ: you can finally SEE the wave
### The 10 worst problems in the shot.mjs frames
1. **"I can't tell I'm on a wave."** Ten rounds of this. The camera looked almost straight DOWN
   THE LINE (look target only 1.2 m outboard of the rider), and the wave runs down the line, so
   it was always seen edge on: a thin white stripe on the horizon plus a flat teal sheet.
2. **The camera's height clamp used the wrong inverse of the face curve.** Every "how high is the
   water at this x?" test used the linear guess (x-LIP_X)/FACE_W instead of inverting
   faceX(fp)=LIP_X+(1-fp)^1.5*W. Outboard of the lip that reads the face ~60% too high, so the
   lens was pushed metres above where it should sit and looked DOWN on the rider. This one wrong
   line was a large part of why every camera revision felt flat.
3. **The wave was too small.** WH_SCALE 0.62 on a 12.8 m level gave a 5-8 m swell — a hill, not
   a wave. Nothing about the camera could fix that.
4. **The face had no near-field structure.** The lower 60% of the frame was a smooth teal
   gradient. The shader's "detail" terms all used fbm thresholds of 0.80-0.97, which a 3-octave
   fbm (mean ~0.48, max ~0.96) essentially never reaches — so every high-frequency term in the
   fragment shader was switched off in practice.
5. **The lip never curled** outside a barrel, so the crest silhouette was a rounded hill.
6. **The rider was a red speck** and the board a banana: 0.30 of rocker over a 2.1 m board plus
   a 0.075 extrude + bevel made a canoe, and at 1:1 the rider was tiny on a big wave.
7. **The spray was invisible.** Particle sizes 0.07-0.19 at 20 m/s: no rooster tail, no speed cue.
8. **The wipeout hid the rider.** The body sank 0.55 m UNDER the surface while the camera clamp
   kept the lens above the water, so you watched an empty wave; the rig also looked 1.6 m above
   a body that was already gone.
9. **Banners were unreadable over the sky** (pale #eafcff on a bright sky) and the 30 px intro
   banner dominated the frame.
10. **Nothing to do in the first second** — the first shell arc still started at 64 m (~3 s).

### What I changed
- **THREE-QUARTER SURF CAM (the big one).** The look target is now yawed hard ACROSS the wave
  (lookX -14.5 m instead of -1.2), so the face fills the frame as a real wall with the crest and
  the beach over it, while the rider still travels up-screen and hazards telegraph in the
  upper-left. Rig numbers live in `window.__cam` (side/h/dist/ahead/lookX/lookY/fov) so they can
  be tuned live with `eval:` — that is how they were found.
- **`faceFpAt(x)`** — the exact inverse of faceX — replaces the linear guess in both camera
  clamps. The lens now sits where it is told to.
- **WH_SCALE 0.62 -> 1.0**: a 12.8 m level is now a 7-14 m wave. Aerials clear the lip, the
  beach shows over the crest in the air, and the face has a real slope under the lens.
- **The lip always throws**: the vertex curl runs at 0.46 x level curl even with no barrel, so
  the crest has an overhanging silhouette at all times.
- **Near-field shader rebuild** with thresholds a real fbm can reach: white flecks streaming
  past the lens, thrown-water streaks down the face, and two broad light/dark bands. The face
  now has motion and structure from 5 m out; measured 60 fps after the change.
- **Board + rider**: rocker 0.30 -> 0.15 with a sharper exponent, thickness 0.075 -> 0.05,
  surfer scaled 1.18. It reads as a surfboard with a person on it.
- **Spray**: particle size roughly doubled, a real rooster tail off the back rail while carving
  and a speed-driven mist line off the tail while pumping.
- **Wipeout**: the rider rides the foam instead of sinking under it, and the rig leans in
  (dist 5.4, lookY 0.3) so you watch the mess instead of an empty wave.
- **HUD**: banner got a dark pill + smaller type, the intro banner no longer dominates, and the
  trick readout no longer shows a dead "0°" for the whole first half of an aerial.
- **Opening**: a shell arc at 26 m so there is something to grab in the first second.

### Verified with shot.mjs (zero console errors on every run)
Menu, beach 1 at 1 s / 3 s / 5 s, carving left and right, an aerial over Palm Point (beach,
palms, lighthouse all in frame), kelp and rock telegraphs, Barrel Bay barrel approach, the
Moonlight Reef night palette, Ribbon Gates, Score Attack, a wipeout and the results panel.

### Still weak — start the next round here (be honest)
- **The bottom-right quarter of the frame is empty water.** The rider sits centre-left of it and
  there is nothing in the near field except flecks. Either tighten the rig or put something
  there (spray sheet, foam decals, a wake ribbon that is actually visible).
- **The wake trail is still invisible.** `updateTrail` writes a ribbon but nothing reads as a
  wake in any shot. It should be a bright, fast-fading foam line behind the board.
- **The beach is only visible in the air and in lulls.** On the ground the crest hides it. The
  cove should curve away down the line so the shore is in frame while you ride.
- **Shells are big flat gold discs** and read as coins/balloons, not shells; they also float a
  metre above the water with no shadow or ripple.
- **The trough side (right of the rider) is a dead flat blue field** with no chop or line-up.
- **Sections still change slowly**: the wave-size lerp is 0.55/s and there is no colour or light
  signature per section.
- **PRO mode is still just a multiplier + a star.**
- **No audio change with sections or fever**; big moments are visual-only.
- **Carving does not move the camera enough**: the world slides past but the rider's line up the
  face reads mostly from the HUD bar, not from the frame.
- **Dolphins, gates and the cirrus are unchanged** from R8/R9 and still read poorly at distance.
