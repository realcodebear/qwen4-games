# Marble Labyrinth — iteration notes

## Round 27 (THE TOY WAS LIT BY A 30% ROOM)

### The 10 worst things I saw when I started this round
1. **The "polished steel marble" rendered as a dirty grey bead.** `scene.environment`
   is the grey RoomEnvironment at `environmentIntensity 0.30`, and a metal takes
   ALL of its light from the environment. Every shiny thing on the board — the
   hero marble, the brass collars, the gems — was lit by 30% of a grey box.
2. **The brass was ochre paint, not metal** (same cause). The hole collars, the
   rim coping and the spare marbles had no highlight anywhere.
3. **The gems were flat cyan blobs** — `envMapIntensity 4.2` multiplied by a 0.30
   environment is 1.26: nothing. R20 and R24 both fought this and never found it.
4. **Every shelf SIDE rendered black.** Walls were stained to 66% of the palette
   colour and lit from one side; from this camera the side face is most of what
   you see of a shelf, so the maze read as black bars on a pale plate.
5. **The R26 chasm fix overshot**: the shaft's hot band was brighter than the
   plate around it, so a chasm read as a glowing orange BOX, not a hole.
6. **The bench pool of light was washing the picture out** — the empty sides of
   the frame came up mid grey-brown, and with everything warm the whole image
   read hazy and low-contrast.
7. **No cool/warm separation**: one hue from the marble to the far wall.
8. **Only 80 boards, and nothing new had been added for a round.**
9. **Board 83's first draft was unreadable** — I put funnel walls either side of
   the bridge and they hid the chasm completely.
10. **The gust bellows read as two dark cones** in the middle of board 83 — the
    one piece of art on that board that looks like a placeholder.

### What changed
**THE ENVIRONMENT (1, 2, 3, 7) — the headline fix.** A second, hand-painted
environment: `makeStudioTex()` draws a 512x256 equirectangular studio (warm
ceiling → dark bench horizon → near-black floor, one hot lamp disc, a cool
window on the far side, a long tube-light streak, and a bounce card low down),
baked through `PMREMGenerator.fromEquirectangular` into `ENV_STUDIO`. It is
assigned **per material**, so the hero objects get a real reflection without the
room going any brighter:
- marble: `envMap ENV_STUDIO`, intensity 2.5, metalness 0.96, roughness 0.085,
  a 10% emissive so it is never black. It is now the brightest object on the
  bench — chrome with a hard lamp highlight and a cool window edge;
- gems: `envMapIntensity 3.4` + a deeper emissive core, so the facets flash;
- `brass`, `brassDark`, `steel`, `holeLip`, `cap`: all on the studio bake.
  **Second pass**: at 1.5 the rim coping came back as one blown white streak
  (the exact artifact R19 removed) — `cap` is now roughness 0.5 / intensity 0.6.

**THE VALUE PASS (4, 5, 6, 7).** Wall stain 0.66 → **0.82** and chamfer 0.5 →
0.62, so a shelf is a lit top, a mid side and a shadow behind it instead of a
black bar. Key 3.7 → 3.9, rim 1.35 → 1.5, fill 0.34 → 0.42, exposure 1.02 →
0.99, and both additive bench pools pulled down (0.46→0.34, 0.34→0.26) so the
tray is the bright thing again. Shaft band peak #dcaa66 → **#9a7238** and the
pit floor #b9a184 → **#8a7358**: the chasm is dark again but still has a bottom.

**TWO NEW BOARDS — 83 The Bellow Yard, 84 The Night Shift (84 total, all open).**
- **83 The Bellow Yard** (cool, sealed, 170 s, stars 56/100) — a NEW IDEA: the
  difficulty is in the air, not on the plate. A two-row chasm runs the full width
  and exactly ONE plank crosses it, standing in a bellows lane: two brass bellows
  fire down that lane on opposite phases, so the bridge is your ally for a beat
  and your shove for the next. Warden paces the top room, 3 gems seal the cup,
  a checkpoint pin sits at the head of the bridge.
- **84 The Night Shift** (ink, dark, 185 s, stars 64/116) — the second new idea.
  Board 11 is dark and empty; this is the dark board with a ROUTE. Four waypoint
  pins must be lit IN ORDER and the cup stays sealed until they are, so the board
  is a chain of short hops in the dark, each pointed at by the pin you just lit.
  Two whirls turn the middle and a hound is leashed to the last room.

### Verified with shot.mjs this round
`#sweep` = **84 boards, 0 errors** (twice, after the last edit). Photographed:
boards 1, 6, 77, 83 (two drafts), 84 at 1280×720; the menu at 900×560 and
1600×900 with all 84 cards (grid fits, nothing cut off). **Zero console errors.**

### Still weak (honest list for round 28)
- **The plate is still the flattest thing on the board.** It is a big pale field
  with a soft lamp pool; there is no grain-direction lighting, no sheen gradient
  and no reflection of the tray on it. A clearcoat anisotropy or a subtle
  screen-space sheen would be the next real gain.
- **The chasm is dark again but the LEDGE is still one band.** R26's complaint
  stands: the plate's 0.44-thick lip eats the top 44% of every shaft, so a
  one-cell pit shows very little wall. A 0.22-thick inset rim over pits is still
  the right fix and nobody has done it.
- **The gust bellows are two dark cones** (round 27 problem 10, unfixed). They
  need to be a brass horn with a visible reed, and the air lane needs a visible
  ribbon so the timing is readable.
- **The warden is a dark ball with a brass ring** — the least-designed object on
  the board and it moves, so it is the second thing your eye lands on.
- **Star times on 77-84 are still guesses.** The bot cannot topple a plank, cannot
  read a wind window, and wedges itself on the gem cell of board 1, so no board
  past 76 has ever been finished by anything.
- **No ghost / replay of your best run** (fourth round running).
- **The HUD cards still sit over the tray corners** (R25 problem 9, untouched).
- Bands have no sag; SLIP still pays points nobody was told about (R19).

### Earlier rounds (condensed)
- **R26** chasm floor + shaft band, the menu's CONTINUE button, the win panel's
  score headline, the clean streak, 81-82. **R25** frame, chasm depth, plank
  chevrons, 79-80. **R24** THE DOMINO, 77-78, gems as stone. **R23** rubber
  bands, whirls, 74-76. **R22** leather blotter, normal maps, light rig, 72-73.
  **R21** camera fitted to the tray, honest objective, 70-71. **R20** hound rig,
  night light, 69. **R19** FOV 24, hound telegraph + SLIP, cutter, 66-68.
  **R18** THE HOUND, 63-65. **R17** plate/shelf value split, 61-62.
  **R16** frame fitted, brake, par bar, 59-60. **R15** board 1 rebuilt, 56-58.
  **R14** skim, seesaws, 54-55. **R13** flippers, 51-53. **R12** ice, THE SWELL,
  49-50. **R11** drive/drag, the vise, 47-48. **R10** mirror glass, 45-46.
  **R9** magnet coils, medals, 42-44. **R8** mortars, 39-41. **R7** rosette goal.
  **R6** grid fit. **R5** zone textures. **R4** pits, bridges, gates, wardens.
  **R3** bumpers, spinners, movers, gems, combos, audio, skins. **R1-2** the toy.
