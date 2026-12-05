# Marble Labyrinth — iteration notes

## Round 32 (ART DIRECTION — the room gets light, air and colour)

### The 10 worst things I saw when I started this round
1. **THE SHADOW SIDE OF THE TOY WAS A BLACK HOLE.** The key comes from the back
   left, so every face looking towards +X — the inside of the LEFT tray rail and
   the left flank of every shelf — received literally zero light and rendered as
   a pure black band a fifth of the tray wide. It has been in every single frame
   since round 6 and it is the first thing a reviewer notices.
2. **THE FRAME MATERIAL WAS PAINTED BLACK.** `MAT.frame = wall × 0.30`, so the
   tray — a quarter of the picture — was the darkest object in it. A dark walnut
   rail is not a hole in the desk.
3. **THE BLOTTER WAS INVISIBLE (round 22, again).** A mid-grey hide vignetted to
   86% black, tinted by the palette and put through ACES, lands at the same value
   as the bench underneath it. Ten rounds of "the board stands on a colour" and
   there was no colour: the whole bench was one brown gradient.
4. **THE ROOM HAD NO AIR IN IT.** No beam, no haze, nothing connecting the bench
   to the backdrop: the top third of every frame was empty flat brown and the
   "warm lamp" was only ever something the objects received.
5. **THE BRASS RULE WAS SLICED IN HALF BY THE WINDOW EDGE** in every frame since
   round 5 — a cropped prop reads as a rendering bug, not scenery. The pencil
   floated on the left with nothing to do.
6. **THE BUMPER WAS A RED BILLIARD BALL ON A GREY WASHER.** At board scale a bare
   hemisphere reads as scenery and you cannot tell a bumper from a marble until
   you hit it. Nothing on it said "toy".
7. **A GEM ON A PALE PLATE WAS A BLUE DOT.** Three pixels of facet at play
   distance: the collectible read as a stain on the wood, not as a thing.
8. **THE KEY LEGEND WAS THE LEAST READABLE TEXT IN THE GAME.** 9px, grey-brown,
   62% opacity, painted straight onto a dark bench — and it lists the only three
   controls a new player does not guess.
9. **THE `cool`/`moss` PALETTES RENDERED AS GREY-OLIVE MUD** under that same dead
   bench, so two of the six moods were "brown".
10. **94 BOARDS AND NO NEW IDEA SINCE R30.** 90-93 were all "the cup moves".

### What changed
**THE DARK SIDE IS LIT NOW (1, 2).** A new shadowless `LIGHTS.bounce`
(`#9fb6e8` 0.85) comes in from the opposite quarter to the key, so the faces the
key cannot reach get a COOL side instead of no side, and `MAT.frame` went from
wall × 0.30 to × 0.46. The left rail is walnut with a lit top, a mid side and a
shadow behind it — the same reading the right rail has always had. Camera fill
0.42 → 0.52.

**THE BOARD STANDS ON A COLOUR (3).** The hide's base grey went 0x8d → 0xc2 and
its vignette stops at 58% instead of 86%, and the palette tint is applied at
×1.28. Every board now sits on a lit leather blotter — bottle green under the
maple, oxblood under the rust — instead of on more wood. (×2.1 was tried first
and turned the frame into a green screen; 1.28 is the value where it reads as a
mat and not as a wall.)

**THE ROOM HAS AIR (4).** `window.__shaft`: one additive cone from the lamp spot
down over the tray, with a vertical fade (bright at the lamp, gone at the plate)
multiplied by a feathered horizontal profile, drifting dust inside it. At 0.055
it is a suggestion rather than a wedge — 0.115 showed a hard silhouette across
the top of the frame, which is worse than nothing.

**NOTHING IS CROPPED ANY MORE (5).** The rule is 4.7 long instead of 6.4 and sits
at (-9.5, -4.4) rotated -0.62 — whole, in the lamp, filling the dead top-left.
The pencil moved to the lit right-hand corner beside the rack.

**THE BUMPER IS A TOY PART (6).** Lacquered oxblood dome with a cream racing band
painted round its shoulder, a brass knob on top, a brass bezel (chrome is the
marble's metal, not the toy's), a painted target ring on the plate so it is
legible from straight above, and a contact shadow so it sits on the wood.

**THE GEM HAS A COLUMN OF LIGHT (7).** A thin additive cone standing over each
stone — the diamond-case trick — so a gem is findable from across the plate. It
is deliberately thin and faint (r 0.055→0.20, opacity 0.10): the first pass was a
fat blue cone that swallowed the crystal and turned every gem into a traffic
cone.

**THE LEGEND IS A BRASS TAB (8).** Its own plate, border and inner highlight,
10px at 92% — readable over the bench at a glance.

### NEW BOARD — 94 The Two Looms (94 total, all open, no locks)
Two pulse-floor channels at RIGHT ANGLES whose waves run in OPPOSITE directions
(the vertical loom uses a negative `step`), so the safe beat of one is the unsafe
beat of the other and there is no rhythm you can memorise and repeat. The
vertical loom also splits the top half of the plate in two, so the two gems up
there are only reachable through the tiles; the third sits in the far bottom band
behind a warden. moss, 200 s, sealed ×3, stars 74/130.

### Verified with shot.mjs this round
`#sweep` = **94 boards, 0 errors**. Photographed: the 94-card grid at 1280x720
and 1280x420 (xs pass, every card inside the frame); boards 1, 12, 44 and 94 in
play with the new light rig, blotter, rule, pencil, bumpers and gems. **Zero
console errors** at every step.

### Still weak (honest list for round 33)
- **THE PICTURE IS STILL DARK AND THE CORNERS ARE STILL EMPTY.** The bench reads
  now, but a 16:9 frame around a square tray still leaves ~250px of mat down each
  side and nothing lives there. The tray cannot get bigger without hiding under
  the HUD, so the answer is props or a shallower camera, not more light.
- **THE LIGHT SHAFT IS A GUESS.** 0.055 is subtle enough to be safe but it is
  also close to invisible on the dark palettes; it has never been tuned per
  palette and it does not move with the board tilt.
- **THE BLotter × 1.28 IS TUNED ON THE WARM PALETTE ONLY.** `ink` and `void` have
  near-black pads and may still read as "no mat at all"; `cool` was not checked
  since the change.
- **No ghost / replay / dare mode** — NINTH round running. This is the single
  biggest missing feature in the game.
- **THE PAR TIMES ON 92-94 ARE GUESSES.** No par has ever been measured past
  board 91; 94's 74/130 is a feel, not a measurement.
- **WALLS STILL READ AS EXTRUDED BOXES.** The AO decal, the brass coping and the
  new bounce all help, but there is no chamfered top edge and no base gradient on
  the vertical faces — the maze is still boxes with a line on top (R28).
- **THE PRESS FRAME IS HIDDEN BEHIND ITS HEAD** and the ramps still read as small
  boxes (R28).
- **Board 92's middle band is still sparse** and still the most drops of any
  board tested.
- **THE MARBLE IS A PEARL, NOT CHROME.** The studio bake is there but at board
  scale the player's ball is a white bead with a blue ribbon; the "polished
  steel" of the brief is the one hero asset that still does not deliver.
- **The rolling sound has never been A/B'd** against speed on wood, and the
  marble's own audio smear is still missing.

### Earlier rounds (condensed)
- **R31** grid fit at any height, hover magnifier + legend line, compact HUD tab,
  wood win panel, foil confetti, marble motion smear, 92-93.
  **R30** ball ground ring, slow-mo win, wood panel, struck medals, 90-91.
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
