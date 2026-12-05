# Marble Labyrinth — iteration notes

## Round 26 (THE CHASM HAS A FLOOR, AND THE MENU HAS A DOOR)

### The 10 worst things I saw when I started this round
1. **Every chasm in the game had no bottom.** This is the big one, and it had
   been "the chasm is a black slit" for five rounds. The pit floor plane's normal
   points UP after its `-PI/2` rotation, but it was built with the shared
   `MAT.pitFloor` (`side:BackSide`, which is right for a BOX's bottom face and
   wrong for a plane) — so it was back-face culled and had never drawn a pixel.
   What the camera was looking at through a chasm was the liner box's own floor:
   an unlit texture painted `rgb(72,52,32)` under a 45% vignette, i.e. ~4% grey.
2. **The shaft gradient's hot timber band was behind the plate.** The plate is
   0.44 thick and its extruded hole wall hangs over the top of the shaft, so
   through a one-cell mouth the camera only ever sees the wall between **44% and
   84%** depth. Every round since R22 put the bright band at 0–50%: hidden.
3. **The pit floor colour was cool grey** (`#8f8f96`), so even when something did
   draw, every chasm bottom read as moss on a warm wooden toy.
4. **The menu had no way in** (open since R24). 82 thumbnails, no primary action,
   and the how-to line wrapped mid-sentence ("…for 3 / stars.").
5. **The win panel's score was arithmetic** — "GEMS 0/1 · EARNED 0 + BONUS 2,164
   = 2,164" in one line, with the number that matters the same size as the rest.
6. **A new best was a sentence** in 11px caps, identical in weight to everything
   around it. There was no moment.
7. **No replay hook at all** (R24 problem 10, R25 problem 6 — third round running).
   Nothing in the game gave a reason to press "next board" after the panel closed.
8. **Nothing on the level grid answered the player.** 82 identical cards, no idea
   which one to pick, no indication of where you left off.
9. **The win panel was vertically crowded** once anything was added: the ribbon
   I wanted had nowhere to sit without colliding with the buttons.
10. **Only 80 boards, and the last two had never been finished by anything.**

### What changed
**THE CHASM (1, 2, 3) — the headline fix, found by bisecting the render.**
I set every array-material in the scene to red and screenshotted: the mouth stayed
black, which proved the shaft walls were not what the camera was seeing. Then I
painted the floor plane pure green: it drew, everywhere, correctly. So the geometry
had been right for 25 rounds and the *texture* was the bug.
- the floor plane is `DoubleSide` and warm (`#d8c2a4`);
- the pit floor texture is repainted as lit oak (`rgb(168..202,130..154,84..102)`
  planks, seams, grain) with the vignette pulled from 0.45-black-at-the-edge to a
  0.62 falloff on a much brighter base — three times the value;
- `MAT.pitFloor` (the box bottom behind it) is warm oak too, not grey;
- the shaft gradient's hot band moved to **46–64%** — dead centre of the only slice
  of wall the camera can see — with a mid-brown below it so the throat is never flat;
- thin chasms (<1.35 units) now wear a **brass coping on all four lips**, so a
  one-cell gap is a hot brass rectangle drawn around a dark slot, plus a warm
  additive pool on the shaft floor.
Verified on boards 6 and 77 at 1280×720: both show a lit ledge, a warm bottom and
a visible depth. A chasm now reads as a hole in wood from every board.

**THE MENU (4, 8).** A brass **CONTINUE — BOARD N ▸ <name>** button under the title
(starts the first board you have not cleared, or the next one), a **SURPRISE ME**
button, the how-to line rewritten to one line, and the card the button points at
is ringed in brass on the grid. `Enter` still works; the button is rebuilt on every
`buildMenu()` so it never goes stale.

**THE PANEL (5, 6, 9).** The score is now a 34px headline with its sources as a
10px footnote ("gems 2/3 · on the plate 640 · finish bonus 1,524"). A new best is
a brass ribbon that swings in (`★ NEW BEST BY 0.31s`), and a first clear gets one
too. Stars 46→42px and the button row tightened so the ribbon has room.

