# Marble Labyrinth — iteration notes

## Round 7 (art direction: the board was a flat orange sheet)

Round 6 fixed the camera and the first ten seconds. Round 7 sat down and looked at
every screenshot as a reviewer who has never played it, and the answer was the
same every time: **it is a flat, washed-out orange rectangle**. Everything else
—the physics, the mechanics, the HUD—was fine. The *photograph* was not.

### The 10 worst problems, all read off fresh screenshots
1. **No contrast anywhere.** Plate, walls, tray and desk all sat in the same
   pale-orange value band. The maze did not read as objects on a field; you had
   to *study* it to find the shelves.
2. **The plate had no grain.** `texPlate.repeat` was 0.072, i.e. *less than one
   tile* of the 1024px wood across a 14-unit board. The grain was stretched to
   invisibility and the plate read as printed laminate.
3. **No shadow anywhere fell where you could see it.** The key was at
   (-10,19,+9) and the camera looks from +z, so every wall's shadow was thrown
   *up-screen*, straight behind the wall that cast it. Nine rounds of "soft
   shadows" that no screenshot has ever shown.
4. **The whole scene was monochrome warm.** One lamp, one hue, no cool bounce.
   No depth cue, no air.
5. **The goal was the least visible thing on the board.** A 12px brass ring you
   had to find. The rosette/shaft/beam were all there but the shaft was a
   2.6-unit additive cylinder that, on an orbiting-goal board, blew a **solid
   white smear across a third of the tray**.
6. **The tray was bright cream**, the same value as the walls, so the board had
   no edge — the frame did not frame anything.
7. **The plate was lit as flatly as paper**: one even tone from the middle to
   the rail, so the recess the tray is supposed to sit in did not exist.
8. **Every palette dyed the wood a different grey.** cool/void/ink boards were
   pale grey plywood, which is not the toy this brief asks for.
9. **Level grid at 1024×700**: 38 cards fitted into 19 columns of ~50px, every
   name wrapped to two lines and every caption broke into gibberish.
10. **The bench props were still random brown rectangles** in a black void, and
    the gems were still flat blue decals.

### What changed
**The palette flip — the single biggest change.** For nine rounds the rule was
"plate light, walls dark". It is backwards: a light plate fills 60% of the frame
with mid-tone and the maze disappears into it. The plate is now a **deep
walnut** and the walls, shelves and tray are **light maple**, with brass as the
only metal. The maze now reads instantly at a glance, the holes read as voids,
and every screenshot has a real figure/ground. All six palettes were re-cut to
the same relationship (plate ≈ 0.55 of wall) and all six were warmed back off
grey — the room changes with the *light*, never by dyeing the timber.

**The light.** Key moved to (-11.5, 16.5, **-7.5**) — behind and left — so wall
shadows now fall down-screen and *towards the camera*, where they are visible;
they are the single strongest depth cue in the frame now. The cool rim was moved
to the camera side (+z) and made blue, the warm fill and hemi were cut, env went
0.42→0.30 and the lamp spot 1500→820, so there are real darks again and a warm
key against a cool shadow. Shadow radius 2.6→1.7 for a crisper penumbra.

**The wood.** Plate repeat 0.072→0.17 (grain at furniture scale, plank seams
visible) and a **vertex-colour vignette** baked into the plate geometry: the
timber darkens 44% as it approaches the rail, which is what a recessed plate
does and which pulls the eye into the maze. Tray frame darkened (wall×0.42 →
×0.3) so the board finally has an edge.

**The goal.** A new inlaid **rosette** (router-cut annuli, sixteen brass rays,
four compass points, nicks) plus a slowly counter-rotating dashed ring, both
additive so they can only ever lift the plate. The halo is brighter and now
additive. The light shaft was cut from 2.6 to 1.9 units and from 0.5 to 0.22
opacity — the white-out on board 38 is gone.

**Two new boards, both open from the grid (38 boards now, no locks).**
- **37 The Hourglass** — two chasms eat the middle-left and middle-right of the
  plate, leaving an hourglass: wide room, a **three-cell iced waist**, wide room.
  You arrive at the waist fast and cannot stop, a crusher bar rakes it up and
  down, and the two gems are in the far corners so you cross it three times.
