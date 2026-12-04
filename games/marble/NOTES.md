# Marble Labyrinth — iteration notes

## Round 4 (fun + depth: a chasing hazard, a sealed-cup goal, machinery you can hear)

Round 3 added conveyors, an enemy, wreckers and checkpoints. Round 4 was assigned
**fun and depth**: more reasons to keep playing, more variety, and juice. It also
had to leave the ten worst things I could see in the screenshots.

### The 10 worst problems, read off shot.mjs screenshots
1. **Nothing on the board could come and get you.** 30 of 31 boards were static
   puzzles you solve at your own pace; the warden shoves but never threatens.
2. **A new goal type was missing.** Every board was "reach the cup", optionally
   after keys or rings. There was no board with a *clock plus a shopping list*.
3. **The hint bar sat on top of the board.** Bottom-centre, over the tray's near
   rows: on boards with a bottom-row cup or holes (6, 26, 31, 32) it hid them.
4. **The crusher-less boards had no floor-level warning system.** Belts, wardens
   and wreckers all move, but only the wreckers paint their reach.
5. **The machinery was silent.** The conveyors and the warden had no sound at
   all; the only new noise in round 3 was one clank. A moving threat you cannot
   hear is a threat you walk into.
6. **Cards broke their own names mid-word** — "Springboar/d", "Wheelwor/ks".
7. **The maker's plate still said "28 TO PLAY"** with 33 boards on the shelf.
8. **Board 32's start pad would have been inside the crusher** — a respawn-into-
   crush loop, found by teleporting the marble onto the start and waiting.
9. **The swept lane was invisible.** The first attempt painted it with the hazard
   stripe map tinted dark red at 62% — it did not read at all on the lit plate.
10. **The bar's hazard deck was hidden under its own brass cap**, so a still
    frame showed a plain gold plank, i.e. scenery, not a threat.

### What changed
**New mechanic — the crusher bar (`sweepers`).** A full-width iron bar on brass
rails that rakes the board on an eased piston stroke (slow at both ends, fastest
in the middle, so it is always readable). It shoves you with its own velocity in
the open, and it **flattens you if it gets you against a wall**: the pinch test
is "touching the bar AND touching any static collider for 0.1 s", which fires
sparks, a 0.07 s hit-stop, a 0.34 shake, a `CRUSHED` callout and a drop. The
lane it rakes is painted dark with two hot kerbs at the ends of the stroke, and
the deck is a hazard-striped plane that flares with its speed. Board 32's stroke
deliberately stops two rows short of the start pad.

**New goal type — the sealed cup (`needGems`).** `cupUnlocked()` is now the single
gate for the cup (it used to be two copies of the waypoint test). On a
`needGems` board the cup stays red and dead until every gem is taken, so the
board becomes a clock-and-route problem instead of a maze.

**Two new boards, 31 → 33, all still open, both tested by rolling:**
- **32 Sweep Works** (`rust`) — no static walls at all, because the bar would
  shear through them: nine holes and three bumpers in an open field, one gem in
  the swept zone, the second at the safe edge, a checkpoint pin on the safe row.
  The bar starts far away and arrives, so you cannot camp.
- **33 Gem Rush** (`void`) — 80 s clock, two shelves with gaps at the edges, five
  gems (two per side lane, one in the middle behind a hole), a checkpoint on the
  middle gem, and a cup that will not open until the fifth gem is in.

**Sound.** A machine drone (sawtooth + resonant lowpass) whose gain follows
whether a belt or a crusher is under the marble and whose pitch follows speed,
plus a low `warn` pulse that fires faster the closer a warden gets — you hear
the warden before you see it. Both are silenced outside play.

**Ten fixes.** The hint moved to the empty left column under the objective plate
(clear of the tray at every board). The swept lane is a flat dark scorch, which
actually reads. The bar's deck was raised above its cap. Names shortened where a
single word broke ("Pinwheels", "Launchpad"). The plate says 33. Thumbnails now
draw the raked lane, the parked bar and a red seal ring round a locked cup. The
objective line spells out the crusher and the sealed cup.

### Verified with shot.mjs
All 33 boards built in four batches — **zero console errors**. Board 32 played:
bar shoves, the safe start no longer crush-loops (6 s parked, 0 drops), gem and
checkpoint chips update, win panel with 3★ and a new personal best. Board 33:
clock counts down from 80, cup sealed with 0/5 gems, all five gems render, the
layout is solvable on foot (checked cell by cell). Grid checked at 1280×720 and
900×600 with 33 cards: nothing clipped.

### Still weak (honest list for round 5)
- **Nobody has finished a board at speed.** Wins are still forced with `__M.tp()`
  next to the cup, so the star times are arithmetic, not play. Boards 6, 13, 15,
  16, 26 and 31 have never been solved by anyone.
- **Board 32 is tuned on paper.** The bar's speed, the pinch threshold (0.1 s)
  and how often it actually catches a moving marble are guesses. It may be too
  gentle — the safe two rows make camping possible, and nothing punishes camping.
- **Board 33's 80 s may be far too long**; nobody has run it with the clock.
- **No reward layer beyond stars.** Gems give score, but there are no per-board
  challenge badges (no-drops / all-gems / under-par) and no reason to replay a
  board you have 3★ on. That was the biggest "depth" idea I did not get to.
- **The frame is still half empty bench.** 60% of the pixels are plain wood; the
  props cast but the composition does not use the sides.
- **The warden is still hard to see** on the `rust` palette — a dark steel ball
  on orange wood reads as a hole. It has a glow pool and a painted lane now, but
  it needs a brighter core or a lighter palette to be unmissable.
- **The wreckers' fans are still opaque geometry**, so they cannot fade.
- **Touch is still drag-only**, and the camera still cannot follow the marble.
- **Level rebuild hitches** a frame or two; the next board is not pre-warmed.
- **The hum is one voice for two machines** — a belt and a crusher sound the same.

---

## Earlier rounds (compressed)

**Round 3 — "conveyors, an enemy, swinging arms, checkpoints" (28 → 31 boards).**
Brass slat belts with a fixed grip; the Warden, a steel ball that patrols a
painted lane and shoves you; wreckers, brass arms sweeping a painted fan; brass
checkpoint pins that a drop returns you to instead of wiping the board (this also
killed the one-marble-short soft-lock on multi-marble boards). Flash became an
edge rim, pits got a plank floor and a readable shaft gradient, dark mode was
re-lit, the win panel got a light scrim, cards wrap, the shadow frustum widened
to ±19 and the level grid became a measured fit.

**Round 2 — "the wood, the room, the light, the HUD".** `makeWood` rewritten as a
plank generator with a derived roughness map; one wood family (brass is the only
metal); a real room (bench pad, lit back wall, lamp pool with the tray's hole
punched out, marble rack, board stack, dust); pits given a router-cut funnel,
kerb and studs; the goal cup made into a machined collar with a light column;
gravity wells replaced with a spiral shader; the HUD rebuilt; boards 26–28.

**Round 1 — "25 boards, all open, the rendering bugs that were killing it".**
`isUnlocked` deleted; the grid rebuilt on `1fr` columns; the camera's drift and
shake made pure translations; pits closed with `BackSide` boxes; the marble made
into a cat's-eye glass ball; combo multiplier and honest star gates.

**Round 0 and before — 22 boards, five new mechanics, scoring and juice.** Phasing
walls, crumbling plates, gravity wells, waypoints, teleporters; two literally
unsolvable boards fixed; `ExtrudeGeometry` self-corruption fixed; board and tray
split; pause, floating score text, hit-stop and screen shake.
