# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x), BURN the jet pack for 2x points, grab gold coins to refill
the jet, ride updrafts, dodge crows / storms / wind corridors / whirlwinds, pop the chute, read the
touchdown reticle and stick the bullseye on the beacon pad. 10 drops + endless SKY RUN, 1-3 stars +
S/A/B/C rank, 4 unlockable suits, endless top-3 leaderboard, `#all` unlocks all.

## Round 4 — the 10 worst things I saw (menu / first drop / mid-fall / chute / end)

1. **Every menu was still a blurred green smear.** Round 3 claimed the backdrop was fixed; it was not
   — the orbit camera sat 130 m from a 420 m column looking *down*, so all you got was grass.
2. **The drop had no sense of height.** Ground filled ~85% of the frame as one flat pale-green sheet;
   with nothing near the fall line there was no parallax, so 400 m read as a map with hoops on it.
3. **Level 1 was not level 1.** The gate step was a magic number (15-40 m) with no relation to the
   time you have to cross it. At 16 m/s and an 18 m gap a 40 m step is physically impossible: the
   autopilot threaded 8/16 on the *first* drop.
4. **The ring halo sprite was inside the scaled ring group**, so a 9 m gate got a 30 m additive glow.
   Overlapping gates blew the whole frame to white and the player vanished into it.
5. **Speed streaks read as RAIN** — thin white dashes all over the sky and the HUD.
6. **No skill expression**: clipping the rim and threading the middle paid identically, and the jet
   pack had no purpose (boost only bought ~40 points of time bonus, so it was never worth using).
7. **The chute finale was 8 s of dead time**: no wind, no information, no reward.
8. **The landing pad was at the world origin**, often 100-190 m from the last gate, so the finale was
   an unrelated errand instead of the end of the line.
9. **Rewards were thin**: no total-star count, no rank, no unlocks, no endless leaderboard, no
   "new best" — nothing that says "one more run".
10. **No juice on the big moments**: no hit-stop on a normal gate, no slow-mo landing, no crowd, and
    the win banner sat on top of the combo chip.

## What I changed

- **Difficulty is now derived from TIME.** maxStep = 31 * (gap/fall) * df, with df sliding
  .62 -> .34 over the drops, plus a **gate assist** that pulls the aim point toward the next gate on
  the last 30 m of the leg (assist .95 -> .45 by level, .6 endless). Gate radii 4.7-7.0 -> 5.3-9.0.
  Result: the autopilot now threads **16/16 on First Fall** and lands, where before it got 8/16.
- **Ring halo sizes are divided by the ring radius** (bug 4) and the collect pop is small. The gate
  you are aiming at carries a pulsing inner **bullseye ring**; inside it = PERFECT (2x points, gold
  shockwave, 10-spoke spark ring, higher chime, extra trauma + hit-stop).
- **BURN x2**: falling on the jet pack doubles every gate and the combo chip becomes a gold
  "BURN x2" badge. The jet pack is now a risk/reward resource, not a dead button.
- **Menu/select backdrop rebuilt**: a wide orbit that pushes the ring column out from behind the card
  (screen-right offset), looking up the shaft at the sky, with the pad and beacon in the foreground.
  Panel blur 6px -> 2px, overlay lightened, sky sun disc toned down.
- **Chute finale is a skill check**: a gusting crosswind (scales with level) with drifting mist, a
  live **touchdown reticle** projected on the grass from p+v*t+a*t^2/2 (green = bullseye, gold = on
  the pad, red = off), a TOUCHDOWN IN chip with seconds/metres/wind direction, and on touchdown:
  slow motion, a 70-piece confetti ring and a crowd roar.
- **The pad is placed at the end of the line** (last gate +-26-52 m, clamped to +-72) and every
  landing / reticle / burst reference uses LV.padX,padZ.
- **World**: 26 woodland blocks + stronger crop rows + darker hemi light so the ground has value
  structure; 26 NEAR cloud wisps at 46-90 m from the line for parallax; streaks longer, brighter,
  kept out of the centre and **respawned above the camera line** so they never read as rain.
- **Rewards**: total star counter, S/A/B/C rank on the end panel, NEW BEST flag, Perfect/Coins in the
  stats, 4 suits unlocked at 0/6/14/24 stars (suit + scarf + flame + trail recolour, picker on the
  select screen), endless top-3 stored and shown on the SKY RUN card.
- **Audio identity**: perfect chime, crowd + fanfare, vortex suction rumble, wind-corridor noise.
  (Countdown ticks are written but not wired to anything yet.)
- **SKY RUN WAS BROKEN and is fixed**: the endless stream condition was inverted, so the mode ran out
  of gates after the first 16 and the remaining ~35 s was empty sky. It now keeps 420 m of column
  generated *below* the player and trims anything 170 m above.
- **Speed streaks are now rejected above the view axis** (not just above the camera), so no white
  dashes are left hanging over the sky where they read as rain.

## Still weak (start the next round here)

- **Levels 7-10 are still too hard for the autopilot** (5/28 on Vortex Alley) and I could not prove a
  human does better. The assist is the only knob; a look-ahead dotted line through the next 3 gates
  exists but is faint, and there is no "you are about to miss this gate" warning.
- **The whirlwind mesh is still weak** (thin cone + tiny debris). It needs a swirl shader or a real
  particle spiral; right now it is only readable via its orange warn ring.
- **The win camera** is better (r=58/h=27) but the end panel still covers the pad, and the backdrop
  orbits a point on the ground so it is mostly grass.
- **No countdown / tension audio** in the last 10 s of a drop, and no music bed at all.
- **SKY RUN is untuned**: END_TARGET=9000 is a guess, the star bar shows score where every other
  level shows gate %, and the new top-3 is never shown on the end panel. It is also very busy —
  5 storms + 4 whirlwinds + gusts in one 45 s drop reads as noise; thin it out.
- **Touch steering is still untested**; `window.__dbg()` is still in the file — keep it.
- The **jet pack economy** is untested against a good player: with BURN x2 it may now be too tempting
  to hold boost through a narrow-gate level, and I have no data on it.
- Hazards at 500-800 m still depend on halos alone; crow and storm silhouettes are small dark blobs.

Old rounds, still true: shockwaves are camera-facing rings; stars are ring-% only on normal drops;
gusts only bite inside their visible tube (good); fog scales with altitude; the camera rig is a
~33 deg look-down chase rig — do not steepen it, that was round 3's big fix.
