# Marble Labyrinth — iteration notes

## Round 24 (NEW MECHANIC: THE DOMINO — the first part of the board you can break)

### The 10 worst things I saw when I started this round
1. **76 boards, zero agency.** Every single feature is an obstacle you dodge:
   walls, holes, pits, bumpers, wardens, hounds, wreckers, bands, whirls, gusts.
   Nothing on the plate can be *changed*. After 23 rounds the verb is still
   "steer around it", which is why the game feels like the same 20 boards 4×.
2. **No new mechanic in five rounds.** R19-R23 shipped a hound, a cutter, bands
   and whirls — all of them *forces*. The board itself has never been mutable.
3. **The chasms read as a thin black slit**, not a chasm (open since R22). On a
   1-cell pit the brass kerbs dominate and the void is a hairline.
4. **Gems are cyan jelly** — 94% transparent with a hot emissive, so at gameplay
   scale the facets wash out and every stone is the same soft blob.
5. **The whirl decal is a bright blue sticker** painted flat on warm wood.
6. **Hound leash rings are still loud scarlet circles** — the R23 "quieting"
   (0.60 → 0.32) did not land; on board 69 the ring is the brightest thing.
7. **The desk is a void with a ruler and a pencil** (open since R22), and the
   marble rack is an unlit slab in the top-right.
8. **Domino-scale readability**: my first planks read as little pale drawers.
9. **Star times on 76-78 are guesses** — the bot still cannot finish a board.
10. **No replay hook**: best times are a number in a card; there is no ghost,
    no streak, nothing that makes you say "one more".

### What changed
**NEW PART — THE DOMINO (`dominos:[[cx,cz,dir]]`, dir 0=+x 1=-x 2=+z 3=-z).**
A 1.95 × 0.22 × 1.03 birch plank propped upright in two brass shoes. It is the
only object on the plate with a state you can change:
- hit it with more than `DM_NEED` (3.05 u/s) of **normal** speed and it leaves
  its socket; a soft bump only clicks and wobbles. So you must gather speed in
  a lane first — that is the puzzle, not the aim.
- it rotates about its far base edge with an ease-in (`ang` 0 → π/2 over 0.42 s)
  and **stops being solid the instant it starts moving**.
- on landing its footprint is pushed into `bridgeList`, so **a plank knocked into
  a chasm IS the bridge**. That is the whole trick, and it is verified: a test
  marble fired at 7 u/s toppled plank #2, `bridgeList` went 0 → 1, and the marble
  then rolled from z=-2.2 to z=-0.44 (inside the chasm) without falling.
- juice: splinters, dust at the foot and at the landing, `SFX.crack()` + a new
  low wooden `SFX.thud()` on impact, hit-stop, shake scaled by impact speed,
  `rattleDesk`, a "TOPPLE"/"CRACK!" pop, +60 trick points and a toast.
- it is on the level-select thumbnails (a pale slab, an oxblood pip and a dashed
  arrow showing which way it drops) and in the objective line
  ("topple the **N planks** into the gaps").

**NEW BOARDS — 77 The Felling, 78 The Demolition Yard (78 total, all open).**
- **77 The Felling** (warm): a full-width chasm on row 6, three planks propped on
  the near lip at x=3/6/9, holes and bumpers in the run-up lane. Tutorial for
  the part. 3 gems, 120 s, stars 34/62.
- **78 The Demolition Yard** (rust): TWO full-width chasms (rows 5 and 9) split
  the plate into three strips, six planks are the only crossings, so the order
  you fell them in is the route you get. A warden paces the middle strip (where
  you have to stand to build speed for the second row), a hound is leashed to the
  far corner by the cup, 3 gems seal it. 170 s, stars 52/96.

**FIX 4 — gems are stone now.** Opaque, dark base (`#1aa7d6`, emissive 0.22),
`envMapIntensity` 4.2, iridescence 0.65, sheen — brightness comes off the flat
facets instead of out of the material. Under-ring 0.45 → 0.24.

**FIX 5 — whirls toned down** to `#8fc4dd` at 0.30 (was `#a9e6ff` at 0.50) so the
current reads as water on wood, not as a blue sticker.

**FIX 6 — leash rings** 0.32 → 0.19 single (0.16 → 0.11 pack) and scarlet →
burnt ochre `#c05a30`.

**FIX 8 — planks read as planks**: 1.95 tall (twice a wall), 0.22 thick, darker
birch (`#cfa969`) with a stronger bump, a painted oxblood rule + brass pin on
both faces, and a contact shadow under each standing plank.

### Verified with shot.mjs this round
`__M.sweep()` (via `index.html#sweep`) = **78 boards, 0 errors**. Boards 77 and 78
photographed at 1280×720 (fps 54-60 in the harness). Domino physics driven by a
temporary `#domtest` hook (removed): topple confirmed, `bridgeList` grows to 1,
marble crosses the chasm on the fallen plank. Grid still fits at 1280×720 with
78 cards, last row of 8 centred, nothing clipped. **Zero console errors.**

### Still weak (honest list for round 25)
- **The planks still read as pale cupboards at a glance.** The face texture is a
  flat rectangle; they need a visible chamfer/bevel and a darker end-grain so the
  silhouette says "board on edge" from the camera. Not fixed.
- **The chasm is still a black slit** (problem 3, untouched). A 1-cell pit needs
  a lit inner wall and a visible bottom, or the bridge you just made has nothing
  to bridge. This is now the single most important visual fix.
- **The desk is still a void with a ruler and a pencil** (problem 7, untouched).
- **No replay ghost / streak** (problem 10, untouched) — the biggest remaining
  "one more try" gap.
- **Star times on 77 and 78 are guesses.** The bot ignores dominoes, so nothing
  has been *finished* on either new board; only the topple-and-cross mechanic was
  unit-tested. A domino-aware bot (and measured times) is still missing.
- **Board 78 may be too hard to route**: six planks across two chasms with a
  warden in the middle strip has never been played end to end by anything.
- Bands have no sag; SLIP still pays points nobody was told about (R19).

### Earlier rounds (condensed)
- **R23** rubber bands, whirls, 74-76, quieter leash rings.
- **R22** leather blotter, normal maps, light rig, brass hole collars, 72-73.
- **R21** camera fitted to the tray, honest objective line, 70-71. **R20** hound
  rig + walk cycle, night light, run score, 69. **R19** FOV 24, hound telegraph
  + SLIP, cutter, 66-68. **R18** THE HOUND (leash), 63-65. **R17** plate/shelf
  value split, 61-62. **R16** frame fitted, brake, par bar, 59-60. **R15** board 1
  rebuilt, THE NOTCH, 56-58. **R14** skim, seesaws, 54-55. **R13** flippers,
  51-53. **R12** light split, ice, THE SWELL, 49-50. **R11** drive/drag, the
  vise, 47-48. **R10** mirror glass, 45-46. **R9** magnet coils, medals, 42-44.
  **R8** mortars, 39-41. **R7** rosette goal. **R6** grid fit. **R5** zone
  textures. **R4** pits, bridges, gates, wardens, wreckers, conveyors, sealed
  cups. **R3** bumpers, spinners, movers, ice, mud, gems, combos, audio, skins.
  **R1-2** the toy.