- **38 The Orrery** — everything moves. Two counter-rotating arms guard the
  middle, four boost pads on the diagonals sling you round the ring, the cup
  rides an outer rail (`orbit`), and the four gems sit on the rail too, so the
  last metre of every run is a chase. Sealed cup.
Both were checked against the collider grid and played with the BFS bot.

### Verified with shot.mjs
All **38 boards built in one pass — zero console errors**. Boards 1, 2, 37 and
38 played and screenshotted; the win panel, the menu at 1280×720 and 1024×700
with 38 cards (nothing clipped) were checked.

### Still weak (honest list for round 8)
- **The grid fitter is too eager to add columns.** At 1024×700 it picks 19
  columns of 50px and every name wraps. Nothing is cut off, but it is unreadable.
  The header needs a compact mode before the cards can be allowed to stay wide.
- **The gems are still flat blue decals.** The goal got its rosette; the collect
  it is chasing did not. They want facets, a sparkle and a shadow.
- **The bench props never moved.** Same rack, same board stack, same pencil, for
  seven rounds. Nothing in the room reacts to a crash.
- **The HUD is still nine-round-old generic dark panels.** The tilt/speed gauge
  is cramped, the "SPEED" label sits on the arc, and none of it is art-directed
  like the board is now.
- **The sweeper draws two thin red hairlines** at its travel limits on board 37
  that read as a debug overlay rather than a guide rail.
- **Board 1 still wastes the first key press.** The marble spawns in the top-left
  corner, so pressing W (away) does nothing. Round 6 fixed the *symptom* with the
  drop-in; the spawn itself is still wrong.
- **No reward layer beyond stars and gems** — the top depth gap for four rounds.
- **The bot cannot do movers** (plungers, arms, orbit), so 34-38 are argued
  solvable on the grid and by hand but no autopilot has finished one.

---

## Earlier rounds (compressed)

**Round 6 — the camera, the controls, the first ten seconds.** `fitCamera` fits
the tray rim, feet and brackets with a real margin (the margin *is* the drift
budget); `applyCamera` now genuinely follows the marble and counter-shifts
against the tilt so the tip reads; MAX_TILT 0.165→0.182, lerp 15→26/s. A
`BackSide` liner box closed the black void the tilt opened under the plate, and
a shadowless warm fill lifted the tray's front face off pure black. Every marble
is dropped in from above with a `state:"intro"` gate. One objective panel (the
hint is an inset note), a 124×77 gauge bolted to the spirit level, and a
centred wrapping flex grid with a measured fitter. **New mechanic: the plunger**
(one hard kick the instant you touch it while it is cocked) — boards 35, 36.

**Round 5 — bloom threshold, holes as voids, brass start pad, chrome marble,
the bellows.** Bloom 0.30/0.55/1.35 so only emissive things glow; a thin hot lip
on every hole shaft; `makePadTex()`; `gusts` (a timing puzzle, not a constant);
board 34 Bellows Gallery; shot.mjs gained `keydown/keyup`, `tp` and a BFS `bot`.

**Round 4 — a chasing hazard, a sealed cup, machinery you can hear.** Crusher
bars (`sweepers`), `needGems`, a machine drone that follows the marble, a warden
`warn` pulse. Boards 32-33.

**Round 3 — conveyors, an enemy, swinging arms, checkpoints (28 → 31).** Brass
slat belts; the Warden; wreckers; checkpoint pins a drop returns you to.

**Round 2 — the wood, the room, the light, the HUD.** Plank generator with a
derived roughness map; one wood family; a real room; router-cut pit funnels; the
goal cup collar; spiral gravity wells; boards 26-28.

**Round 1 — 25 boards, all open, and the rendering bugs that were killing it.**
`isUnlocked` deleted; pits closed with `BackSide` boxes; camera drift and shake
made pure translations; combo multiplier and honest star gates.

**Round 0 and before — 22 boards, five new mechanics, scoring and juice.**
Phasing walls, crumbling plates, gravity wells, waypoints, teleporters; two
literally unsolvable boards fixed; pause, floating score text, hit-stop, shake.
