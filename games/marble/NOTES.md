# Marble Labyrinth — iteration notes

## Round 3 (new content: conveyors, an enemy, swinging arms, checkpoints — 31 boards)

Round 2 was the art pass. This round was assigned **new content**, so the work is
four new systems, three new boards, and a rewrite of the fail loop — plus the ten
worst things visible in the screenshots.

### The 10 worst problems, all read off shot.mjs screenshots
1. **A drop flooded the whole viewport with red.** `#flash.bad` was a
   `rgba(206,28,12,.6)` wash over the entire window: board, HUD and maker's plate
   all went blood-colour for 0.4 s, hiding the drop marker you are meant to look at.
2. **Every pit was a flat black cut-out.** The shaft gradient put its bright lip in
   the top 2% of the texture — but the plate is 0.47 thick, so the top half unit of
   every chasm is hidden behind its own sawn edge. What you actually see starts 28%
   down, where that gradient was already `#22180c`. Boards 6, 13, 19, 22 and 26
   looked like the photograph had pieces missing out of it.
3. **Board 11 was unplayable.** Dark mode ran key at 8.5%, sky at 6% and the
   environment at 5%: the right half of the tray was genuinely invisible, so you
   could not see a wall you were about to hit.
4. **The win panel killed its own celebration.** `.screen` dims to
   `rgba(4,4,5,.86)`; the confetti was invisible behind it and the board went black.
5. **Level cards ate their own text.** "The Grand Cab…", "Grand Clockwo…",
   "KEY PLATES & SHU…" — `nowrap` + ellipsis on a 100 px card.
6. **A drop wiped the whole board — and on multi-marble boards it did not even
   happen.** The reset only fired when *no* marble was rolling, so if one of two
   fell while the other lived, the game sat there permanently one marble short and
   could never be won.
7. **The bench props cast no shadow.** The rack and the board stack sit at
   x = ±12–14 and the key light's shadow frustum was ±13, so they were outside it
   and read as flat paste-ons on an empty bench.
8. **The HUD was cluttered and floating.** The hint toast sat dead centre over the
   tray's own maker's plate; the speed gauge hung unattached in mid-air; the tilt
   dial was nearly invisible.
9. **The camera cropped the tray.** Drift is a pure translation (round 1), so every
   bit of it pushed a corner bracket off frame — visible on boards 13 and 20.
10. **Nothing in the game could come at you.** 28 static puzzles and timers: no
    adversary, no moving hazard to react to, no reason to be anywhere but the
    shortest line.

### What changed
**Fail loop rewritten.** A dropped marble now comes back instead of the board being
rebuilt: it respawns on the last **checkpoint pin** it lit if the board has any,
otherwise on its own start pad. Gems and lit rings stay collected, the clock keeps
running, and the lost clock is the penalty. That also kills the one-marble-short
soft-lock.

**New mechanic 1 — brass slat conveyors** (`belts`). A recessed channel of scrolling
machined slats with brass rails and a dark chevron decal per belt, so a still frame
still says which way the floor runs. Physics pulls the marble's velocity toward the
belt's surface speed at a fixed grip: riding one at 3.4 is ~8 u/s, fighting it is
~1 u/s. Slow, never impossible.

**New mechanic 2 — the Warden** (`wardens`). A 1.04-unit steel ball with a hot brass
equator, a red eye and a pulsing pool of light that rolls a painted patrol lane
(ping-pong or loop) and shoves you with its own velocity into the bounce — sparks,
hit-stop, shake and a "WARDEN!" callout.

**New mechanic 3 — wreckers** (`wreckers`). A brass post, a swinging arm and a
polished brass ball on a cable sweeping an arc over the board. Its reach is painted
on the plate as an inlaid bronze fan with a bright brass rim that flares as the ball
passes through the middle. Brass, not steel, so it is never mistaken for a warden.

**Checkpoint pins** (`checks`). A brass pin on a machined pad: dim amber until you
roll over it, then it lights green, pops and stays lit. HUD chip, level-card badge,
objective line and thumbnail all account for them.

**Three new boards, 28 → 31, each harder than the last:**
- **29 Slat Works** — two full-width conveyor bands running opposite ways with a dry
  row of stepping stones between them. Ride east, fight west.
- **30 The Warden** — a warden sweeping the whole middle lane plus a second working
  the goal approach, a short eastbound belt and two checkpoint pins.
