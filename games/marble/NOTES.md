# Marble Labyrinth — iteration notes

## Round 14 (fun & depth: a risk the board pays you for, a plank that tips, and a bench that stops lying)

### The 10 worst things I could see at the start of the round
1. **No risk anywhere.** Every hole was only a punishment, so optimal play was
   always the widest, slowest line. There was no decision worth making at speed.
2. **Nothing new since the flipper (R13)** and no mechanic that changed how you
   *drive* — the last four rounds were re-compositions of jaws, glass and paddles.
3. **The spare-board stack was a floating dark slab.** At x=13.9, outside the
   lamp, it read as a black quadrilateral hovering over nothing. Open since R11.
4. **The brass rule and pencil were two gold bars in the dark** on the right of
   frame — the most "unfinished asset" thing left in the picture.
5. **The bench margins were dead black** at any aspect; the tray looked like a
   stamp pasted on a void (the pool quad was at 0.5 opacity).
6. **The camera clipped the tray on 4:3 windows.** The fit left no drift budget,
   so the follow offsets pushed a rail off screen at 900x600 and narrower.
7. **The marble had no relationship with the plank-like furniture** — nothing in
   the game reacted to the marble's weight, so the toy felt like a fixed maze.
8. **Score had only three sources** (time, gems, drops) so a clean board played
   safe scored the same as a clean board played bravely.
9. **Board 1 is still the hardest thing in the first 10 seconds** — the bot
   dropped 5 times in 60 s on it; the start cell is in the far corner and the
   first shelf gap is unmarked (open since R12).
10. **No new boards since 53**, and the catalogue row is now 13 wide, so the
    last row is short and the grid reads as "4 rows and a remainder".

### What changed
**NEW MECHANIC — THE SKIM.** Run the rim of a hole fast (marble within
`SKIM_R = FALL_R + MR + 0.10`, speed > 2.4) and the board pays you: `+55 × chain`
into the run score, the chain chip lights, a brass ping that climbs with the
chain (`SFX.skim`, rising semitones), dust and a 3-spark burst off the rim, a
little shake and a "SKIM +n" float. One per hole per 1.1 s, so a lane can be
milked once per pass but not farmed. The score note now reads "+55 a skim".
This is the missing risk: **every hole on every one of the 55 boards is now
either a hazard or a payday**, chosen at speed, and it chains with gems.

**NEW MECHANIC — THE SEESAW** (`seesaws:[{x,z,w,d,axis,max,rate}]`). A plank on a
brass pivot over a real chasm. Stand on it and your side sinks: the tip angle is
`max × (offset / halfLen)`, the marble gets `GRAV·sin(ang)·1.15` of real slope
along the plank and 0.6× grip, and the marble's own height follows the plank
surface so it rides the tip instead of floating over the low end. Step off and it
falls back with a clack (`SFX.thump`), dust and a desk rattle. The plank warms
emissive as it is loaded. Hesitation is what drops you — cross in one line.

**Two new boards, both open from the grid (55 total):**
- **54 The Tipping Point** — one 3-cell chasm in the middle of the plate, one
  plank across it, and a hole at each plank end: the punishment *and* the skim.
  Two gems on the centre column, one checkpoint pin, moss palette.
- **55 Counterweights** — two planks in the same corridor (rate 2.7 then 3.5, so
  the second crossing starts before the first settles), nine holes, three gems
  sealing the cup, a bumper and a checkpoint pin. Rust palette.

**Bench.** The spare-board stack is four turned boards *inside* the lamp with a
brass corner on top; the rule moved to the left of the tray, is 0.07 thick and
carries a canvas texture with 40 engraved ticks and a baseline; the pencil moved
with it. The lamp pool went 0.5 → 0.66 so the margins are wood, not void.

**Camera.** `fitCamera` now knows the aspect: under 1.55 it fits to 0.845/0.875
and shrinks the follow to 0.4×, so no rail is ever clipped on a 4:3 or narrower
window. 16:9 is untouched.

### Verified with shot.mjs
- `window.__M.sweep()` — **55 boards, 0 errors**; no console errors on any shot
  this round (start screen, board 1 at 1280x720 and 900x600, boards 54 and 55
  played by the bot, level grid at both sizes).
- Level grid at 900x600: 13 × 4 rows, all 55 cards open, nothing clipped.
- Board 55 played 25 s by the bot: crossed the first plank, took a gem, lit the
  pin, 0 drops, 60 fps. (It cannot win a sealed-cup board — see below.)
- `shot.mjs` bot now treats `L.seesaws` as walkable so the BFS can path over a
  plank instead of declaring the board unsolvable.

### Still weak (honest list for round 15)
- **Star times on 54/55 are guessed**, not measured (40/72 and 52/94), and the
  skim changes every board's optimal line, so **every star threshold in the game
  is now suspect** — nobody has re-measured since R11.
- **The bot cannot collect gems**, so no sealed-cup board (34, 46, 48, 50, 53,
  55) has ever actually been won by anything. 55 is argued-solvable only.
- **The seesaw is only half a mechanic.** No sound while it creaks under load,
  no shadow under the tipping plank, and the pit under it is only one cell deep
  so it reads as a slot rather than a chasm. A "plank you can also stop on the
  middle" (a resting notch) would make it a puzzle instead of a dare.
- **The skim has no HUD presence** — no counter, no "best chain" per board, and
  the toast fires once ever. It should be a medal: e.g. "5 skims in one run".
- **Board 1 is still brutal for a first timer** and the start cell is still in
  the far corner (open since R12).
- **The spare-board stack still looks slightly airborne** — it needs a contact
  shadow or to sit on the leather pad edge.
- **The tray still does not move with the plate** (open since R11); at full tilt
  a dark wedge opens under the near rail.
- **No gem-seeking bot**, no ghost/replay of your best run, no per-board
  "personal best line" — the replay reasons are still only stars and time.
- **The grid's last row is 13 short-of-full** and board 55's name clips its card
  ("ounterweights") at small sizes.
- **`__M.mock()` still prints "555"** on board 19's card.

### Earlier rounds (condensed)
- **R13** flippers (spring paddles, surface-speed throws), boards 51-53, the
  whole-cabinet finale.
- **R12** three-value light split (dark bench / light plate / mid shelf), ice and
  mirror repainted, cut gems, THE SWELL (oscillating deck tilt), boards 49-50.
- **R11** stronger drive + higher drag, the vise (two jaws, one screw), boards
  47-48, bench props rattle, medals land one at a time.
- **R10** mirror glass zone, brass instrument console, non-additive dust, cup
  rim, boards 45-46.
- **R9** magnet coils, three medals per board + pips on cards, live draining
  score, camera margins, boards 42-44.
- **R8** mortars (a fixed parabola that owns the marble), boards 39-41, quieter
  overlays, camera follows the marble.
- **R7** inlaid rosette goal with a light shaft; hint folded into the objective.
- **R6** camera follow + counter-shift; level grid solved to fit the window.
- **R5** ice/mud/pit textures at real opacity; steel rule → brass.
- **R4** pits, bridges, one-way gates, wardens, wreckers, conveyors; sealed cups.
- **R3** bumpers, spinners, movers, ice, mud, gems, combos, Web Audio, skins.
- **R1-2** the toy itself: varnished plate, brass tray, PMREM room environment,
  hand-written tilt physics, holes and falls, level select, best times.
