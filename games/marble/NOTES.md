# Marble Labyrinth — iteration notes

## Round 9 (NEW MECHANIC: the magnet coil + a medal chase)

### The 10 worst things I could see at the start of the round
1. **The frame was a quarter empty desk.** `fitCamera` kept a 10% margin on every
   side; on 16:9 that is a wide empty band left and right and the tray read as a
   stamp in a void rather than the subject.
2. **The toast banner sat at 26vh — dead centre of the plate.** It covered the top
   row of holes on half the boards, and on 43 it sat exactly on the new coil.
3. **No score existed until the end panel.** A gem was worth 220×chain and nothing
   on screen was counting, so the reward was invisible while you played.
4. **No reward chase beyond stars.** Five rounds running with the same single gate
   (beat the time). Nothing made you replay a board for fun.
5. **The coil-less last three rounds had one idea** (mortar = a teleport with a
   nice arc). No new skill expression since round 8.
6. **Loud overlays were louder than the cup**: hot-red bumper halos at 0.16, two
   `#ff5a24` kerbs at 0.5 on the crusher stroke, an orange hazard band and four
   white mortar tubes on board 41.
7. **The bottom-left instruments are still ugly** — the SPEED label sits on the
   arc, the TILT widget is a grey dot, both are generic dark panels.
8. **Board 42's first draft pinned the marble to the wall at spawn** (a push coil
   whose field contained the start pad).
9. **5 coils on one board stacked additive fields** into a smear that out-shone
   the goal — the first screenshot of board 44 was unreadable mush.
10. **The level grid had to be re-verified at 44 cards** and the thumbnails knew
    nothing about the new piece.

### What changed
**NEW MECHANIC — the magnet coil** (`coils:[{x,z,power,r,mode,period,phase}]`).
A cast-iron base sunk in the plate, three copper windings that spin while live, a
brass yoke and a glowing cap. `mode:"pull"` drags the marble in, `"push"` shoves
it out; `r` is the reach in cells and is **painted on the plate** as a field
diagram with arrowheads pointing in or out, plus a hard edge ring, so you can read
every coil on the board without rolling into one. Force peaks at the rim and dies
at the centre (it can never become a black hole), and the field brakes you slightly
— that brake is the control you are buying. A `period` makes the coil live for half
of every cycle, so it doubles as a timing gate. `SFX.coilOn()` is a rising electric
whine; iron-filing sparks stream along the field; entering the field is a distinct
event with its own sound.

**Three new boards, all open from the grid (44 boards, no locks).**
- **42 Iron Filings** — teaches the coil. Three lanes, two gaps each; a big pull
  coil sits on the straight shot to the cup with four holes just off the centreline
  to be curved *into*; a small push coil ahead of the spawn is a brake; a third
  pull coil helps you reach the far corner gem.
- **43 Polarity** — coils as a lock. The central chasm is crossed by a one-cell
  plank whose **both mouths are inside a push coil's field**: you cannot creep
  across, you arrive with speed, get shoved, arrive faster. The far coil is on a
  period. Sealed cup; one gem is on the plank itself.
- **44 The Dynamo** — the finale. Four coils ring the hub (two pull, two push) so
  every approach is bent somewhere else, a fifth on the hub shoves anything that
  gets near the cup, the cup orbits, a crusher rakes the top gem lane, four corner
  gems seal it.

**Medals — the new reward layer.** Three named medals per board, kept in
localStorage next to the time: **GOLD TIME** (beat the printed 3★), **GEM SWEEP**
(all gems; boards with no gems get **PAR TIME**) and **FLAWLESS** (no drops, ever —
new `f` flag on the save record). Three pips on every level card, a three-medal row
on the win panel, and a `n/132 MEDALS` counter in the menu. They never gate a board.

**Live score.** `SCORE` in the timer box updates every frame from the same
`scoreFor` the end panel uses, so the number **drains as the clock runs** and jumps
when a gem is taken. The reward is now on screen while you play.

**Composition and noise.** `fitCamera` margins 0.90/0.865 → 0.955/0.925 (the tray
now fills the frame; the follow offsets were cut 0.44/0.34 → 0.30/0.22 so it still
cannot clip). Toast moved to the empty strip above the tray. Bumper halo 0.16 →
0.09, crusher kerbs `#ff5a24`@0.5 → scorched brass @0.2, hazard band emissive
0.5 → 0.26, mortar tubes 0.22 → 0.14, coil fields only flare while the marble is
inside them. Win panel now says **"new best by 1.24s"**.

### Verified with shot.mjs
- `window.__M.sweep()` builds all 44 boards in one pass: **44 boards, 0 errors**.
- Board 42 played: the pull coil measurably drags a stationary marble (tp to
  (-2,0), no input, 0.7 units east in 1.4 s) — `info().pos`.
- Boards 43 and 44 screenshotted at spawn and mid-play; the coil models, field
  decals and the plank crossing all read at 1280x720.
- Level grid re-fitted and screenshotted at **1024x700 with 44 cards** (12 columns,
  nothing clipped, medal pips visible). Win panel with all three medals lit checked.

### Still weak (honest list for round 10)
- **The coil has no "off" switch and no chain.** It is a static field: nothing lets
  you *energise* a coil on purpose (a key, a lever, a marble sitting on a pad), and
  two coils never interact. A hand-cranked coil you switch with a checkpoint pad,
  or a coil pair you must ride as a slingshot chain, is the obvious depth.
- **Coils are still only argued solvable by hand** on 43/44 — the BFS bot cannot
  use them, so no autopilot has ever finished 39-44.
- **The instruments are untouched.** The SPEED label still sits on the arc, the
  TILT dial is still a grey dot, and the whole HUD is nine-round-old dark panels
  that are not art-directed like the board is.
- **The desk is still three props in the dark.** A wooden square and two sticks on
  the right read as debris; nothing in the room reacts to a crash and the props
  never move.
- **The goal cup still reads as a brass plate**, not a cup, from this camera — the
  one object the whole game is about is the least three-dimensional thing on it.
- **Gems in dark corners (44's top pair) are hard to find.** They need a small
  additive halo or a light of their own.
- **Board 1 still opens in the far corner** and the first shelf gap is not obvious.
- **No audio identity for the new board family**: the coil has one entry sound, no
  sustained hum while you are inside the field.
