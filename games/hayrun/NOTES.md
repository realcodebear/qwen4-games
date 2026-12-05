# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** campaign: contracts (quota + clock + load), score/combo, stars + best score in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge, landmarks.
**R5-R7** score/star bug fixed, camera pulled back and re-framed twice, art direction pass.
**R8-R9** content: 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a
real air state, 12-card menu; checkpoint gates with a perfect line + streak multiplier,
low-poly canopies with camera dissolve, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower, game feel (handbrake became a real drift, steering
retuned, verge assist, road widened, skid marks, drift FX, gate HUD pill), art pass.
**R13** windfall bales, bulls, farm barriers, 4 new contracts (16 / 48 stars), 8 gates, fixed a
real `hide is not defined` crash, intro tips turned into a queue.
**R15** geometric gate fade, camera re-framed (boom 26.5 m), BACK ON THE LANE chevron, WINCH,
real pause, water shader fixed, sky haze/cirrus, ranks earned on the lane, tips re-stacked.
**R16** 3-2-1-GO countdown, gate arch dissolves as a whole and early, OFF ROAD threshold 8.5 m,
HUD decluttered, pale gravel lane edges, milestone posts sunk, a real loss card.
**R17** camera no longer cranes over canopies, a 2048 px world-aligned macro map, ground palette
rebuilt, exposure/fog/hills re-balanced, the right edge became one instrument column, messages
moved to the left gutter, the arch got timber mass.
**R18** NEW MODE HAY RUSH (time attack, virtual 19th level), NEW HAZARD flooded fords, 2 more
contracts (18 / 54 stars), gates avoid fords, prize beacons fade when you drive through them,
the menu grid went to 5 columns so 18 cards + the mode strip still fit.

## Round 19 - focus: FUN AND DEPTH (goals, mastery, rewards)

### The 10 worst problems I could see after playing 8+ screenshots
1. **No layouts you can ever learn.** The hazard scatter ran off one global RNG stream that was
   never re-seeded, so contract 7 was a different road every attempt. Nothing could be
   memorised, so "one more try" was a lottery ticket, not a skill run.
2. **The clock never bit.** Every contract carried ~2:00-2:15 for a ~75 s run, so time was
   never the pressure and a gate paying +2.5 s was worth nothing. No tension until the last
   20 seconds, which is also when nothing can be done about it.
3. **Late contracts silently lose most of their content.** `spot()` demanded 21 m of clear road
   for every object and *dropped* whatever did not fit: the finale asks for 6 windfall bales and
   was measurably placing **1**. Contracts 13-18 were far emptier than their cards claim, so the
   difficulty curve flattened exactly where it should have peaked.
4. **No goals besides "get to the barn".** One objective, one number, for 19 modes. Nothing to
   aim at inside a run, so a delivered contract has no reason to be played again.
5. **Only a high score to chase.** Stars cap at 3 and the score plateaus; there is no second
   metric, no record to beat, nothing that makes run 12 different from run 3.
6. **The menu could not tell you what a contract was about** beyond a name and a bale count.
7. **A "keep it clean" objective that opens the screen already BROKEN** reads as a bug and as
   punishment for something you have not done yet (found while testing my own job chips).
8. **Warp/test finishes wrote a 0:01 track record** into the save (found in testing).
9. Camera is still so close the load owns the bottom third and hides the near lane; gate posts
   and barrier arms still cut across the frame (carry-over, R15/16/17).
10. Near-field grass is still texture only and the crop fields still have hard rectangular edges
    (carry-over from R17).

### What changed (this round)
- **SIDE JOBS - two bonus objectives on every contract.** A new wood panel under HAY LOAD lists
  them all run; each pays **+400** the instant it is satisfied (green burst, chime, "JOB DONE"
  float, chip pops), and the result card gets a `Side jobs n / 2 (+800)` row. Pool of 10, picked
  deterministically from the level seed and filtered by what the contract actually contains:
  *keep* jobs (not one bale off / stay on the lane - green while it holds, crossed out red with
  a toast the moment it breaks), *grow* jobs (clean combo x3 - earned once, kept) and *get* jobs
  (clear N gates, N perfect lines, N windfalls, bag a golden bale, big air 1.2 s, pass a lorry
  close, reach 50 km/h). New trackers feed them: `offTotal`, `maxCombo`, `bestAir`,
  `nearMisses`, `topSpd`. The selected contract's jobs are also shown as chips in the menu above
  the START button, so you know the goal before you drive.
- **LEARNABLE LAYOUTS.** `levelSeed(i)` re-seeds the RNG at the top of every `placeHazards`
  (and in the menu preview), so mud, logs, rocks, cattle, fords, windfalls, bulls, barriers,
  kickers and the gate arches land in **exactly the same places every attempt** - verified: two
  restarts of contract 7 return byte-identical hazard coordinates. Cosmetic randomness (particles,
  shake) is re-seeded from the clock straight after, so nothing else changed.
- **TRACK RECORDS.** `SAVE.bt[i]` (old saves load unchanged) keeps the fastest *time* per
  contract. The card says `NEW TRACK RECORD 1:14` / `NEW BEST SCORE · NEW TRACK RECORD`, the fail
  line quotes the record, and the menu card shows `best 4820 · 1:14`. Guarded by
  `elapsed > 25 && roadProg > 0.9` so a warp or a test can never write a fake record.
- **CONTENT RESTORED (problem 3).** `spot()` gained a relaxed second pass at 13 m; pickups ask
  for it. Contract 16 now places 6/6 windfalls (was 1/6), 6 mud, 5 logs; contract 18 places
  5/5 fords, 5 windfalls, 2 bulls. The late game is finally as dense as its card says.
- **DIFFICULTY CURVE.** `TIME_CURVE` replaces the flat two-minute clock: 2:04 on contract 1 down
  to 1:48 on the storm nights (~1.4x par, plus the +2.5 s a gate pays), so the gate economy now
  decides the run instead of the last ten seconds.
- **Fixed problems 6, 7 and 8** above.

### Verified
Menu with side-job chips -> contract 1 driven (both jobs ticked green, +400 each) -> contract 4
and 16 started -> contract 3 warped to the barn -> win card with the Side jobs row and the record
line -> Hay Rush with jobs active -> two restarts of the same contract return identical hazard
layouts. **Zero console errors on every run** (`#all` and a fresh save).

### Still weak (start the next round here)
- **Still ONE route.** 18 contracts and the rush all use the same 866 m lane. Now that the
  layouts are fixed and learnable, a real second track (or a looped lap mode) is both the biggest
  remaining gap and, with a seeded scatter, no longer as scary as it was.
- **The side jobs are not yet tuned.** Two of the ten are nearly free (reach 50 km/h, and
  "not one bale off" on an easy contract), and the pay is a flat +400 regardless of difficulty.
  They need per-job pay and a difficulty gate; a "both jobs" bonus on top would close the loop.
- **The jobs are hidden behind the load panel**, top-left, where the eye is not; a tick-up moment
  deserves a bigger beat than a chip popping.
- **Camera still too close/low** (problem 9, untouched for four rounds): the load hides the near
  lane and gate posts still slice through the frame.
- **Near-field grass is still texture only**; crop fields still have hard rectangular edges.
- **Hay Rush still has one difficulty** - no tiers, no ghost, no per-gate splits.
- **Sound has never been heard by a human**; perf only verified in headless Chrome.
