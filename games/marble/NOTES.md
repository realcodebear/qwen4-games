# Marble Labyrinth — iteration notes

## Round 21 (bugs, controls, camera, game feel + two new boards)

### The 10 worst things I saw when I started this round
1. **The board was a postage stamp in a brown void.** It filled 57% of the frame
   width and 68% of its height on every board, at every window size.
2. **The leash ring nobody could see (open since R19) was drawn RADALLY.**
   `Euler(x=-90°, z=-a)` is not a tangent rotation: the dashes came out as a
   sunburst of strokes around each post. Ten rounds of notes all said "the ring
   is invisible" — it was there, painted the wrong way.
3. **The hound was a white blob.** `#9a7048` at metalness 0.55 on a bright plate
   reflects the room, so the scariest object in the cabinet rendered as a pale
   pebble you could not tell from a spare marble.
4. **The chain was never drawn** (open R20): the ring said where a dog could go,
   nothing said why it stopped there.
5. **The objective lied.** Board 1 read "grab the 1 gems · light the 1 checkpoint
   pins" in the same voice as the goal — and you win with 0/1 and 0/1, because
   only some boards seal the cup. Nothing on screen told you which was required.
6. **The level grid was a wall of 69 unreadable cards.** 62px cards meant the two
   meta lines rendered at 6px: pure noise, and every card looked like every other
   card. "Counterweights" was sliced at the card edge on every size.
7. **The whole game is one hue.** Light maple plate, light-tan shelf tops (the
   chamfer was the WALL colour × 1.35 — the brightest thing on the board) and a
   brass arris. Three values of the same tan is a woodshop photo, not a maze.
8. **The dogs and the ring fought the plate for attention on pack boards** — three
   full-strength rings on one plate is a red scribble.
9. **Star times are still unmeasured guesses** (open R20) and the in-page bot is
   worse than useless on the dog boards.
10. **Two new boards were owed and the swell only leans on one axis at a time**,
    so no board in the cabinet has ever had a "downhill" that moves.

### What changed
**THE CAMERA IS FITTED TO WHAT YOU LOOK AT (1).** `fitCamera` was projecting the
tray's UNDERSIDE corner at FULL DIAGONAL TILT — a pose the player is almost never
in — and that one pose set the distance for the whole game. The fit now measures
the tray's top silhouette (rails, brass corner caps, plate walls) plus a single-axis
lean at 70% of full, and the margins came down to the edge of the frame (0.995 /
0.985, was 0.945 / 0.935). The board is roughly **1.3x** bigger; the follow budget
shrank with it (`folK` 0.8 → 0.62) so no rail can leave the frame. Verified at full
lean: the playfield never clips; at a full diagonal lean only the dark underside of
the near rail can slide off the bottom.

**THE RING IS A RING (2, 8).** Dashes are built from an explicit basis now (long
axis on the tangent, normal up), nearly twice as long, twice as opaque, and there
is a faint wash inside the line so the reach reads as an AREA. Both are painted
from the same clipped-and-void-tested angles, so nothing is ever painted off the
plate (a RingGeometry wash did exactly that on board 68 — a red band across the
desk — and is gone). A pack board (3+ dogs) paints fainter rings and no wash;
dark boards get 0.34 instead of 0.60.

**THE DOG IS A DOG (3, 4).** Dark iron coat (`#43332a`, metalness 0.22) — a
silhouette against the pale wood with the amber eyes and brass collar doing the
lighting — and there is now a taut steel lead from the post to the collar,
stretched every frame from one mesh (no allocation), hidden when the dog is home.

**THE OBJECTIVE IS HONEST (5).** Optional collectibles are tagged in the line
itself: gems read `grab the 2 gems [BONUS]`, the pin reads `light the checkpoint
pin [RESPAWN]`. On a sealed board the requirement still leads the line.

