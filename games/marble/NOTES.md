# Marble Labyrinth — iteration notes

## Round 8 (NEW CONTENT: the mortar)

Round 8 was spent on **content**, as asked: one new mechanic and three new boards,
old boards untouched. Everything below was re-shot with shot.mjs.

### The 10 worst things I could see at the start of the round
1. **Nothing new had shipped in two rounds.** 38 boards, all of them re-combinations
   of mechanics that existed in round 7.
2. **The board-41 idea I first drafted was unsolvable** (the start pad sat on a mortar
   mouth, the cup's orbit passed through four holes, and the gems were on the spawn).
3. **The HUD plate had no width cap**, so a long board name + long hint stretched it
   across a third of the screen and buried the top-left corner of the board — on
   boards whose gems or start pad live in that corner you cannot see them.
4. **The mortar as first modelled was invisible**: a 0.86-long thin brass tube seen
   from 55° above reads as a chip on the plate. Players roll straight over it.
5. **The mortar had no sound** — a THWACK for the plunger and silence for a cannon.
6. **No airborne state existed**, so nothing in the game told you how high the marble
   was; the shadow stayed full size under it.
7. **Level-select thumbnails knew nothing about the new piece**, so a new board looked
   like an empty room in the grid.
8. **The objective line had no entry for the mechanic**, so a mortar-only crossing
   read as "roll into the cup" and the player never learns the rule.
9. **Board 40's crusher was parked on the mortar's landing cell** — you would land
   inside a crusher bar, which is the one thing a board must never do.
10. **The `SFX` object had no low-frequency voice at all**; every hit was a band-passed
    noise click, so heavy machinery never felt heavy.

### What changed
**NEW MECHANIC — the mortar** (`mortars:[{x,z,to:[cx,cz],period,phase}]`).
A brass mortar picks the marble up and throws it in a **fixed, painted parabola** to a
marked cell — over pits, over walls, over the crusher bar. For the half-second of the
flight nothing on the board can touch it (`stepBall` returns early, the marble owns a
pure lerp + sine arc). It fires the instant you touch the pad and needs `period`
seconds to reload, so a missed shot is a wait, not a death.
- **Model**: iron base, brass collar, four lugs, trunnion cheeks, a chunky 1.05-unit
  barrel with two banding rings and a muzzle, elevation fixed by the shot, and it
  **recoils down its own axis** when it fires.
- **Read**: a thin additive **trajectory tube** from mouth to landing cell plus a
  pulsing **reticle** on the cell it drops you on. Loaded = arc bright, halo pulsing;
  reloading = arc at 3% and the reticle dim. You can read every gun on the board
  without firing one.
- **Feel**: `SFX.thump()` (a new low sine drop + a bright crack — the first real
  low-frequency voice in the game), muzzle flash sprite, spark burst, ring pulse,
  camera shake, 60 ms hit-stop, `LOFT!` on launch and `DOWN` on landing, a trail of
  warm sprites through the air, and a **shrinking, softening shadow** so the height
  reads. Landing kicks a dust burst and a shake.

**Three new boards, all open from the grid (41 boards now, no locks).**
- **39 Mortar Yard** — a 5×5 chasm with one rickety plank down the middle. The walk is
  possible and slow; the two mortars (east across the middle, and a long diagonal) are
  the fast line. Gems in two far corners so you use both guns.
- **40 Broadside** — two **full-width** chasms cut the plate into three rooms with no
  bridge and no detour: the mortars are the *only* crossings. Sealed cup (2 gems in the
  middle room) and a crusher bar raking the bottom room, placed clear of the landing
  cell. A timing route, not a maze.
- **41 The Broadside Deck** — the finale. Four rim mortars fire **straight across the
  deck** to the far side, a spinner turns the hub, a warden walks the lower deck and
  the cup orbits the hub, sealed until all four corner gems are yours.

**HUD width cap.** `#hint` is now capped to the same 284 px column as the objective and
wraps instead of stretching the plate. The board is fully visible on every board now,
including the corner gems on 41.

### Verified with shot.mjs
- **All 41 boards built in one pass — zero console errors** (loop over `LEVELS` with
  `startLevel` in the page).
- Board 39 played: rolled onto the pad, `LOFT!`, flew the chasm, landed exactly on the
  reticle at cell (10,6) — checked against `info().pos`.
- Board 40 played the same way: start → pad at (2,1) → landed (10,5), crusher clear.
- Board 41 screenshotted at spawn and mid-play; the win panel, the drop-and-respawn
  path (drops 1, back to the start pad) and the menu at **1280×720 and 1024×700 with
  41 cards** (11 columns, nothing clipped, names readable) were all checked.

### Still weak (honest list for round 9)
- **The mortar is one-trick.** It is a teleport with a nice arc: no aim, no charge, no
  risk in the landing. A second mortar family (a *howitzer* that fires you somewhere
  you did not ask to go, or a pair you have to chain mid-air) would give it depth.
- **Boards 39-41 are argued solvable on the grid and by hand, but the BFS bot cannot
  do mortars** (it walks), so no autopilot has ever *finished* one. Same caveat as
  boards 34-38.
- **No reward layer beyond stars, gems and score** — five rounds running. There is no
  unlockable, no streak, no medal chase that makes you replay a board for fun rather
  than for the third star.
- **The bench props never move** and nothing in the room reacts to a crash. Same rack,
  same pencil, nine rounds.
- **The HUD is still nine-round-old generic dark panels.** The gauge is cramped, the
  "SPEED" label sits on the arc, and none of it is art-directed like the board is.
- **The sweeper still draws two hot red kerbs** at its travel limits that read as a
  debug overlay on boards 37 and 40.
- **Board 1 still wastes the first key press** (spawn in the far corner).
- **Boards 40 and 41 are visually noisy**: the crusher's orange stripe and the red
  bumper halos are the loudest things on the plate, louder than the cup.

---

## Earlier rounds (compressed)

**Round 7 — the palette flip.** The board had been a flat washed-out orange sheet for
nine rounds. The plate is now deep walnut and the walls, shelves and tray light maple
(brass the only metal), all six palettes re-cut to the same relationship. The key light
moved behind-left so wall shadows fall *towards* the camera, the plate got a baked
vertex-colour vignette, the goal got an inlaid rosette, and boards 37 (Hourglass: icy
waist + crusher) and 38 (Orrery: everything moves, orbiting cup) shipped.

**Round 6 — the camera, the controls, the first ten seconds.** `fitCamera` fits the tray
rim, feet and brackets with a real margin; `applyCamera` follows the marble and
counter-shifts against the tilt; a `BackSide` liner closed the void the tilt opened;
every marble is dropped in from above. **New mechanic: the plunger** (boards 35, 36).

**Round 5 — bloom threshold, holes as voids, brass start pad, chrome marble, the
bellows** (`gusts`, a timing puzzle), board 34.

**Round 4 — a chasing hazard, a sealed cup, machinery you can hear.** Crusher bars
(`sweepers`), `needGems`, a machine drone, boards 32-33.

**Round 3 — conveyors, an enemy, swinging arms, checkpoints** (28 → 31).

**Round 2 — the wood, the room, the light, the HUD.** Plank generator with a derived
roughness map; router-cut pit funnels; the goal cup collar; spiral gravity wells;
boards 26-28.

**Round 1 — 25 boards, all open, and the rendering bugs that were killing it.**
`isUnlocked` deleted; pits closed with `BackSide` boxes; camera drift and shake made
pure translations; combo multiplier and honest star gates.

**Round 0 and before — 22 boards, five new mechanics, scoring and juice.** Phasing
walls, crumbling plates, gravity wells, waypoints, teleporters; pause, floating score
text, hit-stop, shake.
