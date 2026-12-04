# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Ride the face (A/D carve up & down, W pump,
S stall/duck), launch off the lip with Space for spins/flips/grabs, duck into barrels,
collect golden shells, **skim hazards for CLOSE CALLS that fill a FEVER meter**, and ride
the **SET WAVE** windows for double points. 9 beaches + an endless Score Attack mode,
1-3 stars, boards + wetsuits unlock, best scores in localStorage. `#all` unlocks everything.

## Rounds 1-3 (summary)
- **R1** killed a dead attract mode, rebuilt the chase rig, added sets & lulls, fixed the
  dead Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2** art direction: re-lit water (ripple normals, form shading, striations), low side
  sun key, procedural sand, tighter camera, softened far swell.
- **R3** camera re-aimed over the lip so the tropical set is in frame; **SET WAVES** (x2
  points, HUD chip + countdown); **driftwood logs** hazard; **Score Attack** endless mode;
  beaches 8-9 incl. a real **night** level; hazard telegraph pill; trail/shell halo fixes.

## Round 4 (this round) — fun & depth: risk/reward, readable HUD, a wave that stops eating the camera
### The 10 worst problems I saw in shot.mjs frames
1. **The lip curl was a white plastic sheet in your face.** On waves 11 m+ the camera ended
   up ~2 m from the curl mesh and the right half of every frame was a smooth white gradient
   with the beach completely hidden. Worst on Moonlight Reef and set waves.
2. **Shells were giant yellow pool floats.** A line of them scaled up to 6 m near the camera
   and read as inflatable rings hovering over the crest, not shells.
3. **The HUD was unreadable.** Cream panels + teal text over a bright sky; the level banner
   ("2600 pts · 2 tricks · 1 tube") was white-on-white for the first 2 s of every run.
4. **No risk/reward.** Optimal play was to sit at fp 0.7 and never touch a hazard. Nothing
   rewarded skimming, so hazards were pure tax and the ride had no tension.
5. **Score targets were fantasy.** A bot that never tricked or tubed scored 29,600 on beach 1
   (target 2,600, 3-star 6,200). Every beach was a formality; no "one more try".
6. **The aerial did not read as an aerial.** Same camera height and framing as riding, rider
   the same size, no ground cue — a 6 m launch looked like a 1 m hop.
7. **Difficulty was flat inside a level.** Hazards spawned on fixed timers from 0 m to the
   finish line; the last 100 m of a beach was exactly as easy as the first.
8. **Audio was a noise bed plus four tones.** No pulse, no feedback for a carve change, a
   near miss, a combo or a set wave — big moments were silent.
9. **The wipeout camera cut the rider off** at the bottom edge of the frame — you lost sight
   of your own crash, which is the moment that should be the most satisfying.
10. **The results panel was thin**: score/ridden/tricks/tubes/shells only, no best-combo or
    style stats, no comparison to your previous best on that beach.

### What I changed
- **NEW CORE MECHANIC — CLOSE CALLS + FEVER.** Passing within ~3.5 m of a live hazard without
  eating it fires a CLOSE CALL: +points scaled by speed, +15 fever, gold spark burst, ping,
  a 35 ms hit-stop and a shake. Fever fills a meter in the score panel; at 100% you enter
  **FEVER MODE** for 9 s — a second x2 on top of the set-wave x2 (up to x4), a gold spark
  trail off the board, a pulsing orange panel and a shaker on the music. Fever drains when
  you stop earning it, so it is a resource you keep feeding. This is the round's main depth
  add: it turns every hazard into a scoring opportunity and gives the ride a risk curve.
- **Wave/curl rebuilt so the camera is never inside it.** The lip mesh's forward throw is
  ~40% shorter, the shader's overhang rotation went 1.42 -> 1.05 rad, the camera x is clamped
  to stay 4.6 m clear of the lip, and the curl material now fades out inside 11 m of the lens.
  Result: on every beach and during sets the wave reads as a foaming crest with the beach,
  huts and palms visible behind it instead of a white wall.
- **Shells rebuilt as scallop shells** — a ribbed fan with a torus lip and a hinge, 1/3 the
  size, halo shrunk and distance-attenuated. They now read as collectibles at 80 m.
- **HUD contrast pass**: dark sea-glass panels with cyan labels and white numerals, stronger
  drop shadows on the banner/trick/pops, and the **trick readout moved to the left edge** so
  it no longer sits on top of the rider. The score panel gained the fever bar + state text.
- **Scoring rebalanced and measured.** Passive flow score no longer scales with the full
  combo (it uses 1 + 0.22/combo-step), combo caps at 6 and decays in 2.6-3.0 s with a
  "combo lost" pop. Targets recalibrated against a measured autoplay run (11.5k on beach 1,
  which is now target 6,500 / 3-star 17,000; endless 3-star 55,000).
- **Difficulty ramp inside every run**: `ramp()` thins hazard gaps from 0.55x to 1.6x over
  the length of a beach (and keeps climbing to 2.1x in endless), so the last third always
  bites harder than the first.
- **Set waves now pay**: a set always spawns two extra shell lines when it arrives, and the
  wave chip counts down as before.
- **Aerials read as aerials**: the camera swings wide, low and close (fov 66) and rises with
  the rider; the contact shadow now stays visible in the air as a shrinking height cue.
- **Audio**: a light tropical music bed (pentatonic pluck + kick, shaker when hot) scheduled
  off the AudioContext clock, carve whoosh on a direction change, near-miss ping, fever
  riser/drop.
- **Wipeout camera** pulls back and up so the tumble and the flying board stay in frame.
- **Results panel**: 8 stats now (adds close calls, best combo, top speed) and a
  "NEW BEST — beat N" / "best on this beach: N" line.

### Verified with shot.mjs
Menu (#all), beach 1 start + carve + aerial + trick readout, beach 3 wipeout camera,
beach 5 ride + barrel, beach 9 night ride (before/after the lip fix), set wave + fever,
endless run, win panel, fail panel. **Zero console errors.**

### Still weak — start the next round here (be honest)
- **The wave still has no volume.** From above it is a surface sheet; there is no hood/curtain
  mesh over the rider in a tube, and the tube moment is still carried by the vignette + slow-mo
  rather than by geometry.
- **Near-field water is still smooth.** The bottom-left third is a cyan gradient with faint
  lines; it needs higher-frequency chop and a darker, more saturated trough.
- **The rider is still a doll** — bolt upright, arms straight out. No crouch/knee bend or
  board angle that reads at speed. A pose pass is still owed.
- **Beach props are scattered and floaty** (dark rocks read as debris, parasols/huts have no
  contact shadows, sea stacks are white-ringed blobs).
- **Fever is untested by a real player.** Close-call radius (3.5 m) and the +15 per skim were
  chosen by eye; the meter may be too easy or too slow in practice, and there is no feedback
  yet for *how* close the call was.
- **Score targets are still derived from one autoplay run**, not from a bot that actually
  tricks and tubes. 3 stars may still be too easy on the short beaches.
- **The trick system is shallow**: spins/flips are the only options, there is no combo chain
  of two airs, and no reason to prefer a hard trick over a safe 180.
- **No practice mode / difficulty options**, and no per-level leaderboard beyond best score.
- **The left third of the frame is still open sea.** Offshore interest exists (far break,
  islets, birds) but it is faint; a line of peaking whitewater or a surf zone would help.
