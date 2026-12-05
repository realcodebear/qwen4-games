# Marble Labyrinth — iteration notes

## Round 22 (ART DIRECTION: light, material, colour, composition)

### The 10 worst things I saw when I started this round
1. **One hue, start to finish.** Maple plate, tan shelf, brass, brown bench,
   brown HUD — four values of the same orange. Nothing in the frame had anything
   to sit against, so no board ever looked *art directed*, only lit.
2. **The leather blotter was invisible for eight rounds.** It is 30 units across
   with a 17.5-unit hole and the tray is 19 units wide — the whole pad sat
   UNDER the board. Every shot since R14 has been wood on wood.
3. **The wood had no relief.** bumpMap only reads as height where the lamp
   happens to be, so the plate was printed card: stripe pattern, no grain.
4. **The holes were decals.** A black disc with a painted ring = a drawing of a
   hole. No collar, no rim light, no shadow into the mouth.
5. **The goal cup was a gold sticker.** Halo + rosette + beam + hot disc were all
   brighter than the brass under them, so the one object the game is about
   rendered flat. (Flagged R19, R20, R21.)
6. **The spare-board stack was a black hole** in the top-right corner — an unlit
   walnut slab. Flagged R14, R15, R21.
7. **The marble rack was cropped** half off the bottom-left corner under the
   tilt console, so all you ever saw of it was a sliver.
8. **The cool light was 5x too weak to see** (rim 0.72 vs key 3.7): the "cool"
   half of the frame was just a darker warm half.
9. **The additive lamp pools were doing all the lighting** on the desk (0.66 +
   0.42 opacity, toneMapped false), which is why every surface read the same
   tan no matter what colour it was underneath.
10. **RUN SCORE was 40% opacity on a dark plate** — unreadable, and it is the
    only reward number in the HUD.

### What changed
**THE FRAME HAS A COLOUR NOW (1, 2, 9).** Every palette gained a `pad`: a wide
(54-unit) leather blotter that reaches the frame edge — bottle green under the
maple toy, oxblood under rust, indigo under void. The pad texture is now a
neutral pebbled hide (5,200 soft cells, real grain, finer at board scale) that
takes its hue from the palette, with a clearcoat sheen so the lamp runs across
it. The two additive pools came down to 0.34 / 0.26 so they stop painting over
the colour underneath. **Verified with a magenta test pad**: the pad was
rendering, it was simply brown-on-brown.

**REAL NORMAL MAPS (3).** `normalFrom()` sobels each wood canvas into a tangent
normal map (wrapping, anisotropic, repeat-matched to its colour and roughness
maps) and the plate, shelves, tray frame and bench all use it. Grain, plank
seams and pores now catch their own highlight from every direction, not just
the lamp's.

**THE LIGHT IS A LIGHT RIG (8).** Key pulled off pure amber (#ffdfb4), rim up
from 0.72 to **1.35** and hemi 0.10 → 0.20: every shelf face that turns away
from the lamp now gets a cold sky-coloured edge, which is what separates a dark
walnut rib from the shadow behind it.

**HOLES HAVE DEPTH (4).** Polished brass collar torus (mirror-ish, envIntensity
1.5) standing 0.05 off the plate at every hole, casting into the mouth; the
painted ring is now the same polished brass. The eye reads a lit cylinder around
the void.

**THE CUP IS A CUP (5).** Glare cut to a third (halo 0.30→0.13, rosette
0.92→0.46, beam 0.22→0.13, shaft 0.22→0.15) and the light moved to a small disc
at the bottom of a new deep black throat, so you see rim → wall → glow.

**THE COMPOSITION IS CLEANER (6, 7).** The black board stack is gone — that
corner is now lit blotter, which is where the eye wants to rest. The marble
rack moved to the lit top-right corner where the whole thing reads and the
frame has a left-right balance again.

**HUD (10).** RUN SCORE label 40% → 72% and tinted; gems are a bigger, more
saturated faceted stone with the additive star/halo cut so the crystal is the
thing you see.

**A GRAIN LAYER.** One tiled SVG-noise overlay at 5.5% with `mix-blend-mode:
overlay`, jittering on a steps(1) transform (composited, free) — the picture
stops reading as a screenshot.

**NEW BOARDS — 72 The Metronome, 73 The Grand Orrery** (73 total, all open).
- **72 The Metronome**: every swell in the cabinet is slow (6-7 s). This one runs
  at **2.4 s on both axes**, so the downhill flips before you finish committing.
  Two seesaw planks over two chasms, two counter-phased bellows, a bumper, two
  gems seal the cup, 140 s.
- **73 The Grand Orrery**: the first board to combine the two hardest ideas in
  the game — the cup orbits a chasm hub (board 61) **while** the deck rolls in a
  full circle (board 70). Two wardens pace the lanes either side of the rail;
  the three gems sit ON the rail, so they are collected by laps. 165 s.

### Verified with shot.mjs this round
menu at 1280x720 and 1000x640 (73 cards, grid fits, last row centred, no
scrollbar) · board 1 played (keys, gems, HUD) · boards 72 and 73 built, rolled
and photographed with the bot (gem taken on each) · `__M.sweep()` = **73 boards,
0 errors** · **zero console errors on every shot**.

### Still weak (honest list for round 23)
- **The bot still jams** (it parked on board 72's first gem cell for 20 s) and
  **star times are still unmeasured** — 72 and 73 are tuned by feel, and nothing
  has *finished* either board. A hound/leash-aware BFS is still the missing tool.
- **The green blotter is still muted** in the render: the warm key + the warm
  pool pull it toward olive. It needs either a cooler pool over the pad or a
  more saturated leather to read as bottle green rather than moss.
- **The chasm interior is pure black** on the pit boards (73 especially): a faint
  floor or a rim of bounced light would say "depth" instead of "hole in the
  image".
- **The desk props are still sparse and random** — a ruler and a pencil float on
  the left. They need to be composed against the board, not scattered.
- **The dogs are still not characters** (no growl, no pre-lunge tell) and
  **SLIP still pays points nobody was told about** (open R19). No replay ghost
  (open R15).
- The tray's brass coping is still the brightest thing on the board and pulls
  the eye off the maze on wide open boards.

### Earlier rounds (condensed)
- **R21** camera fitted to the tray, ring fixed (it was a sunburst), dark dog +
  lead, honest objective line, readable grid, walnut shelves, 70-71.
- **R20** hound rig + walk cycle, night light, run score, 69. **R19** camera
  FOV 24, hound telegraph + SLIP, cutter, 66-68. **R18** THE HOUND (leash),
  63-65. **R17** plate/shelf value split, low lamp, 61-62. **R16** frame fitted,
  brake, par bar, 59-60. **R15** board 1 rebuilt, THE NOTCH, 56-58.
- **R14** skim, seesaws, 54-55. **R13** flippers, 51-53. **R12** light split,
  ice, THE SWELL, 49-50. **R11** drive/drag, the vise, 47-48. **R10** mirror
  glass, 45-46. **R9** magnet coils, medals, 42-44. **R8** mortars, 39-41.
- **R7** rosette goal. **R6** grid fit. **R5** zone textures. **R4** pits,
  bridges, gates, wardens, wreckers, conveyors, sealed cups. **R3** bumpers,
  spinners, movers, ice, mud, gems, combos, audio, skins. **R1-2** the toy.
