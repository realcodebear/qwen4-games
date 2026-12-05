# Marble Labyrinth — iteration notes

## Round 28 (TWO NEW PARTS: THE PRESS AND THE LEAP)

### The 10 worst things I saw when I started this round
1. **Nothing new had been added for a round.** 84 boards, every one built from
   parts shipped by round 25. The brief for this round was CONTENT.
2. **The level grid had already overflowed at 84 boards** and nobody noticed:
   the last row sat under the bottom of the frame because `fitLevelGrid` solved
   against `innerHeight` while `.card` is capped at `94vh` with `overflow:auto`
   — the overflow was a hidden scrollbar inside the panel.
3. **The goal cup is the dimmest thing on the board.** It is the objective and
   it renders as a faint gold ring; on boards 1, 39, 63, 77 and 87 you have to
   hunt for it.
4. **Gems read as pale blue plastic lumps**, not gems, and on the pale plate a
   sealed-cup board gives you no idea where they are.
5. **The hound is a dark blob with ears** (R20's rig still does not read at
   1280x720; on 63 and 87 it looks like a beetle).
6. **A chasm is still one thin dark band** — the 0.44 plate lip eats the shaft,
   unfixed since R26.
7. **The HUD cards still sit over the tray corners** (R25 #9, untouched).
8. **The gust bellows are two dark cones** (R27 #10, untouched).
9. **Star times on 77-87 are guesses** — nothing has ever finished a board past
   76, so no par has ever been measured.
10. **No ghost of your best run** (fifth round running).

### What changed
**NEW PART 1 — THE PISTON (`pistons:[{x,z,period,phase,power,reach}]`).**
A brass press that owns ONE cell. Two thick brass columns, a cross-head, a
flywheel that runs while the press is charged and stalls on the beat, a
hazard-striped iron skirt, and a bronze cell inlay with a bright ring so the
danger reads at rest. The cycle is 58% hang / 8% drop / 14% held / 20% ease up;
the lamp under the head flares for the last 22% of the hang, the head's shadow
tightens on the plate as it falls, and the slam itself is dust + ring pulse +
shake + hit-stop + rattle + a "CLACK" and a radial shove (`power` u/s, falling
off over `reach` cells) for anything in the cell or hugging it. It never
travels — unlike a sweeper or a warden the puzzle is a BEAT to be on, not a
line to dodge.

**NEW PART 2 — THE LAUNCH RAMP (`ramps:[{x,z,dir,power}]`).** The first thing
on the plate that answers SPEED instead of patience. A tilted plank on two legs
with a brass running surface, brass side rails and a polished lip bar. Roll over
it above 2.2 u/s and the board throws you: a real parabola along its lane, over
walls, pits and chasms, landing where `speed * power * CELL` put you (clamped to
the plate, and walked back off any hole so a leap can never be a suicide). Below
the minimum it is just a bump. A pulsing glow on the lip and a landing ring
painted ahead of the ramp show roughly where a decent roll goes — go faster and
you overshoot the ring.

**THREE NEW BOARDS — 85, 86, 87 (87 total, all open, no locks).**
- **85 The Press Line** (rust, 170 s, sealed, stars 54/96). Two shelves cut the
  plate into three lanes joined only at the far ends, and a press stands in each
  of those two DOORS — there is no way through without reading the rhythm.
  Three more press the middle of each lane, a warden paces the middle strip and
  two gems seal the cup.
- **86 The Leap** (cool, 150 s, stars 46/84). A full-width chasm, three ramps as
  the only crossings (two point south, one points back north for the trip home
  to the gem), corner shelves, a warden pacing the landing strip and a
  checkpoint pin on it. First board verified by rolling through it with
  shot.mjs: the marble crossed the chasm on a ramp and lit the pin.
- **87 The Forge** (rust, 185 s, sealed, stars 66/118) — the round's finale and
  the hardest board in the game: two full-width chasms, two ramps, three
  presses, a hound leashed to the cup corner and three gems.

**THE GRID FIT (problem 2).** `fitLevelGrid` now measures against the PANEL's
client box instead of the window, and after the estimate is applied it measures
the grid that is really on screen and walks the cards down 4 px at a time until
the last row is inside the frame. Verified at 1280x720 with 87 boards: all five
rows inside the frame, nothing cut.

**Level-grid thumbnails and the objective line** now draw and name the two new
parts (a bright ringed cell for a press, an arrow for a ramp), so the new boards
are readable from the menu.

### Verified with shot.mjs this round
`#all&sweep` = **87 boards, 0 errors**. Photographed: the menu at 1280x720
(87 cards, all inside the frame), boards 1, 39, 63, 77, 85 (three drafts of the
press and ramp), 86 (including a played run that crossed the chasm on a ramp)
and 87. **Zero console errors.**

### Still weak (honest list for round 29)
- **The goal cup is still the dimmest object on the board** — it was #3 on my
  list and I ran out of time. A lit column, a bigger rosette and a real bloom
  on it is the single highest-value fix left.
- **Gems are still pale plastic lumps**; they need a saturated core, a facet
  flash and a sparkle pool.
- **The hound is still a dark blob** with ears. It moves, so it is the second
  thing your eye lands on.
- **The chasm ledge** (thin inset rim over pits) is still undone — three rounds
  running.
- **The ramps read as small boxes at this camera angle.** The tilt is there but
  the plank is short; a longer plank, a curved lip and a painted launch lane
  would sell it. Nothing has yet been built that USES overshoot as a punishment
  beyond "you land near the warden".
- **The press frame is hidden behind the head from the game camera** — the
  columns and flywheel only read when the head is down. A wider stance would fix
  it.
- **HUD cards over the tray corners**, no ghost/replay, bands without sag,
  SLIP still pays undocumented points, and **no par time has ever been measured
  past board 76** (the bot cannot topple a plank, read a wind window or clear a
  press).

### Earlier rounds (condensed)
- **R27** the studio environment bake, the value pass, 83-84. **R26** chasm
  floor, menu CONTINUE, win headline, 81-82. **R25** frame, chasm depth, plank
  chevrons, 79-80. **R24** THE DOMINO, 77-78. **R23** rubber bands, whirls,
  74-76. **R22** leather blotter, normal maps, light rig, 72-73. **R21** camera
  fitted to the tray, honest objective, 70-71. **R20** hound rig, night light,
  69. **R19** FOV 24, hound telegraph + SLIP, cutter, 66-68. **R18** THE HOUND,
  63-65. **R17** plate/shelf value split, 61-62. **R16** frame fitted, brake,
  par bar, 59-60. **R15** board 1 rebuilt, 56-58. **R14** skim, seesaws, 54-55.
  **R13** flippers, 51-53. **R12** ice, THE SWELL, 49-50. **R11** drive/drag,
  the vise, 47-48. **R10** mirror glass, 45-46. **R9** magnet coils, medals,
  42-44. **R8** mortars, 39-41. **R7** rosette goal. **R6** grid fit. **R5**
  zone textures. **R4** pits, bridges, gates, wardens. **R3** bumpers, spinners,
  movers, gems, combos, audio, skins. **R1-2** the toy.
