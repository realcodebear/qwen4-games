# Marble Labyrinth — iteration notes

## Round 25 (FULL PLAYTHROUGH POLISH — the frame, the chasm, the plank)

### The 10 worst things I saw when I started this round
1. **The chasm is still a black slit** (open since R22, third round running). On
   board 77 the whole headline mechanic — knock a plank into a gap — sits over a
   25 px black hairline with no depth in it at all.
2. **The desk is a mouldy green field.** The `warm` palette's blotter is `#379060`
   and the bench `#0e1712`; under the lamp the entire left third of every warm
   board is mint-olive, and it fights the maple plate instead of backing it.
3. **The dominoes read as pale cupboard doors** — near-white birch, brighter than
   anything else on the plate, with a small pink pip that reads as a drawer pull.
4. **The pit trim eats the mouth**: funnel 0.16 + kerb 0.10 on both sides take
   0.52 of a 1.1-unit gap, so even a perfect shaft gradient has nothing to show.
5. **The shaft gradient's bright band was hidden.** It sat at 0-8% down a 1.7-deep
   shaft; the plate is 0.44 thick, so the only wall the camera can ever see starts
   at 26% (and at 44% of the old depth). The readable band was literally behind
   the wood.
6. **No replay hook** (R24 problem 10, untouched): no streak, no ghost, nothing
   after a win but a number in a card.
7. **The win panel arithmetic is unreadable** ("EARNED 0 + BONUS 2,170 = 2,170")
   and there is no NEW BEST moment.
8. **The menu has no way in.** 80 cards, none of them marked, no "play" button,
   and the how-to line wraps mid-sentence ("...for 3 / stars.").
9. **HUD panels sit on the board** — the camera is fitted to 99.5% of the frame,
   so the objective card and the timer card cover the tray's top corners.
10. **Boards 77/78 have never been finished by anything** and their star times
    are guesses.

### What changed
**THE CHASM (1, 4, 5) — the headline fix.**
- shaft depth 1.7 → **1.0**; the marble's fall animation fades it out in 0.75 s
  so it never reaches the bottom, but now the floor is in frame.
- the shaft gradient is rebuilt around what the camera can actually see: dark
  under the plate's own sawn edge, a **hot timber ledge at ~50% down**, then back
  into shadow. That lit ledge is the whole "there is wood inside this hole" cue.
- thin pits (<1.35 units) get a **0.07 funnel and no outer kerb** — the visible
  opening nearly doubles. Wide pits keep their trim.
- the pit floor texture vignette is much lighter (0.70 → 0.45) and the floor is
  warm (`#c8b49a`), so a chasm you can see the bottom of reads as a hole.
- verified: board 79's long chasm and board 77's row chasm both show a lit lip,
  a dark throat and a visible bottom.

**THE DESK (2).** `warm` blotter `#379060` → `#27563f` (deep bottle green), bench
`#0e1712` → `#150f0a` (warm near-black), and the lamp pool opacity 0.26 → 0.46.
The empty sides of the frame are now a warm dark desk with a pool of light on it
instead of a green void. Board 5 (cool palette) was already fine and is unchanged.

**THE PLANK (3).** Chamfered `RoundedBoxGeometry` body (the upright edge now
catches a highlight), a **brass hinge strip on the tipping edge**, mid-birch face
(`#c49a5e`) with dark end-grain bands top and bottom, and the pip replaced by two
**big oxblood chevrons driven down at the base** — it reads as "this one falls"
from the camera without any text.

**TWO NEW BOARDS — 79 The Knock-On, 80 The Last Order (80 total, all open).**
- **79 The Knock-On** (warm, sealed, 140 s, stars 44/80): a NEW SPATIAL IDEA.
  The chasm runs north-south, so the planks are hit **sideways** — the left lip
  tips right, the right lip tips left. Every crossing closes behind you, and the
  two gems in the half you started on can only be reached by toppling a plank
  from the far lip. A warden paces the strip the far planks stand on.
- **80 The Last Order** (rust, sealed, 200 s, stars 70/128): an L of two chasms
  cuts the plate into four quarters; five planks tip in three different
  directions, four gems seal the cup, a crusher bar rakes the middle and a hound
  is leashed to the cup's corner. Hardest board in the game.

### Verified with shot.mjs this round
`#sweep` = **80 boards, 0 errors** (after every edit, and again at the end).
Boards 1, 5, 77, 79, 80 photographed at 1280×720; board 79 played with the BFS
bot (tilt reads, checkpoint lights, 52-60 fps). Pause, win and drop panels all
shoot clean. **Zero console errors.**

### Still weak (honest list for round 26)
- **The 1-cell chasm is better but still thin.** The lit ledge helps; what it
  still lacks is *parallax* — nothing moves inside the gap when the board tilts.
  A second, deeper liner that shifts against the mouth on tilt would sell it.
- **The domino chevrons are invisible on sideways planks** (board 79): the face
  points along the fall direction, so from the camera you see the plank edge-on.
  A floor decal on the plate showing which way it tips would fix it.
- **No ghost / streak / replay** (problems 6, 7) — untouched two rounds running.
  This is still the biggest "one more try" gap in the game.
- **The menu still has no way in** (problem 8) and 80 tiny cards is a wall. A
  "CONTINUE ▸ board N" primary button + a filter/search would do it.
- **The HUD still covers the tray corners** (problem 9).
- **Star times on 77-80 are all guesses.** Nothing has ever *finished* a domino
  board; the bot cannot topple a plank. A domino-aware bot is still missing.
- Bands have no sag; SLIP still pays points nobody was told about (R19).

### Earlier rounds (condensed)
- **R24** THE DOMINO (topple a plank into a chasm — it becomes the bridge),
  77-78, gems as stone, quieter whirls and leash rings.
- **R23** rubber bands, whirls, 74-76. **R22** leather blotter, normal maps,
  light rig, brass hole collars, 72-73. **R21** camera fitted to the tray,
  honest objective line, 70-71. **R20** hound rig + walk cycle, night light, 69.
  **R19** FOV 24, hound telegraph + SLIP, cutter, 66-68. **R18** THE HOUND,
  63-65. **R17** plate/shelf value split, 61-62. **R16** frame fitted, brake,
  par bar, 59-60. **R15** board 1 rebuilt, THE NOTCH, 56-58. **R14** skim,
  seesaws, 54-55. **R13** flippers, 51-53. **R12** light split, ice, THE SWELL,
  49-50. **R11** drive/drag, the vise, 47-48. **R10** mirror glass, 45-46.
  **R9** magnet coils, medals, 42-44. **R8** mortars, 39-41. **R7** rosette
  goal. **R6** grid fit. **R5** zone textures. **R4** pits, bridges, gates,
  wardens, wreckers, conveyors, sealed cups. **R3** bumpers, spinners, movers,
  ice, mud, gems, combos, audio, skins. **R1-2** the toy.
