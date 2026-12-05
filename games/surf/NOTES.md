# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Ride the face (A/D carve, W pump, S stall/duck),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
skim hazards for CLOSE CALLS that fill a FEVER meter, ride SET WAVE windows for x2.
9 beaches + an endless Score Attack, 1-3 stars, boards + wetsuits unlock, localStorage saves.
`#all` unlocks everything.

## Rounds 1-3 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, added sets & lulls, fixed the dead
  Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2** art direction: ripple normals, form shading, low side sun, procedural sand, softer far swell.
- **R3** camera re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack mode;
  beaches 8-9 incl. a real night level; hazard telegraph pill.

## Round 4 (summary)
CLOSE CALLS + FEVER meter (skim a hazard -> points + fever; 100% -> x4 for 9 s). Wave/curl
rebuilt so the camera is never inside it. Shells rebuilt as scallops. HUD contrast pass.
Scoring rebalanced + measured. In-run difficulty ramp. Audio music bed + event stings.
Wipeout camera pulls back. Results panel gained 8 stats + best comparison.

## Round 5 (this round) — full playthrough polish: make the WAVE read as a wave
### The 10 worst problems I saw in shot.mjs frames
1. **The whole game was washed out.** Pale cyan on pale cyan, no deep water, no contrast.
   The brief asks for "deep turquoise"; what shipped looked like a foggy pastel prototype.
2. **The wave did not read as a wave.** The camera sat ON TOP of the crest
   (`ty = crestY + 1.15`) looking down, so a 9 m wall rendered as a flat diagonal sheet.
3. **The camera was glued to the wall.** Riding at fp 0.68 puts you 2.5 m from the lip, so the
   near-vertical part of the face filled the entire right third of the frame as a smooth gradient.
4. **Bloom turned the crest into fog.** Threshold 0.80 + strength 0.44 meant every white foam
   pixel bloomed; the top-right of every frame was a soft white haze with no edge.
5. **The lip curl was a glass pipe.** A long translucent tube stretched across the frame over the
   beach, reading as a haze sheet rather than thrown water.
6. **Foam was a flat white sheet.** `foamCol` mixed 0.55/0.78/0.88 -> pure white, so the back of
   the wave and the crest were one flat white mass with no hollows.
7. **The left half of the frame was dead.** Open sea with long smeary streaks and nothing in it.
8. **The sky was near-white.** uTop 0x4fbfe8 through ACES + exposure reads as pale grey-blue.
9. **HUD overlap**: the speed readout sat on top of the FACE HEIGHT bar in the top-right panel.
10. **Long stretched prop shadows** (sun at 26 deg elevation) read as detached dark ellipses —
    holes in the sand — under every parasol and hut.

### What I changed
- **Palette + light rebuild.** Deep channel blue (0x053f63), saturated turquoise face (0x0eb3c4),
  cooler shallow (0x86e9d8), fog pushed out to 300-1500 m and tinted blue. Form shading on the
  face went from `0.72+0.36` to `0.44+0.76` so the trough is genuinely dark and the wall is lit.
  Fresnel sky-mirror cut from 0.30 to 0.14 max (that was the main source of the pale wash at
  grazing angles). Near-field chop: two extra high-frequency fbm octaves under 95 m plus a darker
  saturated trough term, so the water under the lens finally has structure.
- **Camera rebuilt for readability.** Height is now rider-relative
  (`py + 2.1 + (crestY-py)*0.30`) instead of crest-relative, so the crest TOWERS above you;
  the rig swings 4.5 m inboard and looks 23 m ahead down the line. Result: the wall rises on the
  right, the face runs through the middle, the beach sits over the lip, open sea on the left.
  Aerial/tube/wipeout rig values retuned to match.
- **Crest is a solid white lip.** New `crestBand` (fp 0.80-0.985) that survives the streak noise,
  plus a dark thin-water jade band under it so the white edge pops. Upper face is now darkened
  (`uMid*0.52 + uDeep*0.30`) instead of pale-ified, and the back-lit SSS glow cut from 0.50 to 0.26.
- **Bloom tamed**: strength 0.44 -> 0.18 (0.34 in the tube), threshold 0.80 -> 0.96.
- **Foam is no longer flat white**: two-octave churn drives a colour ramp from deep blue-green
  hollows to bright crests; the foam threshold was raised (0.18 -> 0.26) so open water shows
  through the whitewater.
- **Lip curl shortened** to the near 7% of the wave instead of 11.5% — no more glass pipe over
  the beach — and its alpha was rebuilt (solid jade root, spray tip, hard near-lens fade).
- **Offshore half filled**: two sets of peaking whitewater lines at different spacings/speeds,
  extended out to 760 m; the flow-streak noise frequency in z was raised so the water no longer
  smears into long motion-blur ribbons.
- **Sky saturated** (top 0x1f8fd6, mid 0x9adcf5) so the horizon has a real blue above it.
- **Sun raised** to ~44 deg elevation: prop shadows are now contact shadows instead of long
  detached ellipses, and the beach reads warmer.
- **HUD**: speed readout moved off the face-height bar (block, right-aligned, own margin).

### Verified with shot.mjs
Menu (#all), beach 1 start, carve + pump, aerial with the trick readout, beach 5 Barrel Bay,
wipeout recovery, win panel, fail path. **Zero console errors** on every run.

### Still weak — start the next round here (be honest)
- **The whitewater behind the crest is still a soft mass.** It has churn now but no hard edge
  against the sky and no visible "curtain" over the rider in a tube. The tube moment is still
  carried by vignette + slow-mo, not geometry.
- **The beach is still a thumbnail.** Looking down the line hides almost all of it behind the
  crest; a raised/beach-facing camera angle for the first 10 s of a run (or a wider cove) would
  sell the tropical setting. Parasols/huts still have no real contact shadow.
- **The rider is still a doll**: bolt upright, arms straight out, no crouch, no board angle at
  speed, no visible contact shadow on the water under the board.
- **The wave's face is very smooth in the 20-90 m band** — the chop only kicks in under 95 m and
  the mid-field is a gradient. It needs a middle-frequency octave.
- **Score targets are still derived from one autoplay run**, not from a bot that tricks and tubes.
- **No feedback for how close a close call was**, and fever balance is still untuned by a human.
- **Trick system is shallow**: spins/flips only, no two-air combo chain, no reason to prefer a
  hard trick over a safe 180.
- **The results panel is a plain cream card**; no confetti, no per-objective tick-in, no
  "beat your best" delta animation.
