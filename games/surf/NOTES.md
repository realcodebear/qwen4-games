# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space, duck into barrels, collect GOLD RINGS, thread RIBBON GATES,
ride DOLPHINS, skim hazards for CLOSE CALLS that fill FEVER, ride SET WAVE windows for x2,
fight out of RIP CURRENTS, grab the PEARL, dodge the CLOSE-OUT wall — and (R23) fight a
**HUNTER** that follows your line, hit **REEF KICKERS** for double-trick air, and brace
against **GALE** wind that pushes you up or down the face.
**19 beaches + a bonus mode**, 1-3 stars, boards + wetsuits unlock, PRO mode, localStorage saves.
`?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts, `?auto` autoplays,
`?win` results, `#nosea` / `#nolip` hide the ocean / lip for probing.
`window.__S.surge()`, `__S.jump()`, `__surf.dbg()`, `__surf.hunter()`, `__surf.ramp(n)`,
`__surf.cam(...)`, `__T` (renderer, materials, scene) and shot.mjs `eval:` / `jsfile:` are the
inspection toolkit.

## Rounds 1-22 (condensed)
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
- **R22** ART DIRECTION, part 2: proved with a per-pixel vFace colour-coding pass that the flat
  region was the UPPER FACE; rebuilt it (waterfall stripes, lumps, runners), re-banded the mesh,
  moved the shallow-channel term off the back of the wave, broke up the foam mask, low warm sun,
  elbows on the rider, readable landing call, deep-sea locked cells, calmer sparkles.

## Round 23 (this round) — NEW CONTENT: three new mechanics, four new beaches
Focus for the round was real content, not another art pass. Everything old still works.

### The 10 worst problems I could see at the start of the round
1. **Nothing new had arrived in four rounds** — 15 beaches were the same roster of static
   obstacles with different numbers.
2. **Every hazard was passive.** Rocks, logs and sharks sit still and the wave carries them past;
   there was no enemy that played *you*.
3. **Every aerial came from the lip**, so trick play was one button in one place.
4. **The face had one axis.** You steer left/right along it and nothing else ever pushes you.
5. **The status chip row was broken layout**: idle chips (SET / PEARL / RIP) reserved layout
   space at opacity 0, so any live chip was pushed to x≈500 and landed *underneath* the section
   banner, where it could never be read. (Found by measuring `getBoundingClientRect` — the chip
   was on screen, painted, and hidden behind the banner.)
6. **Barrel Jam's bowl spawned two barrels on the same frame at the same z** (`barrels:[68,68]`):
   one hollow that looked like two and paid twice.
7. **Locked MODE cells were unreadable** — `.cell.lock` light-blue text on the cream `.cell.mode`
   background made Barrel Jam and Score Attack the two illegible cards in the grid (a regression
   of the R22 locked-cell fix, which only covered beach cells).
8. **The level grid had no room for new beaches** at 720 px (16 cells already filled it).
9. **No results/stats for any of the new play** — the results line could not report anything
   beyond the R18 counters.
10. **New mechanics had no telegraph**: anything that moves the player without a HUD read is
    invisible until it kills you.

### What I changed
- **THE HUNTER** (new enemy class, `pools.hunter`, own mesh: heavy back, sickle dorsal, pectorals,
  a huge white wake and a pulsing red halo). It is the first thing in the game that is not
  carried by the wave: it holds station ahead of the rider at a variable lead and homes its line
  toward your fp at a human rate. **The lead IS the fight** — `lead += clamp((spd - base)*3.1)`
  per second, so pumping and riding high opens it and stalling or dropping to the trough closes
  it. Contact = wipeout; flying over it pays "AIR OVER THE HUNTER"; opening it past 52 m pays
  "OUT-SWAMMED THE HUNTER" (+900 x combo) and clears THE HUNT section.
- **REEF KICKERS** (new interactive, `pools.ramp`). A striped launch wedge sitting low on the
  face with a fat yellow lip, cyan chevrons and a strobing halo. Hitting one launches you
  (vy 11.5 + speed) with **no lip needed, in the middle of the traffic**, and sets a 2.6 s
  **KICKER AIR** window in which every landed trick pays **x2**. First thing in the game you
  *want* to hit.
- **THE WIND / GALE** (new force + new weather). A steady sway plus discrete gusts every 4.5-9 s
  (`G.wind`, -1.6..1.6) that push the board up toward the lip or down into the whitewater, with
  reduced carve authority in the air. Fully telegraphed: a WIND chip reading LIFTS/PUSHES and
  strength, a gust banner before it lands, and 90 `LineSegments` streaks that lean, lengthen and
  speed up with the wind so the air itself reports the push.
- **Four new beaches**: 16 **Storm Break** (gale), 17 **Hunter Reef** (hunters), 18 **Kicker Bay**
  (ramps), 19 **Typhoon Alley** (everything at once: wind + hunters + close-outs + rips, 2450 m,
  14,000 target). Wind/hunters/ramps also added to Big Wave Day and Score Attack, so the endless
  mode cycles the new content too.
- **Three new section rhythms** with their own objectives: THE GALE (skim 4), THE KICKERS
  (hit 3 kickers), THE HUNT (out-swim 1 hunter) — new `SEC_KEY`/`SEC_VERB` entries `kck`/`out`.
- **HUD**: three new chips (WIND gauge, HUNTER closing distance with a CLOSING flash, KICKER AIR
  countdown), all with drain bars; results line now reports kickers hit and hunters out-swum.
- **Fixes 5-8**: idle chips are `display:none` (new *and* old ones) so live chips sit at the
  left edge under the score panel; the bowl's second barrel is offset 58 m and 25 % wider;
  locked mode cells get dark-on-cream text; the 20-cell grid still fits 720 px.

### Verified with shot.mjs (zero console errors on every run, `checkNaN` clean)
Menu with 19 beaches + bonus; beach 1 carve/pump; Hunter Reef with the hunter closing and the
chip live; Kicker Bay with ramps spawning; Storm Break and Typhoon Alley with gusts, streaks and
the wind chip; Score Attack with wind; forced wipeout; win panel; endless.

### Still weak — start the next round here (be honest)
- **The hunter is still the weakest new thing.** It reads as a dark blob at 30-40 m because the
  chase cam looks down the line and everything distant is 8 px. It needs a silhouette pass
  (bigger, brighter, an on-screen tracker chevron when it is off the crest) and the lunge needs
  a real wind-up animation so the kill is readable rather than sudden.
- **The kicker reads as a striped block, not a ramp**, from the only angle you ever see it
  (from behind). The wedge geometry is correct (low tail at -z, lip at +z, so you do ride up it)
  but the top face is barely visible. Needs a shallower, longer profile or a camera-independent
  billboard arrow.
- **The wind is felt, not seen, in the water.** The streaks live in the air above the crest; the
  face itself never bends, ripples or streams sideways with the wind. That is the obvious next
  art step and it is in the ocean shader, which nobody has touched since R22.
- **Frame rate is still unmeasured** (last measured R21). The wind LineSegments, a second hunter
  and seven ramps are new per-frame cost.
- **The palette is still monochrome cyan** (R22 note, untouched) and **the beach is still only
  visible in the air or in a lull**.
- Barrels Jam / Score Attack are still reskinned levels, **no per-beach medals**, and the score
  curve is still tuned on autoplay — the four new beaches have NOT been play-tested for target
  reachability at all. Their numbers were extrapolated from beach 13.
