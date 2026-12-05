# Marble Labyrinth — iteration notes

## Round 16 (bugs, controls, camera and game feel)

### The 10 worst things I saw when I started this round
1. **THE FRAME WAS WRONG.** The camera fit only measured the tray lying flat.
   Tilt 10° and a corner lifts 1.3 world units, so the near rail slid off the
   bottom of the screen *exactly when the player was doing the one thing the
   game is about*. Every tilt shot had a rail cut off.
2. **The marble would not stop.** Measured on the old build: 0.9 s to reach
   speed, then **1.7 s of coasting after you let go of the keys**. A tap threw
   you two cells. That single number is most of "this feels janky".
3. **Gems needed surgical precision.** The test bot orbited a gem on board 1
   for 28 seconds without collecting it — it hovered 0.6-0.7 out of a 0.54
   pickup radius. A player would feel the same thing.
4. **Speed had no texture.** The only dust in the game came off a wall knock,
   so at 9 u/s the board looked as dead as at 0. The speed streak fired above
   6.2 u/s, which the ball barely ever reached.
5. **The player's marble was the least visible object on the board** — the
   "you are here" lamp was 0.13-0.29 opacity on a lit maple plate.
6. **The HUD printed noise where the eye lands.** A five-line 8px economy note
   sat directly under the live score, and the star target appeared twice
   ("3★ UNDER 17S" + "★★★") with no live indication of progress.
7. **Board 1's 3★ gate (18 s) had never been run by anything.** The bot needs
   20 s just to reach the gem. The first board gated the first minute.
8. **The camera lagged a fixed beat behind the ball**, so at speed the corridor
   you were about to enter was off the edge of the frame.
9. **The follow was tuned for a flat board.** Combined with (1) it made the
   clipping worse on every aspect.
10. **Two mechanics still had no feedback of their own** (notch, warden) and
    there had been no new board in the cabinet since round 15.

### What changed
**THE FRAME (1, 9).** `FIT_PTS` now also projects every tray corner at full tilt
on both axes (6 tilt combinations × 4 corners) and the fit runs against a real
margin (0.945/0.935 at 16:9, 0.90/0.92 narrow). The tray is fully on screen at
every tilt at every aspect — verified at 1280×720 and 900×600.

**THE BRAKE (2).** `stepBall` adds up to +3.6 of rolling drag when no key is
held, the board is flat, and it is not a swell/mirror board. Coast time dropped
from 1.7 s to ~0.55 s (re-measured with the same probe). Tilted boards and
rolling decks are untouched, so no line that needed momentum lost it.

**LOOK-AHEAD (8).** The camera now leans into the ball's velocity (±1.5 world
units, 2.6/s smoothing) on top of the position follow, and the follow itself is
slightly reduced. A fast line now reads as a fast line.

**PICKUP MAGNET (3).** Gems, checkpoint pins, keys and the next waypoint draw
the ball in over their last cell (1.30/1.05 radius, 6-9 u/s²). The gem radius
went 0.54 → 0.62. The bot now collects on the first pass, on every board.

**ROLL DUST + SMEAR (4, 5).** Every surface throws its own stuff off the back
of the ball — sawdust off varnish, ice glitter, mud clods — every 50 ms above
1.4 u/s, and a soft additive smear above 4.4 u/s. Trail sprites are bigger and
shorter so they overlap into a smear instead of a dotted line. The you-are-here
lamp is now 0.26-0.60 and grows with speed.

**HUD (6).** The economy note is gone. In its place is a **par bar**: a live
fill with brass ticks at the 3★ and 2★ thresholds, coloured green → amber →
red, plus a one-line verdict ("on pace for 3★" / "3★ lost · 2★ under 45s").
Updated every frame.

**Board 1 (7).** 3★ moved 18 s → 26 s, 2★ 34 s → 45 s.

**Tilt attack** 34 → 52 /s — the plate answers the key in ~60 ms.

**Two new boards, both open from the grid (60 total):**
- **59 The Sorting Line** — the first board where the FLOOR is the player: two
  full-width conveyors running opposite ways, and a tipping plank (the second
  one notched) in each half. You cross with a speed you did not choose.
- **60 Crossfire** — the new hardest. The plate is cut into three bands by two
  shelves with narrow doors, and **two** crusher bars rake the middle — one
  along z, one along x — so the middle is a grid of danger, not a line. The
  outer ring is safe and leads nowhere.

### Verified with shot.mjs
- `__M.sweep()`: **60 boards, 0 errors.** No console errors on any shot this
  round: menu at 1280×720 and 900×600, board 1 played with the keys, tilt held
  both ways, speed run, gem magnet, win panel, pause, boards 59 and 60 rolled.
- Physics probe (page eval, 150 ms samples): accel 0→8.5 u/s in 1.67 s
  (unchanged), stop 1.7 s → 0.55 s.
- Grid at 60 cards fits 1280×720 and 900×600 with nothing cut off.

### Still weak (honest list for round 17)
- **Star thresholds are still mostly guesses.** Only board 1 was touched, and
  by eye. 2-59 have never been timed by anything that could beat them. This has
  been the #1 unresolved item since R11 — please actually measure and commit.
- **The test bot cannot beat a belt or a sweeper.** It walked into board 59's
  leftward conveyor and pinned itself on the wall for 16 s, and it cannot read
  board 60's bars at all. Every "solvable" claim for 59/60 is still argued from
  the geometry, not driven. A belt-aware / phase-aware bot is the only way to
  earn that claim.
- **Board 60 may be unfairly lethal.** Two crossing bars plus a pinch rule can
  kill you with no frame of warning in the door columns. It needs a telegraph
  (a painted beat, or a bar that slows at the ends) before it is fair.
- **The notch still has no feedback** — no CLICK into the cradle, no cool
  emissive when it rests. Open since R15.
- **The warden is still a plain black ball** — the least-designed prop on the
  board. Open since R15.
- **Seesaw pits are still one cell deep**, so the chasm reads as a slot from a
  low camera angle. Open since R15.
- **No ghost/replay of the best run.** Open since R15.
- **The `#scoreNote` removal left the timer box slightly bottom-heavy** — the
  par bar and "drops 0" are now the last two rows and the spacing between them
  is loose.
- **A single bright white blob appeared once** near the tray's front-left corner
  in one frame of a 45 s bot run and I could not reproduce it. Probably a
  mis-scaled additive sprite; worth a hunt.
- **The grid's last row is 12 of 15** (60 boards) — cosmetic.

### Earlier rounds (condensed)
- **R15** board 1 rebuilt, THE NOTCH, boards 56-58, tray follows the plate,
  card text fixes, skim goal, stack grounded.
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
