# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x, and 5 in a row = free OVERDRIVE), BURN the jet pack for
2x points, grab coins to refill the jet, ride updrafts, dodge crows / storms / whirlwinds /
hunter drones / laser sweeps, pop the chute (SHIFT flares), stick the bullseye on the beacon pad.
13 drops + SKY RUN (endless) + CHAIN. 1-3 stars + S/A/B/C rank + GOLD/SILVER/BRONZE score medal,
4 suits, endless top-3 leaderboard, `#all` unlocks all.

## Round 9 — focus was FUN AND DEPTH

### The 10 worst things I saw (start screen, first 10 s, mid-fall, chute, result)
1. **THE AIM RAY WAS OFF BY ~18 METRES — PERFECT WAS LITERALLY UNREACHABLE.** Round 8 cast the
   mouse ray onto the plane at the PLAYER's altitude, but the gate you point at is 20-30 m BELOW
   him, so the ray crosses his plane long before it reaches the gate: pointing dead-centre at a
   gate produced an aim point ~18 m BEHIND the player. Result: 0 perfects in eight rounds of
   testing, and the gate assist had to be cranked to .95 to make the game playable at all.
2. **DROP 1 WAS A FREE 3 STARS.** The autopilot took 16/16, no damage, 22.8k. There was no curve,
   no tension, and levels 1-9 all played the same because the assist only moved .95 -> .58.
3. **A DROP HAD NO FAIL CONDITION** unless a crow touched you. Missing every gate only cost a
   combo, so the cheapest line was to ignore the gates and drift to the pad. Tested: it worked.
4. **THE OFF-LINE WARNING FIRED ON ALMOST EVERY FRAME**, including the 16/16 perfect run. A
   constant false alarm trains the player to ignore the only piece of real feedback in the game.
5. **THE SCORE MEANT NOTHING ON A NORMAL DROP.** Stars came from gate %, so the big number in the
   corner had no target and there was no reason to replay a cleared level.
6. **PERFECT HAD NO REWARD LOOP.** 2x points and a slightly bigger burst. The overdrive core was
   a random pickup, so the best skill in the game was not worth chasing.
7. **THE CHUTE PHASE HAD NO VERB.** SHIFT did nothing under a canopy: 5.6 s of drifting while a
   hidden sine wind pushed you. The one phase that decides the star had no input in it.
8. **THE WIN CINEMATIC DREW A GIANT VERTICAL RAINBOW HOOP** standing on the pad (two camera-facing
   shockwave rings seen edge-on by the orbiting camera). The most "this is broken" artefact in
   the game, on the screen the player sees last.
9. **COMBO ×1 AND COMBO ×13 LOOKED IDENTICAL.** No milestone, no sound, no escalation — the run
   never built to anything.
10. **THE RESULT CARD DID NOT SAY WHAT TO DO NEXT** (no medal, no "1 more gate for 3 stars", no
    delta against your best), and the overdrive chip printed on top of the combo-milestone banner.

### What I changed
- **AIM REWRITTEN AGAIN, AND THIS TIME IT IS RIGHT.** The ray is cast onto the plane at the
  altitude of the thing you are aiming AT (the next gate, or the pad under the chute), so
  pointing at a gate lands the aim point ON it. Autopilot went from 16/16 · 0 perfect · 20.8k to
  **16/16 · 16 perfect · 61.5k**. The assist dropped from .95 to .78 (floor .34) and is now a
  beginner rail instead of the load-bearing wall.
- **MISS BUDGET** (`LV.missMax` = 6 on drop 1 down to 3 on the last drop, ∞ in the two modes).
  Blowing it ends the drop with its own fail screen. New `MISSES LEFT` chip top-left, turns red
  and pulses on the last one, plus "2 MISSES LEFT" / "LAST MISS!" call-outs. The gates are now
  the level, not an optional extra.
- **DIFFICULTY CURVE**: every gate radius cut ~9% (6.9 -> 5.25 across the 13 drops) and the
  assist gradient steepened, so the early drops are learnable and the late ones are not free.
- **GOLD SCORE MEDAL**: every drop has a par score (`rings × 2200`, shown live under the score
  and on the level card). Result card reports GOLD / SILVER / BRONZE / NO MEDAL.
- **PERFECT CHARGE → OVERDRIVE**: 5 dead-centre gates in a row fire a free overdrive (shared
  `startOverdrive()` with the core pickup). Pips sit in the combo chip. This is the new reward
  loop and it only exists because the aim bug is fixed.
- **COMBO MILESTONES** every 5 gates: bonus score, gold burst, shockwave, camera trauma, chord,
  and a banner. The run now escalates.
- **CHUTE FLARE**: SHIFT under the canopy drops 13.5 -> 8.6 m/s and raises turn authority 1.25x,
  squashes the canopy, and the touchdown chip teaches it ("OFF THE PAD · SHIFT FLARES").
- **FAIL/WIN TEXT**: new "TOO MANY MISSES!" fail, and the result card now lists the medal, the
  gates left for the next star, whether you took damage, and the delta against your best score.
- **VISUAL FIXES**: landing shockwave replaced with a flat expanding ground ring (`landWave`);
  overdrive chip moved to the left instrument stack (it was under the milestone banner); start
  card and level-select rewritten to teach the three new rules; level cards show the gold target.

### Still weak (start the next round here)
- **THE AUTPILOT NOW CLEARS DROP 1 PERFECTLY, so I have no honest read on human difficulty.**
  The radii/assist/par numbers are all guesses against a superhuman bot. The next round should
  make the bot deliberately sloppy (aim noise) so the curve can actually be measured.
- **A DROP IS STILL ~22 s.** The brief asks for 1-3 minutes. Gate density and fall speed are
  both tuned so the level is short; nothing in the round touched that.
- **THE FRAME STILL READS AS A MAP.** The hero is a small figure over a flat green patchwork and
  there is no real sense of 25 m/s. The old "speed streaks" are burn-only and faint (round 6
  lesson) and I did not revisit them — this is still the biggest look problem.
- **DRONE AND LASER VFX ARE STILL BASIC** (round 8 leftover): box + discs, and a plain bar.
- **THE WHIRLWIND IS STILL THE WEAKEST HAZARD** (six rounds).
- **NO AUDIO VERIFICATION AT ALL.** musicTick, the milestone chord and the flare have never been
  heard; headless Chrome cannot check them.
- **NO TOUCH TESTING**, and the miss chip / gold line were never seen on a narrow viewport.
- **CHAIN IS STILL UNTESTED AND UNTUNED** (+1.15 s/gate is a guess).
- Level select shows stars and best % but not the medal you earned, so the medal is easy to miss.

Old rounds, still true: shockwaves are camera-facing rings (do NOT put them on the ground plane);
the camera rig must stay a shallow-ish look-down or the gates leave the frame; the menu backdrop
is a low orbit looking up the column and must not go back to looking down; the OFF-LINE warning
must stay driven by the aim point and must not fire before the 1.6 s grace; the ground texture and
far hills are done — do not "improve" the palette again; keep `window.__dbg()` (follow bot needs
`nscr`, `pad`, `chute`, `ended`).
