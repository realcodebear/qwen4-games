# Marble Labyrinth — iteration notes

## Round 30 (FULL PLAYTHROUGH POLISH: THE MARKER, THE MOMENT, THE PANEL)

### The 10 worst things I saw when I started this round
1. **THE MARBLE WAS STILL A GREY PEBBLE.** On a busy board (44, 63, 89, 90) the one
   object you control was the least findable thing on the plate. The additive
   "you are here" pool cannot win against near-white maple — it reads at speed
   and vanishes at rest.
2. **THE WIN HAD NO MOMENT** (R29, R28, R27…). Confetti fired, 0.85 s later a
   panel covered the board. No beat, no slow-down, nothing to feel.
3. **THE PANEL WAS A GREY BOX.** Every other object in the game is varnished wood
   with a brass edge; the one panel you look at after every win was a flat
   charcoal rectangle with square corners and no grain.
4. **THE THREE MEDALS WERE THREE IDENTICAL GOLD DISCS** — you could not tell
   which medal you had just taken without reading the caption.
5. **THE "S" BADGE MEANT NOTHING.** A lone letter in a gold circle, top right of
   the panel, with no label. Six rounds of players have never known it is a rank.
6. **THE STAR THRESHOLDS WERE 10px AT 42% OPACITY** — the single most useful line
   on the panel ("what do I beat for 3 stars") was the least readable thing on it.
7. **R RESTARTS AND P PAUSES AND NOTHING EVER SAID SO.** A player who drops the
   marble six times had no idea a key existed; the HUD had a LEVELS button and
   nothing else.
8. **THE TOAST WAS A SMEAR OF COLOURED TEXT** on a dark scrim ("GO", "CUPPED",
   "CRUSHED", "3 gems to go") — it fought the brass-and-maple language of
   everything else and at 21px it was the loudest thing on screen.
