# Marble Labyrinth — iteration notes

## Round 2 (art direction pass: the wood, the room, the light, the HUD — plus 3 new boards)

Round 1 fixed locks, the grid, the camera and the pit bug. This round was assigned
**visual quality and art direction**, so almost everything below is rendering: the texture
system, the room, the lighting rig, four prop families and the HUD were rewritten.
28 boards now, all open, no unlock state anywhere.

### The 10 worst problems, all found in shot.mjs screenshots
1. **The wood was scribbles.** `makeWood` drew ~150 lines of 0.8–4.2 px with a 26 px
   amplitude and a ±22% drift. At board scale that reads as hair or a doodle, not grain —
   every board looked like a low-res stretched JPEG.
2. **There was no room.** The bench, mat and both props were outside the frame or too dark
   to see, so the tray floated in a black box.
3. **Pits were flat black cut-outs.** Two causes: the shaft gradient went to near-black
   within 3% of its height, and — worse — the shaft **floor was front-facing**, so looking
   down into a box culled it and you saw straight through the bench hole to the void.
4. **Palettes were incoherent.** `PAL.wall` stained the walls slate blue / olive while the
   plate stayed warm wood, and the coping was always dark bronze: brown-and-blue boards.
5. **The lighting was a flat wash.** Key 2.7 + hemi 0.5 + a 215-candela spot did nothing;
   nothing on the board had modelling and the brass was always the brightest thing.
6. **The goal cup was a gold sticker.** A shallow lathe seen from above with a bright ring
   round it — no cavity, no depth, no way to find it from across the board.
7. **Gravity wells were snowflakes.** A canvas decal of 6 rings and 8 radial ticks. The
   first shader replacement was worse: additive + bloom turned the core into a white lamp.
8. **The HUD was debug-looking.** An empty grey bar labelled "speed", an invisible tilt
   dial, four generic dark boxes, and nothing on screen stating the level's goal.
9. **Wins and losses were visually dead.** The win panel dimmed the scene to black; a drop
   was a red vignette with no mark of *where* you failed.
10. **Framing cut the tray's own name plate.** It was bolted to the front *face* of the
    tray, below every fit point, so it was sliced by the bottom of the frame every time.

### What changed
**Wood and materials.** `makeWood` is now a plank generator: 2–7 planks, each with its own
tone sweep, a heart-line, hundreds of closely-spaced fine grain lines (0.5–1.8 px, 0.8–3.2 px
amplitude, irregular spacing), pores, rare small knots, and a seam with a chamfer highlight.
It returns `{map, rough}` — the roughness map is derived from the colour canvas, so grain is
matte and the varnish between it is glossy. Every wood material has a roughness map now.

**One wood family.** `PAL` no longer dyes the timber: `board`/`wall`/`desk` are three tones
of the same wood per mood, brass is the only metal, mood comes from the light colours and
the sky. The coping is bright polished brass — that is what actually draws the maze.

**The room.** A worn bench pad under the tray, a lit back wall with a skirting board, an
additive lamp pool on the bench (with the tray's hole punched out so it can never light a
pit), a rack of spare marbles at the left edge, a stack of blank boards far right, 220 dust
motes. The board now sits in a place.

**The lamp.** Key 2.7 → 1.95, hemi 0.5 → 0.42, spot 215 → 1500 cd in a 0.56 rad cone,
exposure 0.92 → 0.85. The middle of the board is warm and the corners fall away.

**Pits.** The floor is `BackSide` (the actual bug), the shaft is 2.0 deep with the readable
range in the top third, and every opening gets a **router-cut funnel** (`chamferGeo`: four
sloped quads with computed normals) plus a dark kerb and brass corner studs. Round holes got
the same kerb and a deeper shaft.

**Goal cup.** A machined brass collar sunk into the board with a dark cavity, a glowing disc
at the bottom, three detents, a floor halo and a tapered additive light column.

**Gravity wells.** A `ShaderMaterial`: three logarithmic spiral arms, rings travelling with
the flow, a bounded core and a horizon rim, clamped so bloom cannot blow it out.

**HUD.** Speed is an SVG brass arc gauge with a needle. The tilt dial is a spirit level with
a glass dome. Plates have a bevel and a brass rule. Every board states its objective on
screen. The maker's plate lies flat on the front rail where it can be read.

