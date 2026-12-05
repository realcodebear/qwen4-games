# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space, duck into barrels, collect GOLD RINGS, thread RIBBON GATES,
ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE windows for x2,
fight out of RIP CURRENTS, grab the PEARL, dodge the CLOSE-OUT wall, fight a HUNTER that
follows your line, hit REEF KICKERS for double-trick air, and brace against GALE wind.
**19 beaches + a bonus mode**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?auto` autoplays,
`?win` results, `#nosea` / `#nolip` hide the ocean / lip for probing.
`window.__S.surge()`, `__S.jump()`, `__surf.dbg()`, `__surf.hunter()`, `__surf.ramp(n)`,
`__surf.cam(...)`, `__T` and shot.mjs `eval:` are the inspection toolkit.

## Rounds 1-23 (condensed)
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
- **R15-R16** wipeout cam re-rig, splash rescale, HUD hidden behind the verdict, one number
  format; **THE CAMERA WAS THE GAME** — base rig looks DOWN THE LINE, lens height is the face
  meter, carve banks the horizon.
- **R17** ART DIRECTION: three-lobe ocean specular, swell bands + whitecaps, chroma to zero,
  gold rings, rider arms/hair, cloud fresnel, wet basalt rocks.
- **R18-R19** THE CLOSE-OUT as a hazard class, then made it fair: FOAM MASS with a front face, a
  painted DANGER BAND, a FACE PRESSURE METER, a 34 m READ WINDOW slow-mo, a SKETCHY tier.
- **R20** THE SCORE ECONOMY WAS BROKEN (31,673 against a 7,500 target). Rebased every payout,
  cut the flow trickle 41/s -> 14/s, retargeted every beach; pickups moved onto the water.
- **R21** CAMERA RE-RIG (rider 45 px -> 115 px), the curl thinned, aliasing cut, FEVER/COMBO
  reined in, pops moved onto the rider. **62 fps.**
- **R22** ART DIRECTION, part 2: proved with a per-pixel vFace pass that the flat region was the
  UPPER FACE; rebuilt it (waterfall stripes, lumps, runners), re-banded the mesh, broke up the
  foam mask, low warm sun, readable landing call, deep-sea locked cells, calmer sparkles.
- **R23** NEW CONTENT: **THE HUNTER** (an enemy that holds station ahead and homes your line —
  lead is the fight; out-swim it past 52 m for +900), **REEF KICKERS** (a launch wedge in the
  middle of the traffic, 2.6 s of x2 tricks), **THE GALE** (steady sway + gusts that push you up
  or down the face, 90 wind streaks, WIND chip), four new beaches (16 Storm Break, 17 Hunter
  Reef, 18 Kicker Bay, 19 Typhoon Alley), three new section rhythms, three new HUD chips.

## Round 24 (this round) — READABILITY + THE RACE
Focus: the game was already deep, but three things were unreadable and the score target — the
entire goal of a ride — was an uninterpretable number ("670 of 9,800").

### The 10 worst problems I could see at the start of the round
1. **The chip row still ran under the section banner.** R23 "fixed" this by hiding idle chips;
   three LIVE chips (WIND / HUNTER / KICKER) grew to ~500 px and the HUNTER and KICKER chips
   were painted underneath the centred banner — unreadable (shot: Typhoon Alley).
2. **The hunter was a black paper dart.** At 33 m it was ~10 px of near-black with no halo
   visible; the wipeout it causes is invisible until it happens.
3. **No lunge telegraph.** The kill was instantaneous at 3.4 m.
4. **The kicker read as a striped crate.** Pale deck-wood + six thin stripes + chevrons, seen
   only from behind and low: it looked like a floating radiator, not a ramp.
5. **No beacon on either new object.** The hunter and the kicker were both findable only by
   staring at the water 20 m ahead.
6. **The score target was meaningless in the moment.** Nothing told you whether 365 points at
   180 m was good or hopeless, so a player cannot adjust their line to the goal.
7. **No record pressure mid-run.** Best scores exist in localStorage but you never see them
   during a ride, so there is no "one more try" hook once a beach is cleared.
