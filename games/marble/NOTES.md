# Marble Labyrinth — iteration notes

## Round 15 (full-playthrough polish: start → win → restart, every rough edge)

### The 10 worst things at the start of the round
1. **Board 1 was still the hardest thing in the first 10 seconds** (open since
   R12): start cell hugged a hole and both shelf gaps were 3 cells wide.
2. **Grid cards lied**: "55s cap" ran into the best time as "555 cap41.00",
   and long single words were clipped by the flex name box ("Counterweights"
   read as "ounterweights").
3. **The tray never moved with the plate** (open since R11) — at full tilt a
   dark wedge opened under the near rail.
4. **The spare-board stack still read as a floating dark slab** (open R11/R14).
5. **The seesaw was half a mechanic**: no sound under load, no way to rest
   mid-crossing, so it was a dare, not a puzzle.
6. **The skim had no HUD presence**: the chip only lit on a chain and the
   toast fired once ever; there was no goal attached to skims.
7. **No sealed-cup board had ever been won by anything** — the test bot
   ignored gems entirely, so 34/46/48/50/53/55 were argued-solvable only.
8. **The bot dropped constantly** because its BFS walked hole-adjacent cells.
9. **Board 58's start (when I first added it) was inside a sealed wall
   pocket** — proof that new boards need a real solvability check, not a
   sweep-only check (sweep only catches throws).
10. **Star thresholds everywhere are suspect** — nobody has measured since
    R11 and the skim changed every optimal line.

### What changed
**Board 1 rebuilt**: shelves now reach the walls (two 5-cell doors,
alternating sides), the only holes are the three in the middle band, plus a
gem in the far corner and a checkpoint pin in the middle row. Bot: 0 drops
over 25 s, 3 stars still earnable.

**New mechanic — THE NOTCH.** `seesaws:[{..., notch:true}]`: a brass cradle
wedge under the pivot; stand within 20 % of the middle and the plank settles
LEVEL. The middle of a notched plank is now a place to WAIT — which turns
crossings into timing puzzles instead of dares. A loaded plank also CREAKS
(new `SFX.creak`, throttled, quiet).

**Three new boards, all open from the grid (58 total):**
- **56 Frost Plank** — ice column with no brakes feeding two chasm planks;
  the second carries the notch. Ice × seesaw is the fresh idea.
- **57 High Wire** — the notch as the puzzle: notched plank over a chasm,
  warden on a fixed rhythm below, 3 gems sealing the cup.
- **58 The Reckoning** — finale: jaws on the one-cell chute to the cup,
  plain seesaw with a gem ON the plank, pinball apron, 3 sealed-cup gems.
  (Fixed after testing: start and one gem were in sealed wall pockets.)

**Shot.mjs bot upgraded (test tooling)**: two-pass BFS that prefers routes
with a cell of clearance from every hole, and a GEM-SEEKING mode — it now
chases the nearest live gem before the goal (`info()` exposes `gemPos`).
It collected a gem and lit the pin on 56 in testing.

**Tray follows the plate** at 0.62× tilt (with 0.10 of slack) — the seam
stays closed at full lean, at every aspect.

**Cards fixed**: name box is grid-centred with `overflow-wrap:anywhere`
(no clipped first letter); the "55s cap" token is its own bordered token
with real spacing, so "555 cap41.00" is gone. Grid fits 58 cards at
1280×720 and 900×600, nothing cut off.

**Skim now has a goal**: the combo chip shows `x4 · 6 skims` live from the
first skim, and 5 skims in one run pays a "RIM RUNNER +275" bonus with a
toast and chime.

**Stack grounded**: contact-shadow blob on the desk plus a small warm glint
light — it reads as a stack lying on the bench now.

### Verified with shot.mjs
- `__M.sweep()`: 58 boards, 0 errors. No console errors on ANY shot this
  round: start screen, board 1 (built + 25 s bot), boards 56/57/58 played by
  the bot, win panel, pause panel, grid at 1280×720 and 900×600.
- Win panel (tp-cheat on board 1): 3 stars, medals, Next/Replay/Levels all
  correct. Pause panel correct.

### Still weak (honest list for round 16)
- **Star thresholds are still unmeasured.** 54/55/56/57/58 are guesses; the
  bot now collects gems, so a measured pass is finally possible — nobody has
  done it. Do it and commit the numbers.
- **The bot still cannot WIN a sealed board** (it hoovers near gems: on 58 it
  parked at the gem cell without always collecting). Gem pickup needs a
  slower-approach waypoint or the bot needs to slow near the target.
- **Board 58 has never been completed by anything** — only pathed. Its three
  gems (apron corner, middle band, on the plank) are argued-solvable.
- **The notch has no feedback of its own**: no sound when the plank CLICKS
  into the cradle, no visual when it rests (emissive could go cool/level).
- **The warden is a plain black ball** — the least-designed prop on the
  board; it needs eyes/a lamp/a trail to read as a hazard.
- **No ghost/replay of the best run** and no per-board personal-best line.
- **Seesaw pits are still one cell deep** — the chasm reads as a slot from a
  low camera angle.
- **Skim counter is per-run only** — no best-chain saved to localStorage.
- **The grid's last row is 6 of 13** (58 boards); cosmetic.
- **`__M.mock()` pips**: fine now that spacing is fixed, but the mock still
  fabricates gem counts; a `mockReal()` from measured data would be honest.

### Earlier rounds (condensed)
- **R14** skim (rim-run payday), seesaws, boards 54-55, bench props, camera
  aspect fit.
- **R13** flippers, boards 51-53, the whole-cabinet finale.
- **R12** three-value light split, ice/mirror repaint, THE SWELL, 49-50.
- **R11** drive/drag, the vise, 47-48, bench rattle, medals one at a time.
- **R10** mirror glass, brass console, non-additive dust, cup rim, 45-46.
- **R9** magnet coils, 3 medals + pips, live score, 42-44.
- **R8** mortars, quieter overlays, camera follow, 39-41.
- **R7** rosette goal + light shaft. **R6** camera follow, grid fit.
- **R5** zone textures at real opacity, brass rule.
- **R4** pits, bridges, gates, wardens, wreckers, conveyors, sealed cups.
- **R3** bumpers, spinners, movers, ice, mud, gems, combos, audio, skins.
- **R1-2** the toy: plate, tray, PMREM env, tilt physics, holes, level select.