9. **THE LEVEL GRID IS STILL UNREADABLE** at 91 cards (55px thumbs, 6px names) and
   the last row still floats alone. Third round running (R29 #8).
10. **No ghost / replay / dare mode** — seventh round running.

### What changed
**THE MARBLE WEARS A GROUND RING (1).** New `makeBallRingTex()` — a hard-edged
machined ring painted on the plate under the ball, tinted with the skin ribbon
colour. The texture is drawn WHITE + BLACK only and the mesh multiplies it, so
the baked keylines stay black: a dark edge on a bright plate, which is the one
thing an additive glow cannot do. It follows the ball in every live state, spins
with speed, pulses gently at rest, and is hidden the instant the ball is cupped
or falling (a stray ring was left on the plate in the first test shot).

**THE WIN IS NOW A MOMENT (2).** `slowMoT` scales the SIMULATION dt to 0.34 for
1.25 s while the camera, confetti and panel keep real time: the cup takes the
ball in treacle. Plus a 0.07 s hit-stop, `flash` 0.16 → 0.40, shake 0.22 → 0.30,
a "CUPPED" banner, a second 70-chip volley 0.62 s later, and the panel delayed
0.85 s → 1.55 s so the beat actually lands. `slowMoT`/`hitStopT` reset on every
level start.

**THE PANEL IS BUILT LIKE THE TRAY (3).** Lacquered wood face (two repeating
gradients + a lamp bloom from above), a doubled brass keyline with an inner
hairline, deeper drop shadow and a warm outer bloom, 10px corners, and a
`doneIn` swing-in so it arrives instead of appearing.

**ONE STRUCK SHAPE PER MEDAL (4).** Clock disc, turned diamond, star (clip-path).

**THE SEAL IS LABELLED (5).** `#rankBadge::after` prints "rank" under the coin.

**THE THRESHOLDS READ (6).** `#statLine .par` 10px/42% → 11px/80% in warm brass.

**THE KEYS ARE ADVERTISED (7).** A `#keyHint` line over the empty desk above the
instrument panel: "R restart · P pause · M sound · drag the desk to tilt". It
shows with the LEVELS button and hides with it.

**THE BANNER IS A STRUCK PLATE (8).** Dark lacquer face, brass keyline and
bottom edge, uppercase, letter-spaced, with a shadow instead of a scrim.

**TWO NEW BOARDS — 90, 91 (91 total, all open, no locks).**
- **90 The Ferry** (cool, 175 s, sealed ×2, stars 60/108). The FIRST VERTICAL
  sliding cup: it runs the right lane top to bottom, which is the lane the player
  has always used as a wall. Two shelves fence the plate into three bands with
  the doors at alternating ends, a conveyor drags you along the bottom band
  toward the cup's lower berth, a warden works the middle band. Verified live:
  the bot rode the plate while `goal` walked from z -4.1 to +5.5.
- **91 The Mill Race** (moss, 200 s, sealed ×2, stars 70/126). The first board
  where the moving cup and the moving floor AGREE: four conveyors make a square
  ring, the cup orbits inside that ring, a whirl in the hub throws anything that
  cuts across the middle back out, and two presses slam the diagonals the ring
  crosses. Ride the current instead of chasing it.

### Verified with shot.mjs this round
`#sweep` = **91 boards, 0 errors**. Photographed: the menu at 1280x720 with 91
cards (all five rows inside the frame, last row centred), board 1 from the first
frame to the win panel, boards 44 and 90 in play, board 91 at rest, the HUD with
the new key hint, the CUPPED beat, and the restyled panel. A bot run on board 90
took 20 s with 0 drops at **60-61 fps**. **Zero console errors** at every step.

### Still weak (honest list for round 31)
- **The level grid is still unreadable** (problem 9) and the last row still
  floats. The fix I would run: a hover/selection INSPECTOR pane — a big
  thumbnail, name, tag, objective, best time and stars in one panel that appears
  over the grid on hover, so the grid only has to say "which one", not "what".
- **No ghost / replay / dare mode** (problem 10) — seventh round.
- **The vertical conveyor chevrons on 91 need a second look**: the ring reads
  correctly in a still but I never confirmed the up/down arrow headings against
  a moving marble, and 91 is the first board in the game with a vertical belt.
- **The star times on 90-91 are guesses** — the bot cannot chase a moving cup,
  so no par has ever been measured past board 89.
- **The objective card still covers the tray's left rail** for its first six
  seconds (R29 #2, half-fixed): it compacts, but the overlap is still there.
- **The plate is still washed out** on the warm palettes — near-white maple with
  soft blob shadows; a value/contact-shadow pass is still owed.
- **The press frame is still hidden behind its head** and the ramps still read as
  small boxes (R28).
- **Rolling sound** exists (`rollGain`) but I never A/B'd it against speed on
  wood this round; the marble's own motion smear is still missing.

### Earlier rounds (condensed)
- **R29** frame fit, HUD compact, goal beacon, sapphire gems, hound silhouette,
  sliding cup, dust skirt, 88-89. **R28** press, launch ramp, 85-87.
  **R27** studio bake, value pass, 83-84. **R26** chasm floor, menu CONTINUE,
  win headline, 81-82. **R25** frame, chasm depth, plank chevrons, 79-80.
  **R24** THE DOMINO, 77-78. **R23** rubber bands, whirls, 74-76.
  **R22** leather blotter, normal maps, light rig, 72-73. **R21** camera fitted
  to the tray, honest objective, 70-71. **R20** hound rig, night light, 69.
  **R19** FOV 24, hound telegraph + SLIP, cutter, 66-68. **R18** THE HOUND,
  63-65. **R17** plate/shelf split, 61-62. **R16** frame fitted, brake, par bar,
  59-60. **R15** board 1 rebuilt, 56-58. **R14** skim, seesaws, 54-55.
  **R13** flippers, 51-53. **R12** ice, THE SWELL, 49-50. **R11** drive/drag,
  the vise, 47-48. **R10** mirror glass, 45-46. **R9** magnet coils, medals,
  42-44. **R8** mortars, 39-41. **R7** rosette goal. **R6** grid fit.
  **R5** zone textures. **R4** pits, bridges, gates, wardens. **R3** bumpers,
  spinners, movers, gems, combos, audio, skins. **R1-2** the toy.
