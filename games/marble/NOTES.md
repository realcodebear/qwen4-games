# Marble Labyrinth — iteration notes

## Round 12 (art direction: light, materials, colour, and a deck that moves)

### The 10 worst things I could see at the start of the round
1. **Everything was one brown.** Bench, tray, plate and shelves were all within
   ~15% of the same value, so nothing separated and the frame read as flat
   orange mush with no modelling on any surface.
2. **The plate had no grain at all.** `texPlate.repeat` was 0.17, i.e. one plank
   every ~6 units, so at gameplay distance the plate was a smooth plastic sheet.
3. **The bench pad was a plain brown rectangle** with no edge — the biggest
   single area on screen and it said nothing.
4. **Holes were flat black discs with a bright brass washer** printed round
   them: a dot, not a hole. Nothing told the eye there was depth.
5. **A dull olive line ran round the inside of all four rails.** Three false
   leads (the tray liner, the brass inlay, the environment map) before I found
   it: the wall COPING was `metalness 1 / roughness 0.24`, a mirror strip seen
   at a grazing angle, reflecting the dark room instead of the lamp.
6. **Board 4's ice was a bright cyan sticker** — hard white frame, scribbly
   white cracks, flat pale body. The single most placeholder surface in the game.
7. **Board 45/48's mirror pane was still a white smear** with a lavender wash —
   brighter than the wood it was let into, so it read as a light box.
8. **Gems were one squashed octahedron** seen from above: a single flat facet,
   a pale cyan blob with a white dot on it. No sparkle, no facets, no contact.
9. **The top-right HUD chips were unnamed** coloured dots that appeared in no
   fixed order — the most debug-looking thing left in the interface.
10. **The catalogue stopped at 48** and there had been no new mechanic since
    the vise, so the last three rounds of boards were re-compositions.

### What changed
**New mechanic — THE SWELL** (`swell:{ax,az,period,rate,phase}`). The plate is
not bolted to the bench: a per-level oscillating tilt is ADDED to the player's
own in `updateTilt`, so the deck never sits still and the marble drifts unless
you keep correcting. It goes into `tiltT`, so the spirit-level bubble in the
brass console wobbles with it — the instrument tells you what the deck is doing
before the marble does. Two boards, both open from the grid:
- **49 The Long Swell** — ordinary shelves and holes, but the whole deck rocks
  side-to-side (0.078 rad, 3.6 s) and the two gems sit at the far ends of the
  middle band where the drift has the full width to throw you into a hole.
- **50 The Storm Deck** — the same two jawed doors as 47/48, but the deck rolls
  in BOTH axes at two rates (2.9 s / 1.4x) so there is no steady state to lean
  on, the middle band is paved with MUD (which will not fight the drift for
  you), the cup is sealed behind three gems and one checkpoint pin is the mercy.

**Light and colour re-split into three values.** Key 2.45→2.95, rim 0.95→1.15,
hemi 0.24→0.15 and its ground colour nearly black, fill 0.4→0.26. Every palette
now runs DARK bench / LIGHT maple plate / MID honey shelf, with the sky a shade
darker too, so the brass coping is the brightest thing on the board and the
board is the brightest thing in the frame.

**Materials.** Plate grain repeat 0.17→0.24 with bump 0.16→0.3 (the wood now
reads as wood at gameplay distance). Wall coping de-mirrored (see problem 5).
Tray inlay is a dark inlaid line, not metal. Bench pad darkened to oiled
leather and given a saddle-stitched border, so the bench has an edge.

**Holes** sink a soft radial pool of shadow into the surrounding wood and have
a much narrower brass rim — the shadow is the cue that says "depth here".

**Ice repainted** as deep pond ice: dark teal glass, warm bands of the plate
showing through it, frost blooming from the corners, nine long low-contrast
specular streaks, sixteen long cracks, and a feathered cold lip gradient
instead of a drawn white rectangle. **Mirror pane repainted** as smoked
obsidian glass — darker than the wood, one 2.6 px lit horizon over a soft violet
glow, five reflected lamp streaks, brass frame kept.

**Gems are cut stones now**: an eight-sided crown, a girdle and a deep
pavilion merged into one flat-shaded physical material with iridescence, plus a
contact shadow on the plate and a four-point star glint that fires twice per
turn as the table facet catches the lamp.

**HUD**: every chip is named (GEMS / WAY / KEYS / PINS / COMBO) so the row
reads as an instrument panel instead of a bag of dots.

### Verified with shot.mjs
- `window.__M.sweep()` — **50 boards, 0 errors**; no console errors on any shot.
- Boards 1, 4, 45, 47, 49 and 50 played and looked at; 57-60 fps while rolling;
  the swell visibly tilts the plate on 49/50; win panel, grid at 1280x720 with
  all 50 cards open and nothing clipped.
- Board 49 driven with the `bot` action for 35 s: reached the far side of the
  middle band with 0 drops (the bot cannot take gems, so it cannot finish a
  gem board — see below).

### Still weak (honest list for round 13)
- **The desk props are still junk.** The spare-board stack at x=13.9 reads as a
  floating dark slab and the brass rule as a stray gold bar; both sit in the
  dark outside the light pool. They need to move in, catch the lamp, and the
  rule needs engraved ticks. Nothing in the room is *recognisable* yet.
- **No lamp you can see.** There is a spotlight, a light pool and dust in the
  beam, but no fixture; the room is a brown gradient with a warm smear.
- **The vise jaws are still brass boxes with a rod** — no rack teeth, no screw
  thread, no warning shadow before they bite. Unchanged since round 11.
- **The gems are better but still small** at this camera distance; the star
  glint is a white dot rather than a flare, and the stone does not read as
  transparent.
- **Star times were not re-measured** since the round-11 physics change, and
  boards 49/50 are guessed, not measured.
- **Board 48 and 50 have never been won by anything** — the bot has no
  gem-seeking mode, so every sealed-cup board is still argued-solvable only.
- **The tray does not move with the plate** (open since round 11); at full tilt
  a dark wedge opens under the near rail.
- **Board 1 still opens in the far corner** and the shelf gaps are not marked.
- **The marble is small and quiet** in frame — no trail, no roll sound identity
  change with speed on wood vs ice.
- **`__M.mock()` prints "555"** on one card instead of a formatted time.

## Earlier rounds (condensed)
- **R11** stronger drive + higher drag, the vise (two jaws, one screw), boards
  47-48, bench props rattle on impact, score economy printed, medals land one
  at a time, level grid small-type layout.
- **R10** mirror glass zone (reversed tilt, HUD state + toast), brass instrument
  console, non-additive rolling dust, cup rim, boards 45-46.
- **R9** magnet coils (pull/push, field diagrams, periods), three medals per
  board + pips on cards, live draining score, camera margins, boards 42-44.
- **R8** mortars (a fixed parabola that owns the marble), boards 39-41, quieter
  overlays, camera follows the marble.
- **R7** the goal became an inlaid rosette with a light shaft; hint folded into
  the objective plate; toast moved off the board.
- **R6** camera follow + counter-shift so the tilt reads; speed gauge shrunk;
  level grid became a centred wrapping flex row solved to fit the window.
- **R5** ice/mud/pit textures repainted at real opacity; steel rule → brass.
- **R4** pits, bridges, one-way gates, wardens, wreckers, conveyors; sealed cups.
- **R3** bumpers, spinners, movers, ice, mud, gems, combos, floating score, Web
  Audio roll/click/hum, skins.
- **R1-2** the toy itself: varnished plate, brass tray, PMREM room environment,
  hand-written tilt physics, holes and falls, level select, best times.