- **31 Clockwork Fury** — the finale: two marbles, two wardens (one horizontal, one
  vertical), two swinging arms, a belt, two gems and both checkpoint pins.

**Ten fixes.** The flash is now a rim of colour at the edge of the frame only. The
shaft gradient's readable band moved down to 28%, the shaft is 1.7 deep not 2.0, and
every pit gets a real plank floor two units down. Dark mode runs key 20%, sky 30%,
environment 20% with a wider, softer lantern. `#done` uses a light scrim and the win
fires two confetti volleys, a ring and a gold flash. Card titles wrap to two lines.
The shadow frustum went to ±19 so the props cast. The hint moved to the left above
the tilt dial and the speed gauge got a mounting plate. Camera drift is clamped to a
third of its old amount.

**Level grid solved by measurement.** `fitLevelGrid()` measures the real card height
and picks the column count that fits, trying 13 → 12 → 11 … and dropping the mechanic
captions before it will go narrow; re-run on resize. Checked at 1280×720, 1600×900,
900×600 and 430×880, with and without saved records: all 31 cards visible, nothing
clipped.

### Verified with shot.mjs
~70 screenshots. All 31 boards build with **zero console errors** (swept in four
batches). Board 29 played: belt carry, checkpoint lit, drop → respawn on the pin
(drops 1, position back on the pin, gems kept). Board 30: teleporting the marble onto
the warden shoves it 2.6 units. Board 31: both marbles moved, wardens and wreckers
animate, 58 fps. Win panel, pause, dark board and the grid at four sizes checked.

### Still weak (honest list for round 4)
- **Nobody has finished a board at speed.** Wins are still forced with `__M.tp()`
  next to the cup, so the star times are arithmetic, not play. Boards 6, 13, 15, 16,
  26 and now 31 have never been solved by anyone.
- **The new boards are tuned on paper.** Belt grip, warden speed and wrecker arcs are
  numbers I have not felt for two minutes straight. Board 31 in particular may be
  unfair — two wardens, two arms and two marbles is a lot of simultaneous timing.
- **The pits are better, not fixed.** The gradient reads as depth at the lip, but the
  middle of a 12-unit channel is still very dark; the plank floor is rarely in view
  at this camera angle.
- **The bench is less empty but still bare.** Four props now (rack, board stack,
  steel rule, pencil) and they all cast, but 60% of the frame is still plain wood.
- **No sound for the new systems beyond a clank.** The conveyors are silent and the
  warden has no approach cue, which matters more now that it is a moving threat.
- **Touch is still second-class**: drag-to-tilt only, no virtual stick, no recentre.
- **The camera still cannot follow the marble** properly — drift must stay a pure
  translation, so it is clamped to almost nothing.
- **Level rebuild still hitches** a frame or two on upload; the next board is not
  pre-warmed during the win panel.
- **The wreckers' fan is opaque geometry**, because a transparent quad laid on the
  plate keeps losing the depth test and vanishes. That cost an hour; it also means
  the fan cannot fade or be hidden per state.

---

## Earlier rounds (compressed)

**Round 2 — "the wood, the room, the light, the HUD".** `makeWood` rewritten as a
plank generator with a derived roughness map; one wood family (brass is the only
metal, mood comes from the light and the sky); a real room (bench pad, lit back wall,
lamp pool with the tray's hole punched out, marble rack, board stack, dust); the lamp
rebalanced into a cone; pits given a router-cut funnel, kerb and studs; the goal cup
made into a machined collar with a cavity and a light column; gravity wells replaced
with a spiral shader; the HUD rebuilt (brass arc gauge, spirit level, objective line);
confetti on a win and a drop marker; boards 26–28 (pulse floor, live rubber, timed
shutters).

**Round 1 — "25 boards, all open, the rendering bugs that were killing it".**
`isUnlocked` deleted, every card clickable; the grid rebuilt on `1fr` columns; the
camera's drift/shake made pure translations; pits closed with `BackSide` boxes; zone
decals punch their holes properly; the marble made into a cat's-eye glass ball;
elevation raised so bottom-row cups are not buried; combo multiplier and honest star
gates.

**Round 0 and before — 22 boards, five new mechanics, scoring and juice.** Grew the
game from 17 to 22 hand-cut boards (phasing walls, crumbling plates, gravity wells,
waypoints, teleporters), fixed two boards that were literally unsolvable, fixed
`ExtrudeGeometry` self-corruption when a crumbling plate sat inside a pit, split the
board and tray, and added pause, floating score text, hit-stop and screen shake.