**Feedback.** Confetti: a 120-instance `InstancedMesh` of brass chips with per-instance
colour, spun out of the cup on a win, with an 8.5% camera dolly-in. A drop leaves a pulsing
red ring and spike at the exact cell for the 1.15 s beat. The trail is a faint streak, not a
white smudge.

**Three new boards, 25 → 28, each with a mechanic that exists nowhere else:**
- **26 Tide Locks** — a **pulse floor**: 77 stone tiles rising out of a shaft on a wave.
  Rises fast, sinks slowly, and stops holding you while still visibly going down, so you get
  ~0.35 s of warning. Fixed a real bug on the way: laying tiles over an existing pit cut the
  same rect twice, and two identical holes corrupt `ExtrudeGeometry` — the plate came out
  un-cut and the channel showed a wooden floor.
- **27 Rubber Room** — **live rubber** on the frame: restitution 1.42 plus a 3.6 minimum
  return, so a slow tap still pops you back. Drawn as a slightly larger shell over the
  merged wall geometry, so no wall has to be split out.
- **28 Escapement** — the finale: four keys, a sealed vault, two marbles **and shutters that
  slam back up after nine seconds** (they refuse to close on a marble in the doorway).

### Verified with shot.mjs
~45 screenshots. All 28 boards build and render with **zero console errors**. Board 26
played: tiles cycle, the marble falls through a sunk column, the drop marker appears.
Board 28: key 1 taken → 3 shutters closed → all four slam back after the hold. Board 27
rubber bounce tested. Win → confetti → panel with the board still visible behind it.
Menu checked at 1600×900, 1280×720 (all 28 cards, 10 columns, 3 rows, no scrollbar),
1000×820 and 430×880 — nothing clipped horizontally at any width.

### Still weak (honest list for round 3)
- **Nobody has actually finished a board at speed.** Wins are still forced with
  `__M.tp()` next to the cup. Star times are arithmetic, not play. Boards 6, 13, 15, 16 and
  26 have never been solved by anyone, and 28 may be impossible in 130 s.
- **The pulse floor is tuned blind.** I can read the tile phases out of `__M.info()` but I
  cannot feel whether the wave is fair. It may be brutal or trivial.
- **The camera still cannot follow the marble.** Because drift must be a pure translation
  (round 1), any real follow crops the tray. The only motion left is the win dolly.
- **The bench is still mostly empty.** The rack and the board stack sit at the very edge of
  frame and neither casts a shadow (outside the 26-unit shadow map), which is why props on a
  bench keep reading as flat paste-ons.
- **Long merged walls still share one UV set**, so an 8-cell shelf stretches its grain.
- **The dark board's lantern** is still a hard round hotspot rather than a soft pool.
- **Touch is second-class**: drag-to-tilt, recentring on release, no virtual stick.
- **I cannot measure framerate reliably here** — the same build has reported 19 fps and
  60 fps with no change, so I make no 60 fps claim.
- **Level rebuild still hitches** for a frame or two on upload; nobody has pre-warmed the
  next board during the win panel.

---

## Earlier rounds (compressed)

**Round 1 — "25 boards, all open, the rendering bugs that were killing it".** The user had
demanded (a) a better game, (b) new boards, (c) **no locks at all**. Done: `isUnlocked`
deleted, every card clickable; the grid rebuilt on `1fr` columns so it cannot overflow any
window; the camera's drift/shake made pure translations (it used to yaw the board 4°, a
control bug); pits closed with `BackSide` boxes and the bench/mat given a hole under the
tray; zone decals punch their holes with an opaque fill instead of the artwork's own 10%
alpha; the loose chrome balls and caliper removed; the marble made into a cat's-eye glass
ball; elevation 0.86 → 0.99 rad so the near wall stops burying bottom-row cups; exposure,
brass and bloom pulled down; combo multiplier, honest star gates, a drop beat and key-plate
feedback added; `disposeGroup` taught to free per-level materials and textures.

**Round 0 and before — 22 boards, five new mechanics, scoring and juice.** Grew the game from
17 to 22 hand-cut boards (phasing walls, crumbling plates, gravity wells, waypoints,
teleporters), added gems/score/rank, fixed two boards that were literally unsolvable (a
corner-to-corner stepping-stone run with a dead gap, and a crumbling span running
perpendicular to the only crossing), fixed `ExtrudeGeometry` self-corruption when a crumbling
plate sat inside a pit, fixed crumbling plates dropping the marble at every tile seam,
split the board and tray so the playfield stopped floating in a dead moat, and added pause,
floating score text, hit-stop and screen shake.
