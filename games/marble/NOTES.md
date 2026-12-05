# Marble Labyrinth — iteration notes

## Round 10 (full-playthrough polish + MIRROR GLASS)

### The 10 worst things I could see at the start of the round
1. **The bottom-left HUD was two floating dark rectangles.** The SPEED word was
   painted *inside* the dial face on top of the needle, and the tilt dial was a
   13px grey dot on a grey plate. Two unattached boxes, one of them unreadable.
2. **The hint note repeated the board name** that was already the title of the
   plate directly above it ("First Roll — tilt to roll — …").
3. **The marble left no visible mark.** The only rolling VFX was an *additive*
   glow, which on lit varnished wood is invisible — the plate looked dead while
   you played and you could not read your own line.
4. **The goal cup read as a flat brass plate.** A lathed collar seen from a 57°
   camera has no depth cue; the one object the game is about had none.
5. **No new mechanic since round 8's mortar.** Coils are a static field: nothing
   to switch, no chain, and the BFS bot cannot use them, so 42-44 had never been
   played start-to-finish by anything.
6. **Board 45/46 did not exist** — the catalogue stopped at 44 and the last three
   rounds had all been "one more coil board".
7. **The score box starts at 2,058 on a fresh board** with nothing on screen that
   says what it is or that it is draining.
8. **Nothing on the desk ever moves or reacts** — a spare-board stack and a pencil
   that read as debris and stay debris through a crash.
9. **The mirrored/reversed state would have been invisible** if I had shipped the
   mechanic without a HUD state: reversed controls you cannot see are just bugs.
10. **`info()` returns `goal` twice** and the win panel happily prints
    `time 0.00 · best 0.00` for an impossible run — small, but it is the panel
    everybody sees.

### What changed
**NEW MECHANIC — mirror glass** (a zone type, `zones:[{type:"mirror"}]`). A sheet
of violet looking-glass let into the plate: while the marble is on it (plus a
0.55 s linger) **the board answers the tilt backwards** — press D and it tips
left. Painted as real glass: a hard lit horizon down the middle, vertical
smears, and doubled arrows so you can read the crossing before you commit. Grip
is normal, so it is a place you *cross with speed*, not live in.
It is fed by the existing zone system, so it stacks safely with every other
piece, and the state is impossible to miss: a violet rim flash, a violet
instrument console with a violet bubble, a pulsing **MIRROR** chip in the timer
box, and a "MIRRORED — your hands are reversed" toast on entry.

**Two new boards, all open from the grid (46 boards, no locks).**
- **45 The Looking Glass** — teaches the pane. Two shelves force one route: down
  the right gap, straight through a 2-cell-deep pane, then back left along the
  bottom. One hole sits *in* the glass; a bumper waits in the bottom lane; two
  gems, one in each far corner.
- **46 Hall of Mirrors** — harder by construction. Three strips joined only by a
  one-cell gap in each shelf, and a pane running the full width of the middle
  strip, so **every lap crosses the glass twice in both directions**. The cup is
  sealed until all four corner gems are yours, which is four forced crossings.

**HUD rebuilt.** `#tiltBox` + `#speedBox` are now one riveted brass console:
a bigger spirit level whose bubble travels the whole graded well, the speed dial
with its tick ring, and the digital readout in its own window BESIDE the dial so
it can never sit on the needle. Every label is engraved on the plate.
**Rolling dust.** A second, *non-additive* sprite pool of warm sawdust puffs,
thrown off the contact patch backwards along the direction of travel (rate
scales with speed) and off wall feet on every real knock — the plate now shows
where you have been. **The cup** gained a polished torus rim and a dark inner
sleeve, so it casts a shadow into its own throat and reads as a cup.

### Verified with shot.mjs
- `window.__M.sweep()` — **46 boards, 0 errors**.
- Mirror measured, not assumed: on board 45 the marble is parked on the pane,
  **KeyD held**, `info().tilt.z = +0.182` (unmirrored it is `-0.182`). The whole
  mirrored HUD state screenshotted (violet console, chip, toast, board tipped
  the wrong way).
- Level grid re-fitted and screenshotted at **1280x720 and 1024x700 with 46
  cards** — four rows, nothing clipped, no locks, medal pips visible.
- Every screenshot round: no console errors, `fps 60` in `info()`.

### Still weak (honest list for round 11)
- **The pane is a rectangle you can see the edge of.** It has no *entry* event on
  the plate — a shimmer that runs along the horizon when you touch it would sell
  it. And it never combines with a second idea (a pane that flips on a period, or
  a pane over a pit).
- **Boards 45/46 are argued solvable by hand, not by a bot.** The BFS bot does
  not model zones, and it is weak enough that it could not finish board 1 in 45 s
  either — nobody has autopilot-played a win in several rounds.
- **The desk is still three props in the dark** and still never reacts to a crash.
- **The score box is still unexplained** (item 7 above is untouched): it needs a
  label that says what drains, or a small "-12/s" tell.
- **The win panel still prints `time 0.00 · best 0.00`** for a synthetic win, and
  the medals do not pop one by one.
- **The mirror pane is the only cool colour on the board.** It is meant to stand
  out, but at full saturation it is the loudest thing on boards 45/46 and it
  fights the cup for attention.
- **The instruments are fixed but the top-right box is not**: nine-round-old dark
  plate, five chips that appear and disappear with no order.
- **Board 1 still opens in the far corner** and the first shelf gap is still not
  announced.
- **No audio identity for the pane** — entry uses `warn`, there is no sustained
  shimmer while you are on the glass.

---

## Earlier rounds (condensed)
- **R9** magnet coils (`coils`, pull/push, painted field diagrams, timed periods),
  three medals per board (gold time / gem sweep / flawless) + pips on cards, live
  draining score in the timer box, camera margins 0.90→0.955, boards 42-44.
- **R8** mortars (a fixed parabola that owns the marble), boards 39-41, quieter
  overlays, camera follows the marble.
- **R7** the goal became an inlaid rosette with a light shaft; hint panel folded
  into the objective plate; toast moved off the board.
- **R6** camera follow + counter-shift so the tilt reads; speed gauge shrunk to
  the bottom-left cluster; level grid became a centred wrapping flex row solved
  to fit the window.
- **R5** ice/mud/pit textures repainted at real opacity; the steel rule became
  brass; board names allowed to wrap.
- **R4** pits, bridges, one-way gates, wardens, wreckers, conveyors; the first
  sealed-cup boards.
- **R3** bumpers, spinners, movers, ice, mud, gems, combos, floating score, Web
  Audio roll/click/hum, skins.
- **R1-2** the toy itself: varnished plate, brass tray, PMREM room environment,
  hand-written tilt physics, holes and falls, level select, best times, medals of
  star ranks.