**THE REPLAY HOOK (7).** A **clean streak**: boards finished with zero drops, back
to back. It shows live in the HUD (`clean ×3`, next to the run score, popping when
it climbs), is quoted on the win panel, and the best you have ever run is kept in
`localStorage` under `marbleLab.streak`. A drop ends the run.

**TWO NEW BOARDS — 81 The Tide Glass, 82 The Long Drop (82 total, all open).**
- **81 The Tide Glass** (cool, sealed, 150 s, stars 44/80) — a NEW IDEA: every
  other board moves things across a still plate; here the *plate* moves. A circular
  swell (rate 1.3, quarter-phase, so the lean walks the compass) plus three whirls
  as fixed points to steer against. Correction, not memorisation.
- **82 The Long Drop** (rust, sealed, 175 s, stars 58/104) — a CHAIN board: a
  central chasm, two mortars that are the only way across, a flipper in the start
  lane, a warden raking the top-right room and a hound leashed to the cup's corner.
  Three gems seal the cup, so the route is forced: gems → mortar → home.

### Verified with shot.mjs this round
`#sweep` = **82 boards, 0 errors** (twice, after the last edit). Photographed:
the menu at 900×560 and 1600×900 (the grid still fits, nothing cut off), boards
1, 5, 6, 77, 81, 82 at 1280×720, a drop, the pause panel, the win panel, and the
bot rolling boards 81 and 82 at 47–60 fps. **Zero console errors.**

### Still weak (honest list for round 27)
- **The chasm is fixed but the LEDGE is still thin on one-cell pits.** The plate's
  own 0.44-thick hole wall eats the top 44% of every shaft, so a one-cell gap only
  ever shows 40% of the wall. A shorter plate lip over pits (a 0.22-thick inset
  rim) would double the readable timber. That is the next real gain here.
- **The brass coping on thin chasms is dim** — `MAT.brass` at roughness 0.55 under
  this lamp gives a muddy line, not a bright one. A slightly emissive brass, or a
  lighter alloy, would make the outline actually pop.
- **No ghost / replay of your best run.** The streak is a number; a ghost marble
  of the best time is still the biggest missing "one more try" thing.
- **The HUD cards still sit over the tray corners** (R25 problem 9, untouched).
- **Star times on 77-82 are all guesses.** Nothing has ever *finished* a domino
  board; the bot cannot topple a plank, and it also wedges itself on board 1 (it
  parks on the gem cell and shoves sideways forever) — so the bot is not a proof
  of solvability, only of "does not crash".
- **Board 82's chasm floor still reads slightly olive** at this size, and its
  mortar trajectory arcs cross the whole plate, which is noisy.
- Bands have no sag; SLIP still pays points nobody was told about (R19).

### Earlier rounds (condensed)
- **R25** the frame, the chasm depth, the plank chevrons, 79-80. **R24** THE
  DOMINO (topple a plank into a chasm — it becomes the bridge), 77-78, gems as
  stone. **R23** rubber bands, whirls, 74-76. **R22** leather blotter, normal maps,
  light rig, brass hole collars, 72-73. **R21** camera fitted to the tray, honest
  objective line, 70-71. **R20** hound rig + walk cycle, night light, 69.
  **R19** FOV 24, hound telegraph + SLIP, cutter, 66-68. **R18** THE HOUND, 63-65.
  **R17** plate/shelf value split, 61-62. **R16** frame fitted, brake, par bar,
  59-60. **R15** board 1 rebuilt, THE NOTCH, 56-58. **R14** skim, seesaws, 54-55.
  **R13** flippers, 51-53. **R12** light split, ice, THE SWELL, 49-50.
  **R11** drive/drag, the vise, 47-48. **R10** mirror glass, 45-46.
  **R9** magnet coils, medals, 42-44. **R8** mortars, 39-41. **R7** rosette goal.
  **R6** grid fit. **R5** zone textures. **R4** pits, bridges, gates, wardens,
  wreckers, conveyors, sealed cups. **R3** bumpers, spinners, movers, ice, mud,
  gems, combos, audio, skins. **R1-2** the toy.
