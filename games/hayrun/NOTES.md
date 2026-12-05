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
**R5** fixed the runaway score / invisible stars bug, rebuilt the night contract and the river,
pulled the camera back, re-textured bales/road/grass, wooden toast pill, menu fixes.
**R6** golden bales, camera re-framed, lit-tinted grass, distance score, new delivery crane camera,
fail-card time, clocks loosened, start swoop, load feedback.
**R7** art direction: lit grass, higher-contrast lighting, contact shadows, de-neonised ground,
wider tree palette, 3-depth horizon, unified HUD panel, soft night beam.
**R8** content: 4 new contracts (12 total / 36 stars), sheep flocks, oncoming lorries, jump
kickers with a real air state, ramp readability, bounce light + softer grade, 12-card menu.
**R9** FUN: checkpoint gates with a perfect line + streak multiplier, trees rebuilt as low-poly
canopies, canopy dissolve around the camera, S/A/B/C ranks, gates in the result card,
night headlight readability, speed lines + tyre screech.
**R10** camera pulled closer/lower, brighter night sun, softer grade, ramp + air polish.
**R11** game feel: handbrake became a real drift, steering retuned, verge assist, road widened,
physics retuned, camera re-framed, first gate at 40 m, skid marks, drift FX, gate HUD pill,
outlined score pops, shrub hedgerows, dropped-bale recovery banner.
**R12** art direction: ground palette + 3 octaves of drift, river became a real water shader,
light shaping (hemi 0.52, warm sun), fog/atmospheric depth, foliage separated from grass,
crop fields toned down, oak gate banner that fades as the camera crosses it, wooden HUD,
night lifted back up.

## Round 13 - focus: NEW CONTENT

### The 10 worst problems, found by playing 16 screenshots
1. **Nothing new since R8.** Twelve contracts, eight obstacle types, one 866 m lane. The lane
   had not gained an idea in four rounds; contracts 9-12 were the same objects in a new sky.
2. **Nothing to reach for.** The only collectible was the rare golden bale, and with a full
   trailer (the normal case) it was dead decoration. No pickup loop, no reason to swerve off-line.
3. **No enemy.** Cattle and sheep were passive scenery that always fled. Nothing ever came at
   the player, so there was no fear and no skill expression.
4. **Nothing changes over time.** Every hazard is static; there was no timing test anywhere.
5. **A real crash bug: `hide is not defined`.** `updateHazards` called `hide()` (a local of
   `placeHazards`) when a lorry ran off the end of the route - a ReferenceError thrown every
   frame on contracts 11/12 (and any new traffic level) in the last 150 m. It broke the run.
6. **The intro tip was a wall of text.** A 3-second, 20 px, two-line block across the middle of
   the screen listing every mechanic, on every contract, exactly when you want to drive.
7. **Only 6 checkpoints could exist** (`GATE_N = 6`) although the late contracts wanted 8.
8. **Tree shadows were still oil smears** (carried since R11) - full-strength near-black.
9. **Speed lines read as white scratches** across a sunny frame (max opacity 0.9, hard 2.6 px
   white strokes).
10. **The mute button was still a plain grey sticker** in the corner despite R12 claiming it
    was oak, and the windfall/HUD text I added first did not show at all because `display:''`
    reverts to the CSS `display:none`.

### What changed (content)
- **WINDFALL BALES - a new collectible mechanic.** Loose round bales lie across the lane (some
  on the verge as a detour). Drive through one under 13 m/s and it is scooped onto the trailer:
  +150/+200/+250 score, **+3 s**, a straw burst, a chime, and one more bale for the barn.
  Floating spinning gold diamond + pulsing ring + a soft beam so it reads from 60 m and at
  night. New HUD counter `WINDFALLS 0/4` (turns green when all are collected) and a row in the
  result card. Pool of 6, `stray: n` per contract.
- **BULLS - the first hazard that attacks you.** A built-from-boxes bull (hump, horns, hooves,
  rope) grazes in the field. Within 30 m it rears, snorts, paws dust and **charges straight at
  you at 13.5 m/s**; legs animate, dust trails behind it. Hit = hard crash, bales jolt, it
  peels off. **Counter-play: sound the horn (H) within 45 m and it turns aside (+150, "BULL
  TURNED")** - the horn finally has a use beyond the sheep.
- **FARM BARRIERS - the first timed obstacle.** An oak post on the verge with a red/white
  striped arm and an amber lamp. 6.4 s cycle: lamp flashes, arm drops across the lane, holds,
  lifts. A real segment hit test (not a circle) so you can scrape the tip. Smacking it flings
  the arm open, splinters painted chips, kills the combo and costs speed. `barriers: n`.
- **Four new contracts (16 total / 48 stars):** 13 *Straw in the Wind* (windfalls + dusk),
  14 *The Bull Field* (3 bulls, sheep, kickers), 15 *Half Past Closing* (3 barriers, windfalls,
  a bull, rain, 8 gates), 16 *Harvest Festival* (finale: night storm, 3 bulls, 3 barriers,
  6 windfalls, 6 sheep, 4 kickers, 2 lorries).
- **8 checkpoint gates** (`GATE_N` 6 -> 8) and the new contracts ask for 7-8 of them.

### What changed (fixes)
- Fixed the `hide is not defined` crash (inlined the truck recycle).
- Intro tips are now a queue: at most two lines, one at a time, 2.2 s each, and only the ideas
  that are genuinely new on THIS contract; the generic gate tip shows once ever.
- `sun.shadow.intensity = 0.62` so canopy shadows are grey shapes, not black spills.
- Speed lines: half the strength, thinner, warmer, and they only start above 55 % of top speed.
- Windfall HUD element uses `display:block` (the `''` reset made it invisible forever).
- Bull materials lightened from near-black to readable brown; barrier up-angle cut to 1.0 rad
  so the raised arm no longer runs off the top of the frame.

### Still weak (start the next round here)
- **Still ONE route.** Sixteen contracts on the same 866 m lane - this is still the biggest gap
  and it needs a second track (a second curve + road mesh + scenery set) or a lap/gauntlet mode.
- **Still one mode.** No time attack / endless / challenge mode; nothing to do after 48 stars.
- **The bulls are hard to see** at 40 m (a brown blob on green) and they charge from a standstill
  in a straight line - they need a tell (a dust plume, a red dust cloud, a minimap ping) and a
  slight lead on the player.
- **Windfall bales are still small** on a wide lane; the gold diamond helps but a bigger marker
  or a lane-wide painted band would read better.
- **The gate perfect-line patch** is still low contrast at distance (carried from R11/R12).
- **Tree shadows** are softer now but still long and detached-looking.
- **The near-field meadow is still printed** (no blade geometry beyond the verge bank).
- **The sky is the weakest layer**: flat pale wash, chunky low clouds (carried from R12).
- **Sound has never been heard by a human**, and perf is only verified in headless Chrome.
- The trailer is still not pulled back by the verge assist (carried from R11).
