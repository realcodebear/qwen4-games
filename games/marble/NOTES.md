# Marble Labyrinth — iteration notes

## Round 31 (BUGS, CONTROLS, CAMERA & GAME FEEL — the catalogue gets legible)

### The 10 worst things I saw when I started this round
1. **THE LEVEL GRID WAS SLICED OFF AT SHORT WINDOWS.** At 1280x400 the last three
   rows hung past the bottom edge of the frame with no scrollbar and no way to
   reach boards 73-91. Nine rounds of "the grid must fit at any size" and it never
   did — because `fitLevelGrid` measured the ceiling from the PROGRESS LINE's
   bottom edge, and under 560px of height that line is `display:none`, so its rect
   was **0** and the grid was solved against ~360px of space that did not exist.
2. **THE CATALOGUE WAS UNREADABLE AND NOTHING COULD BE INSPECTED.** 91 boards
   solve to 48-56px cards with 6px names. Eighth round running. There was no way
   to read a board without committing to a click on it.
3. **THE HUD DIM WAS THE WORST OF BOTH WORLDS.** After 6s the objective card went
   to `opacity:.13` — still sitting on the tray, now a grey smear you could not
   read and could not ignore. Worse than showing it or hiding it.
4. **THE OBJECTIVE CARD COVERED THE TRAY'S LEFT RAIL** for the first six seconds
   (R29 #2, R30, half-fixed). 280px of text column over the top-left corner cells.
5. **THE WIN PANEL WAS A BLACK SLAB.** Round 30 "built it like the tray" but the
   face was still `#3b2c1e → #120e0b`, which renders as flat charcoal: the wood
   grain and the lamp bloom were invisible and the panel had no more character
   than the grey box it replaced.
6. **THE CONFETTI WAS FIVE SHADES OF CREAM.** On near-white maple it read as dust
   and dead pixels, not a celebration — `metalness .15`, no accent colours.
7. **THE MARBLE HAD NO MOTION SMEAR.** A chrome ball at speed is a grey blur with
   no direction; the eye loses it for a third of a second every time it crosses
   the plate. There was a ground-level dot trail, which is not the same thing.
8. **CORNER GEMS AND BUMPERS SIT ON THE RAIL.** Every board that puts a gem in
   cell (1,1)/(11,11) — 44, 91, 92, 93 — renders the gem half-buried in the tray
   frame, so it reads as scenery instead of a pickup.
9. **THE COMPACT HUD TOOK THE CLOCK'S PLACE.** When the timer card compacts it
   keeps the digits but drops the par bar, and the objective card had nothing
   left to say — no board identity, no "how do I get this back".
10. **ONLY 91 BOARDS AND NO NEW IDEA SINCE R30** — 90/91 were both "the cup
    moves", so the last two rounds added one mechanic and its harder copy.

### What changed
**THE GRID FIT IS REAL NOW (1).** `fitLevelGrid` measures its ceiling from the
grid's OWN top edge (`elLvls.getBoundingClientRect().top`) instead of the header's
bottom, so whatever the header did — collapsed, hidden, resized — the number is
right. A THIRD pass (`.xs`: thumbnail + number only, ~45% of the height) covers a
window too short for names, and if even that will not fit the grid gets
`#lvls.ovf` — its own scroll area with a brass scrollbar and a `--ovfh` ceiling —
so a card is never simply sliced off. Verified: **1280x420 shows all 93 cards
inside the frame**, no scrollbar needed; 1000x560 and 1400x900 also fit.

**HOVER MAGNIFIES + THE LEGEND LINE (2).** Pointing at a card lifts it out of the
grid at **1.75x** (`.lv:hover`, overflow:visible on the menu card so it can escape
the frame) and the progress line above the grid is temporarily REPLACED by that
board's full record — `23 · LOCKSMITH — brass keys, iron shutters — key plates &
shutters — not played · 3★ under 24s`, or best time, gems, medals and score once
you have played it. `showInsp`/`hideInsp`; the grid stays the map, the line
becomes the legend. Nothing is ever clicked blind.

**THE DIM COMPACTS INSTEAD OF SMUDGING (3, 9).** `#hud.playdim` is now
`opacity:1` with the paragraph, hint and tagline folded away: what is left is a
small brass tab reading `BOARD 92 — THE ESCALATOR · move here for the objective`.
Board identity survives, the smear is gone, and the card says how to bring the
rest back. Delay 6s → 4.5s.

**THE CARD STOPPED SITTING ON THE MAZE (4).** Objective column 280px → 230px,
hint 284px → 236px, plate moved to `left:14px;top:14px`. On board 1 and board 92
the top-left rail and its corner cells are now clear from frame one.

**THE PANEL IS ACTUALLY WOOD (5).** Face lightened to `#6b5133 → #241a12`, grain
opacity nearly doubled, a stronger lamp bloom from above plus a warm bounce from
below, deeper inner shadow, brighter outer bloom. It now reads as the same
lacquered timber as the tray in the same light.

**THE CONFETTI IS FOIL (6).** metalness .15 → .72, roughness .42 → .24,
envMapIntensity .9 → 1.5, chips 15% larger, and two accents (coral `#ff5f4a`,
teal `#53d8c4`) so the burst has contrast against the plate it lands on.

**THE MARBLE WEARS A MOTION SMEAR (7).** `ballSmears[]` — one additive quad per
marble lying on the plate, aligned with the velocity (`rotation.z = -atan2`),
stretched 0.9 → 4.3 units with speed and faded in below 1.9 u/s. Pooled, no
allocation, hidden on reset and whenever the marble is not rolling.

**TWO NEW BOARDS — 92, 93 (93 total, all open, no locks).**
- **92 The Escalator** (cool, 185 s, sealed ×3, stars 64/116). The first board
  whose CHEAP ROUTE IS A LIE: two full-width chasms with ONE plank each fence the
  plate into three bands, the top conveyor runs 1.9 u/s in the direction you do
  NOT want, and both gems sit at the far walls of the two belts — so you have to
  ride each belt to its end, cross at the far bridge, and then fight the top belt
  all the way back to the cup at (1,1).
- **93 The Carousel** (rust, 205 s, sealed ×3, stars 76/134). The first board
  that stacks TWO rotations: a CIRCULAR swell (q:PI/2) rolls the whole plate so
  the downhill direction walks the compass once per period, under the widest orbit
  in the game (r 4.6), with the hub whirl throwing out anything that cuts across
  the middle and four presses working the diagonals the ring crosses.

### Verified with shot.mjs this round
`#sweep` = **93 boards, 0 errors**. Photographed: the 93-card grid at 1280x720,
1280x420 (xs pass, all cards inside the frame), 1000x560 and 1400x900; the hover
magnifier and the legend line; board 1 with the narrow objective card; the
compact HUD tab on board 92; the motion smear at speed; the CUPPED beat and the
recoloured panel; boards 92 and 93 in play. **Zero console errors** at every
step, 60 fps in every bot run.

### Still weak (honest list for round 32)
- **Corner gems/bumpers still sit on the rail (8)** — I ran out of time for it.
  The fix is to inset any prop in cell 1 or 11 by ~0.22 toward the centre of the
  plate (mesh AND collider together) at build time; it touches every board, so it
  needs a full sweep afterwards.
- **No ghost / replay / dare mode** — eighth round running.
- **The par times on 92-93 are guesses.** The bot cannot fight a conveyor or an
  orbiting cup, so no par has ever been measured past board 91.
- **Board 92's middle band is sparse** — one wall, three holes and a warden in a
  band five cells deep; it reads as empty compared to the busy top and bottom
  bands. It also has the most drops of any board I have tested.
- **The `cool` palette is drab** — 90 and 92 both render as grey-olive and lose
  the varnished-toy warmth every other board has. A value/saturation pass on that
  palette is owed.
- **The plate is still washed out** on the warm palettes: near-white maple with
  soft blob shadows, no contact shadow under the walls.
- **The press frame is still hidden behind its head** and the ramps still read as
  small boxes (R28).
- **The rolling sound has never been A/B'd** against speed on wood, and the
  marble's own audio smear (doppler/grain) is still missing.

### Earlier rounds (condensed)
- **R30** ball ground ring, slow-mo win, wood panel, struck medals, 90-91.
  **R29** frame fit, HUD compact, goal beacon, sapphire gems, hound, 88-89.
  **R28** press, launch ramp, 85-87. **R27** studio bake, value pass, 83-84.
  **R26** chasm floor, menu CONTINUE, win headline, 81-82. **R25** frame, chasm
  depth, plank chevrons, 79-80. **R24** THE DOMINO, 77-78. **R23** rubber bands,
  whirls, 74-76. **R22** leather blotter, normal maps, light rig, 72-73.
  **R21** camera fitted to the tray, honest objective, 70-71. **R20** hound rig,
  night light, 69. **R19** FOV 24, hound telegraph + SLIP, cutter, 66-68.
  **R18** THE HOUND, 63-65. **R17** plate/shelf split, 61-62. **R16** frame
  fitted, brake, par bar, 59-60. **R15** board 1 rebuilt, 56-58. **R14** skim,
  seesaws, 54-55. **R13** flippers, 51-53. **R12** ice, THE SWELL, 49-50.
  **R11** drive/drag, the vise, 47-48. **R10** mirror glass, 45-46. **R9** magnet
  coils, medals, 42-44. **R8** mortars, 39-41. **R7** rosette goal. **R6** grid
  fit. **R5** zone textures. **R4** pits, bridges, gates, wardens. **R3**
  bumpers, spinners, movers, gems, combos, audio, skins. **R1-2** the toy.
