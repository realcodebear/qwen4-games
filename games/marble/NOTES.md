# Marble Labyrinth — iteration notes

## Round 29 (THE FRAME, THE BEACON, AND A GOAL THAT MOVES)

### The 10 worst things I saw when I started this round
1. **THE MAZE WAS A POSTAGE STAMP.** The camera fit reserved room for a 70%-of-
   full-lean pose that the player almost never holds, so on every board the plate
   filled ~57% of the frame width and a third of the screen was empty desk with a
   ruler on it. The thing you actually read was tiny.
2. **THE HUD SAT ON THE MAZE.** The objective card is 335x130 and the timer card
   220x175, pinned in the corners of a tray that fills the frame. On board 87 the
   card covered a gem and a whole lane (R25 #9, still open after four rounds).
3. **The goal cup was still the dimmest object on the board** (R28 #3, R27, R26…).
   It is the objective and it read as a faint gold sticker on pale wood.
4. **Gems were pale blue plastic lumps** — envMapIntensity 3.4 + iridescence +
   white sheen washed every facet to white (R28 #4).
5. **The hound was a GREY pebble, lighter than the plate it stalked.** metalness
   0.22 + clearcoat + a bright studio bake (R28 #5).
6. **No rolling juice at all**: a marble crossing the plate leaves nothing, and
   the board reads as a still image until something hits it.
7. **The win has no moment** — the panel appears over a dimmed static board.
8. **The level grid is unreadable at 89 cards** (55px thumbnails, names at 6px),
   and the last row of nine floats alone under four full rows.
9. **Every one of the 87 boards had a FIXED cup.** The whole game asked "how do I
   get over THERE" and never once "where is there".
10. **Nothing in the game changes shape between attempts** — no replay hook.

### What changed
**THE FRAME (1).** `TILT_FIT` 0.7 → 0.26 and the lean multiplier 1.25 → 1.0. The
fit points still cover the rails, the brass corner caps and the tray underside,
but they no longer reserve a metre of desk for a diagonal lean. The plate, the
walls and the marble are ~40% bigger on every board, at every size. Verified on
boards 1, 39, 63, 87.

**THE HUD GETS OUT OF THE WAY (2).** Six seconds after a board starts — long
enough to read the objective — both corner panels COMPACT: the objective card
fades to a 13% ghost, and the timer card drops the par bar, drop counter and
score line to leave just the clock and the objective chips. Both come straight
back when the pointer moves onto the objective card, and reset on every restart.
No pointer-events, so drag-to-tilt still sees the whole window.

**THE GOAL IS NOW A BEACON (3).** Additive gold on lit wood adds nothing — the
plate is already near white there — so the cup got the two things that DO read:
CONTRAST and HEIGHT. A dark machined bezel ring with a brass lip interrupts the
plate around the cup; the light column is 40% taller and twice as opaque and
turns; a hovering halo bobs and spins over it; a hot core breathes in the throat;
`cupLight` went 2.6 → 5.2 (9 in the dark). It is now the first thing the eye
lands on from any cell of the plate.

**GEMS ARE SAPPHIRES (4).** Saturated body colour (#0d6bd8), emissive heart,
envMapIntensity 3.4 → 1.15 so the facets stay coloured, sheen and most of the
iridescence gone, an additive octahedral core pulsing out of step with the turn,
and the stone 10% bigger.

**THE HOUND IS A SILHOUETTE (5).** Matte charcoal-bronze coat (metalness 0.05,
roughness 0.86, envMapIntensity 0.14), near-black legs and snout, hotter eyes,
and an inverted-hull outline shell on the body and head so the dog has a hard
dark edge against the plate from a top-down camera.

**NEW PART: THE SLIDING CUP (`movGoal:{axis,from,to,speed,phase}`).** The goal
rides a railed brass channel between two end cells on an eased stroke that dwells
at each end. `goalAt` moves with it, so capture, the light, the thumbnail and the
objective line all follow; it drags brass dust and a trail behind it; the two end
cells wear stop-plates and the thumbnail draws the whole stroke as a dashed rail.

**THE MARBLE KICKS DUST OFF ITSELF (6, half-fixed).** Above 1.4 u/s the ball now
throws a speed-scaled skirt of plate dust off its trailing edge, lays a warm smear
along the line it has travelled, and adds a streak once it is genuinely fast.
Pooled, no per-frame allocation, silent below the threshold so a careful slow
roll stays quiet. The board no longer reads as a still image.

**TWO NEW BOARDS — 88, 89 (89 total, all open, no locks).**
- **88 The Chase** (cool, sealed ×2, stars 52/94). The cup runs an eight-cell lane
  along the bottom third, a warden paces the row above it, two gems seal the cup
  and two bumpers sit on the approach.
- **89 The Long Chase** (rust, 195 s, sealed ×3, stars 62/112) — the round's
  finale and the hardest board in the game: an ELEVEN-cell stroke down the middle
  strip, which is fenced off by two full-width chasms with one plank each, three
  gems (one of them sitting in the lane), a hound leashed to the bottom strip and
  a warden on the top row.

### Verified with shot.mjs this round
`#all&sweep` = **89 boards, 0 errors** (twice, before and after the board edits).
Photographed: the menu at 1280x720 with 89 cards (all five rows inside the
frame), boards 1, 39, 63, 87 before and after, the new HUD dim, boards 88 and 89
in play (the cup riding its rail, dust behind it, a bot run on 88 that took a gem
and dropped once), and the win moment on board 1. **Zero console errors.**

### Still weak (honest list for round 30)
- **Rolling juice is only half done** (problem 6): the dust skirt and smear exist
  now, but there is still no rolling SOUND that follows speed on wood, no motion
  smear on the marble itself, and the dust is a little too white/opaque at speed.
- **The win still has no moment** (problem 7): confetti fires at the cup but the
  panel is up 1.5 s later over a dimmed board. It wants a slow-mo beat, a flash
  and a delayed panel.
- **The level grid is still unreadable** (problem 8) and the nine-card last row
  floats. A hover preview pane (big thumbnail + name + objective + best) would
  fix legibility without breaking the fit.
- **No ghost / replay / dare mode** (problem 10) — sixth round running.
- **The chasm lip** is still a thin inset band on wide pits; only 1-cell chasms
  get the full brass coping (four rounds running).
- **The press frame is still hidden behind its head** and the ramps still read as
  small boxes (R28).
- **Star times on 88-89 are guesses** — the bot cannot chase a moving cup, so no
  par has ever been measured past board 87.
- **The bezel ring around the cup can read as a hole** on the dark palettes
  (board 88) — it wants a warmer, thinner inlay there.

### Earlier rounds (condensed)
- **R28** the press, the launch ramp, 85-87. **R27** studio bake, value pass,
  83-84. **R26** chasm floor, menu CONTINUE, win headline, 81-82. **R25** frame,
  chasm depth, plank chevrons, 79-80. **R24** THE DOMINO, 77-78. **R23** rubber
  bands, whirls, 74-76. **R22** leather blotter, normal maps, light rig, 72-73.
  **R21** camera fitted to the tray, honest objective, 70-71. **R20** hound rig,
  night light, 69. **R19** FOV 24, hound telegraph + SLIP, cutter, 66-68.
  **R18** THE HOUND, 63-65. **R17** plate/shelf split, 61-62. **R16** frame
  fitted, brake, par bar, 59-60. **R15** board 1 rebuilt, 56-58. **R14** skim,
  seesaws, 54-55. **R13** flippers, 51-53. **R12** ice, THE SWELL, 49-50.
  **R11** drive/drag, the vise, 47-48. **R10** mirror glass, 45-46. **R9** magnet
  coils, medals, 42-44. **R8** mortars, 39-41. **R7** rosette goal. **R6** grid
  fit. **R5** zone textures. **R4** pits, bridges, gates, wardens. **R3** bumpers,
  spinners, movers, gems, combos, audio, skins. **R1-2** the toy.
