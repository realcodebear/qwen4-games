# Marble Labyrinth — iteration notes

## Round 23 (NEW CONTENT: rubber bands, whirls, 3 new boards)

### The 10 worst things I saw when I started this round
1. **Nothing new has shipped since R22 and the cabinet is stale.** 73 boards are
   re-combinations of ~30 parts; the last five rounds all reused the same list.
2. **The rubber material was already in MAT and used for wall panelling** — a
   dark green matte. The obvious "elastic" part of a wooden toy was unexplored.
3. **Every force on the plate is a LINE force.** Coils pull/push radially, gusts
   shove along a lane, wells swallow. There is no *current* — nothing turns you.
4. **Hound leash rings are red scribbles.** At 0.60 opacity a single dog paints a
   5-cell red arc across the maze; with three dogs it is a tangle of graffiti
   (visible on boards 69 and 76 the moment they load).
5. **Features placed in row/col 0 and 12 are silently dead** — the border wall is
   auto-added there, so a hole or shelf in the outer ring is buried (boards 71,
   75-draft, 76-draft all had them).
6. **The bot jams** on the cell it is standing on (it re-targets its own cell and
   stops tilting), which is why no board has ever been *finished* by a test.
7. **Star times are still unmeasured** — 72-76 are tuned by feel.
8. **Chasms are pure black rectangles**; they read as a hole in the image, not
   depth (open since R22).
9. **The desk is still two floating props** (a ruler and a pencil) in a black
   void; the marble rack is an unlit slab.
10. **Gems read as cyan jelly**, and wardens as dark navy spheres — two round
    shiny objects that are not the marble but look near it.

### What changed
**NEW PART 1 — THE RUBBER BAND (`bands:[{a:[cx,cz],b:[cx,cz]}]`).** A cord
strung between two turned brass pegs. It is *not* a wall: `circleBand()` finds
the closest point on the segment, pushes the marble out and reflects the normal
velocity with a restitution of 0.88-1.00, so a band gives the marble back with
the tangential component intact — hit one off-square and you are flung ALONG the
cord as well as away from it. A band is a slingshot. Oxblood rubber with a
clearcoat sheen (the old green `MAT.rubber` is still the wall panelling), a
painted red line under it so it reads from the camera angle, a damped-sine twang
on the cord after a hit, a plucked-string Web Audio `twang()` (triangle with a
fast pitch drop + a noise snap — deliberately unlike the wooden `click` every
other hit uses), sparks, dust, shake and a "TWANG" pop above 3.4 u/s.

**NEW PART 2 — THE WHIRL (`whirls:[{x,z,r,power,dir}]`).** A shallow basin: a
brass rim torus, a dark bowl, and a canvas-drawn three-arm spiral that turns.
The force is mostly **tangential** (`-nz*dir, nx*dir`) with 34% inward, peaked
mid-radius and dead at the rim — so the marble *orbits* the basin instead of
being swallowed the way a gravity well swallows it. It is a current you can
steer with: enter fast and you go round, enter slow and you crawl out. A rising
whistle on entry, a spray of cyan trail while you are in it.

**NEW BOARDS — 74 The Loom, 75 The Maelstrom, 76 The Spinning Loom (76 total,
all open, no locks).**
- **74 The Loom** (warm): the tutorial for bands. Two shelves with gaps at
  opposite ends, five cords strung across the plate — including diagonals across
  both gaps, so the shortcut is the bouncy one. 2 gems, a checkpoint, 40/70 s.
- **75 The Maelstrom** (cool): the tutorial for whirls. Two counter-rotating
  basins across the middle; the seam between them is the only straight crossing.
  Two wardens pace the lanes above and below, three gems seal the cup, 150 s.
- **76 The Spinning Loom** (rust, finale): both new parts on one plate. Bands are
  strung across the currents so a bounce throws you into water that turns you, a
  warden paces the middle lane, and the single hound is leashed to the one corner
  the currents do not reach. Three gems seal the cup, 165 s.

**FIX 4 — the leash rings are quiet now** (0.60 → 0.32 single, 0.30 → 0.16 pack,
wash 0.13 → 0.07). Still a painted rule, no longer graffiti.

**FIX 5 — no dead features.** The three new boards keep every hole, wall and peg
inside the inner 11x11; the draft versions had them buried in the border wall.

**FIX 10 (partial) — new parts are on the level-select thumbnails** (red cords
with brass pegs, blue spirals), so a new mechanic is visible in the grid.

### Verified with shot.mjs this round
`__M.sweep()` = **76 boards, 0 errors** · boards 74/75/76 photographed at
1280x720 and 1000x640 · the grid fits at 1000x640 with 76 cards, last row
centred, nothing clipped · band collision checked by pinning the marble against
a cord (it stops on the cord surface at x=-3.90, i.e. MR+0.1 from the line) ·
gem collection checked by teleporting onto a gem cell · **zero console errors on
every shot**.

### Still weak (honest list for round 24)
- **The bot cannot finish a board.** It stalls when its target cell is the cell
  it is standing on, and it knows nothing about bands, whirls, hounds or leashes.
  A leash/obstacle-aware BFS with a "wait for the window" state is still missing,
  and until it exists **star times on 72-76 are guesses**.
- **The whirl decal is flat.** It is painted on the plate; a shallow real
  depression (or a rim light on the inside of the brass ring) would sell it.
- **Bands have no sag.** The cord is a straight cylinder; a real band droops and
  the droop should change with the tilt.
- **The chasm is still pure black** (problem 8, untouched).
- **The desk is still sparse** (problem 9, untouched) and the blotter still
  reads olive rather than bottle green under the warm key.
- **No replay ghost** (open since R15) and **SLIP still pays points nobody was
  told about** (open since R19).

### Earlier rounds (condensed)
- **R22** leather blotter per palette, real normal maps, light rig, brass hole
  collars, the cup as a cup, cleaner composition, grain layer, 72-73.
- **R21** camera fitted to the tray, ring fixed, dark dog + lead, honest
  objective line, walnut shelves, 70-71. **R20** hound rig + walk cycle, night
  light, run score, 69. **R19** FOV 24, hound telegraph + SLIP, cutter, 66-68.
- **R18** THE HOUND (leash), 63-65. **R17** plate/shelf value split, 61-62.
- **R16** frame fitted, brake, par bar, 59-60. **R15** board 1 rebuilt, THE NOTCH,
  56-58. **R14** skim, seesaws, 54-55. **R13** flippers, 51-53. **R12** light
  split, ice, THE SWELL, 49-50. **R11** drive/drag, the vise, 47-48. **R10**
  mirror glass, 45-46. **R9** magnet coils, medals, 42-44. **R8** mortars, 39-41.
- **R7** rosette goal. **R6** grid fit. **R5** zone textures. **R4** pits,
  bridges, gates, wardens, wreckers, conveyors, sealed cups. **R3** bumpers,
  spinners, movers, ice, mud, gems, combos, audio, skins. **R1-2** the toy.