8. **The new beaches' targets had never been checked at all** (R23 admitted this).
9. **The banner was 760 px wide**, which is why any left-hand HUD element collided with it.
10. **The kicker's chevrons/stripes were the same value** as its body from behind, so the whole
    object was one flat tone.

### What I changed
- **HUD LAYOUT FIXED FOR REAL**: `#tl` is now a hard 252 px column and `#chips` wraps inside it,
  so live chips stack under the score panel and can never reach the centre. The banner's max
  width came down to 690 px / 72 vw. Verified on Typhoon Alley with all three chips live.
- **PACE READOUT** (new, in the score panel): converts the distance ridden into the score you
  need *right now* and says `pace +20% ▲ on target` / `-36% ▼ behind — go big` / `-1% hold the
  line`. This turns the target into a live race you can steer by. Verified: autoplay sits at
  +20% to +100%, a passive player at -36% and -89%.
- **PASSING YOUR BEST**: the first time your score crosses your own saved best mid-ride you get
  a banner, cheer, chime, flash, shake and +18 fever, and the pace line becomes
  `★ NEW RECORD PACE`. Instant "one more try" hook on every cleared beach.
- **THE HUNTER IS READABLE**: body 1.8x bigger and a shade lighter (it was near-black), wider
  wake, and a **red beacon column** that stands above the crest so it is findable at 60 m.
- **HUNTER WIND-UP**: from 16 m out it rears up (`coil`), rolls onto its side, swells and its
  beacon flares faster — the lunge is now telegraphed instead of sudden.
- **KICKER REDESIGNED**: long shallow 15-degree wedge (8.5 m of depth, 3.0 m wide) instead of a
  2.6 m box, dark wet-teal body (silhouette) with three FAT yellow bands, bright lip, bigger
  cyan arrows, thin bright side edges, and a **cyan beacon column** above the lip.
- **TARGET AUDIT** (problem 8): computed points-per-metre for all 20 levels — every beach sits
  between 5.0 and 6.0/m, so R23's extrapolated targets are NOT outliers. Autoplay on Hunter
  Reef scores 3,755 at 204 m and clears the 11,000 target by ~700 m of 1,950 m. No retune needed.

### Verified with shot.mjs (zero console errors on every run, checkNaN clean)
Menu; beach 1 carve/pump/aerial; Hunter Reef with the hunter beacon + coil; Kicker Bay with the
new kicker before and after the hit; Jelly Alley with the pace line at -1%; forced win panel.

### Still weak — start the next round here (be honest)
- **The kicker still does not read as a ramp.** It is now a dark slab with yellow bands, which
  is better, but from the only angle you ever see it (behind, low) it looks like a floating
  dock. The real fix is a *shape* change: it must be sunk into the face so the waterline cuts
  through it, and/or drawn with a camera-independent billboard arrow that tilts with the face.
- **The pace line can cry wolf early.** It is honest (autoplay is +20%, a bad line is -89%) but
  in the first 100 m almost everyone reads BEHIND, because the big payouts land later in the
  ride. It should compare against a *curve* of expected score vs distance, not a straight line.
- **Rocks are still flat black origami** that read as a shadow on the water at 40 m; no foam
  collar, no highlight. Obvious next art target.
- **The whitewater / close-out wall near the camera is a soft out-of-focus blur** — no foam
  detail in the last 10 m. That is the ocean shader, untouched since R22.
- **The beach is still a flat desert plane** with repeating red cones, visible in every aerial
  on the long beaches (Typhoon Alley especially).
- **Hunter/kicker beacons are untested at night** (Moonlight Reef) and against the close-out
  foam, where an additive red column may disappear.
- **Frame rate is still unmeasured** (last measured R21); two sprite beacons and a bigger ramp
  are new per-frame cost.
- Barrels Jam / Score Attack are still reskinned levels, **no per-beach medals**, and the score
  curve is still tuned on autoplay rather than on a real beginner run — a first-timer on beach
  17 will probably see -80% pace and quit, which the pace line now makes very visible.
