# Marble Labyrinth — iteration notes

## Round 18 (new enemy: THE HOUND, boards 63-65, camera squareness, card text)

### The 10 worst things I saw when I started this round
1. **The tray sheared in frame.** Tilt on both axes + the follow drift moved the
   camera far enough that the board READ as rolled in plane — the one thing the
   camera must never do in a tilt game. Two shots of the same board looked like
   two different toys.
2. **No enemy in the cabinet was alive.** 62 boards, every obstacle on a schedule
   (warden lane, sweeper beat, arm rotation). Nothing reacted to the player, so
   every board was a clock puzzle, not a game.
3. **The level grid ellipsed names.** "The Pinwhee", "The Sortin", "The Broadsid",
   "Counterweight" — boards the player had not earned yet were unreadable.
4. **Board 1's 3★ gate (26 s) is still a guess** and the shot-bot could not finish
   the board in 45 s of driving.
5. **The white blob** on the left brass rim (open since R16) was still there.
6. **Star thresholds for 2-62 have never been measured by anything.**
7. **The notch still has no CLICK / cool emissive feedback** (open since R15).
8. **The seesaw pits are still one cell deep** (open since R15).
9. **No ghost/replay of the best run** (open since R15).
10. **The grid's last row is 14 of 16** and the level thumbnails do not show the
    newest mechanics, so a board's danger is invisible until you play it.

### What changed
**THE HOUND — a new enemy type (2, 10).** `hounds: [{x,z,speed,leash}]`. An iron
ball on a chain: while the marble is inside its leash it walks straight at it, and
outside the leash it amble home. It is painted a **dashed ring** on the plate (the
dashes outside the tray are simply not painted, so a 7-unit chain cannot throw a
stray arc across the desk), the ring and its floor glow pulse brighter the moment
it is hunting, its eye turns to face where it is going, and it **stuns itself for
0.5 s after a body check** so a fast marble slips past instead of being juggled.
Its body check is softer than a warden's but carries its momentum. This is the
first mechanic where the answer is geometry and speed rather than timing.

**Three new boards, all open from the grid (65 total):**
- **63 The Kennel** — two shelves split the plate into three bands and two hounds
  patrol the middle. Outside is the safe long way, through the dogs is the fast way.
- **64 The Long Yard** — the old conveyor mechanic against the new one: a cross of
  belts through the middle, the cup SEALED until the three corner gems are yours,
  and two hounds that cross the belts at will.
- **65 The Round Yard** — the finale. Board 61's orbiting cup over a chasm ring,
  but the enemy is one hound on a chain the length of the whole ring, so standing
  still to wait for the cup is death.

**THE FRAME (1).** The tilt counter-shift is halved (2.4/2.0 → 1.2/1.0) and the
look-ahead lead is capped at 0.9 instead of 1.5. The near rail still slides against
the far rail — that is what makes the tilt read — but the tray is square in the
frame at every tilt and speed (re-shot: the same board now looks like the same toy).

**CARD TEXT (3).** `.lv .t` pins `white-space:normal`, wraps to three lines and
never ellipses. Verified at 1280×720 and 900×600: every one of the 65 names is
fully readable and nothing is cut off the edges of the grid.

### Verified with shot.mjs
- `__M.sweep()`: **65 boards, 0 errors.** No console errors on any shot this round
  (menu at 1280×720 and 900×600, board 1 played with the keys, boards 63/64/65
  built and shot, a 45 s bot drive on board 63).
- Board 63 driven for 45 s by the shot-bot: **0 drops**, marble survives two
  hound contacts. Boards 64/65 verified geometrically (no cell is used twice) —
  see the honest list below.

### Still weak (honest list for round 19)
- **Boards 64 and 65 have never been COMPLETED by anything.** The shot-bot cannot
  read a hound: it walks into one, gets shoved, and wanders. 63 was survived, not
  beaten. A hound-aware bot (route around the dashed rings, or a leash-avoidance
  cost in its BFS) is the only way to earn "solvable" for the three new boards.
- **Star thresholds for 63-65 (46/84, 56/98, 58/102) are guesses**, as they are
  for 2-62. Nothing has ever timed a board end to end. This is the oldest open item.
- **The hound's leash ring is subtle at a glance.** It reads as painted decoration
  until it starts pulsing. It wants a short "it sees you" telegraph (an eye flash
  plus a rising tone) before the chase.
- **Hounds ignore walls.** They stop dead against a shelf instead of routing round
  it, which is a fair limitation but it means a good player can jail one. A
  greedy step-around would make them properly scary.
- **The white blob (5)** is still there. Raycast pinned it to the tray's inner rim
  at world (-7.6, 0.4, 2.0): a specular hit of the lamp spot on the brass coping,
  blown to white and bloomed. It is physically correct and it still looks like an
  artifact — the brass needs a slightly rougher top face, not less bloom.
- **The notch (7), the one-cell-deep seesaw pits (8), the best-run ghost (9)** are
  all still open from R15.
- **The level thumbnails do not draw hound leashes**, so boards 63-65 look like
  plain plates in the grid.
- **The grid's last row is 14 of 16** (65 boards) — cosmetic.

### Earlier rounds (condensed)
- **R17** plate/shelf value split inverted and fixed, low lamp for real shadows,
  warden repainted, orbit-cup board 61, three-arm board 62.
- **R16** the frame fitted at full tilt, the brake (1.7 s → 0.55 s coast), pickup
  magnet, roll dust + smear, the par bar, boards 59-60.
- **R15** board 1 rebuilt, THE NOTCH, boards 56-58, tray follows the plate.
- **R14** skim (rim-run payday), seesaws, boards 54-55, camera aspect fit.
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