**THE GRID READS (6).** On a tight grid the two 6px meta lines are dropped (stars
still show progress) and the space goes to a bigger thumbnail and a name you can
read: 17 columns at 1280x720 instead of 18 unreadable ones. The name block is
stretched to the card (it was sized to min-content, which is what sliced
"Counterweights"), and the tight-grid type size now tracks the **card** through a
`--cardw` variable written by `fitLevelGrid` — it used to track the viewport, so a
1280 window with 71 boards got 9px names in 56px cards. Verified at 1280x720,
1024x680, 1000x640 and 1600x900: every name whole, no scrollbar, last row centred.
**The in-game HUD also shrinks a step under 1120x700** — with the board this large
the old panels were covering the corner cells (it read as clipping; it was cover).

**THE MAZE HAS VALUE CONTRAST (7).** Shelves are dark stained walnut with a brass
arris now (wall ×0.66, chamfer ×0.5, plate ×1.12) — dark ribs on a pale plate.

**NEW BOARDS — 70 The Turntable, 71 The Weigh Yard** (71 total, all open).
- **70 The Turntable**: `swell` gained a `q` (the Z-axis phase). With `q = π/2` the
  tilt vector walks a full CIRCLE once per period — the downhill direction sweeps
  360°, so the plate is never level and no corner is ever home. The cup sits on an
  island in a 5x5 chasm joined to the rim by a plus of two planks; two gems seal it.
- **71 The Weigh Yard**: four tipping planks in a diamond around a hub, a bellows
  raking the south lane, a swinging wrecker on the hub, four gems, a 150s clock.

### Verified with shot.mjs this round
menu at 1280x720 / 1000x640 / 1600x900 · board 1 played (keys, drag, pause, win
panel) · board 63 and 68 with the new ring, chain and dark dog · boards 70 and 71
built and rolled · `__M.sweep()` = **71 boards, 0 errors** · **zero console errors
on every shot**.

### Still weak (honest list for round 22)
- **Star times are still unmeasured** and the bot still jams on the dog boards.
  Measuring them needs a hound-aware bot (a leash cost in its BFS) — still the
  single biggest unmeasured thing in the game.
- **New boards 70 and 71 are unproven by a player.** They build, they render and
  the mechanics run, but nothing has *finished* 71, and 70's circular swell is
  tuned by feel (0.062 / 7.0 s). Both may be too hard or too easy.
- **The dogs still are not characters.** A growl, a shoulder hunch before a lunge,
  and a cut-arc tell for the cutter are all still missing; the cutter's intercept
  is still silent at the moment it commits.
- **The desk props are clutter now that the board fills the frame**: the card stack
  reads as a black hole at the right and the ruler is cut by the frame edge.
- **SLIP still pays points nobody was told about** (open R19) and there is no
  best-run ghost/replay (open R15).
- The goal cup is still a shallow brass dish, and the HUD plates now sit hard
  against the board edges — on a small window they cover the corner cells.

### Earlier rounds (condensed)
- **R20** hound rig + walk cycle, night light, earned run score, cards show dogs, 69.
- **R19** camera FOV 24 / elev 0.87, hound telegraph + SLIP, cutter, 66-68.
- **R18** THE HOUND (leash + body check), 63-65, camera squareness.
- **R17** plate/shelf value split, low lamp, 61-62. **R16** frame fitted, brake,
  par bar, 59-60. **R15** board 1 rebuilt, THE NOTCH, 56-58.
- **R14** skim, seesaws, 54-55. **R13** flippers, 51-53. **R12** light split, ice,
  THE SWELL, 49-50. **R11** drive/drag, the vise, 47-48. **R10** mirror glass, 45-46.
- **R9** magnet coils, medals, live score, 42-44. **R8** mortars, 39-41.
- **R7** rosette goal. **R6** grid fit. **R5** zone textures.
- **R4** pits, bridges, gates, wardens, wreckers, conveyors, sealed cups.
- **R3** bumpers, spinners, movers, ice, mud, gems, combos, audio, skins.
- **R1-2** the toy: plate, tray, PMREM env, tilt physics, holes, level select.
