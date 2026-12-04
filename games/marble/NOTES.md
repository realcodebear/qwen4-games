# Marble Labyrinth — iteration notes

## Round 6 (camera, controls, first-ten-seconds feel + the plunger)

Round 5 made the board look right and never once looked at it *from the player's
side*: no screenshot had been taken of a board in the first two seconds of play,
of a tilted tray, or of the level grid with 34 cards. This round started there.

### The 10 worst problems, all read off fresh screenshots
1. **The tray was cut off.** `fitCamera()` used margins of 0.972 / 0.966 — about
   12px — and ignored the tray's feet, so the near rail and both bottom corner
   brackets ran off the bottom of the frame on every board, at every angle.
2. **The tilt was invisible.** 9.5° of plate rotation seen from a 57° camera is
   almost nothing, and the tilt lerped at 15/s. You pressed W and got no proof.
3. **The camera could not follow the marble** (open since round 3): the drift was
   clamped to ±0.10 world units, i.e. nothing.
4. **A black void under the tray.** Tilt hard and the plate's near edge lifts
   clear of the rail; behind it was empty air, a hard black band across a fifth
   of the frame that read as a hole in the desk.
5. **The key light shadowed the tray's own front face black.** The near face got
   no light at all from any source.
6. **Two panels, one message.** The objective plate and the floating hint box both
   said the board's name, and together ate 260×180px of the top-left corner.
7. **Nothing happened for the first two seconds.** The marble simply *existed* on
   the plate and the clock was already running. On board 1 it spawns in the
   top-left corner, so pressing W does literally nothing — the first impression
   of the game is "this is broken".
8. **A 168×104 brass speed gauge** on the right edge was the second-largest thing
   on screen and told you less than the marble does.
9. **The level grid's last row was ragged and left-aligned** — 34 boards in a
   13-column grid left two thirds of a row of empty slots staring at you.
10. **The checkpoint banner fired on every board with a pin at the start pad**,
    shouting "every checkpoint lit" straight through the objective panel.

### What changed
**Camera (the big one).** `fitCamera()` now fits the tray rim, the front face
down to −1.25 and both bracket sets, with margins of 0.90 / 0.865. That empty
ring is deliberate: it is the **drift budget**. `applyCamera` now genuinely
follows the marble (±0.44 / ±0.34 world units, smoothed) and adds a small
counter-shift against the tilt (±0.5 / ∓0.42, plus a 0.9 lift) — all pure
translations, so the board can never appear to roll. MAX_TILT went 0.165 → 0.182
and the tilt lerp 15 → 26/s, so the plate answers the key in a third of the time
and the parallax makes the tip read at a glance.

**The void and the black face.** A `BackSide` liner box is the inside of the
tray now: dark oiled wood with a plank floor, seen only through the gap the tilt
opens. A shadowless warm `fill` directional from the camera side lifts the tray's
front face off pure black.

**The first ten seconds.** Every marble is now **dropped in from above**: it
falls, bounces once, kicks up dust and a ring pulse and lands with a click
(staggered on multi-marble boards). `P.state === "intro"` holds the tilt at zero
and the clock at zero until every marble has landed, then a "GO" banner. The
first thing a new player sees is the game telling them what it is.

**HUD.** The hint is an inset note *inside* the objective plate (accent bar,
folds away) — one panel, not two. The speed gauge is 124×77 and is bolted beside
the spirit level in the bottom-left cluster; the right edge is now just the clock
and the two corner buttons. The banner moved to 26vh with its own scrim.

**Level grid.** `#lvls` is centred wrapping flex, not a CSS grid; `fitLevelGrid`
solves the card width by measurement, preferring a comfortable card, the fewest
rows and the **fullest last row**. 36 boards now lay out as a perfect 12 × 12 × 12
at 1280×720, 1024×700 and 1600×900 with nothing clipped and the mechanic captions
back (they had been dropped by the old fitter).

**New mechanic — the plunger (`plungers`).** A boost pad is a constant you learn
once; a bellows is a shove you wait out; a plunger is neither — it **hits you
once, hard, the instant you touch the plate while it is cocked**. The head rides
proud and glows hotter as it charges (that is the tell), then slams flat: a hard
impulse, a "THWACK" float, sparks, a ring, shake and a 0.5s cooldown so you are
not machine-gunned rolling off it. You do not avoid it by waiting, you avoid it
by not standing there.

**Board 35 Plunger Row** — a chasm through the middle with a cross of one-cell
planks over it, and a plunger on the approach lane firing you straight down it.
Ride the kick if you are lined up; walk the planks slowly if you are not. Gems
at the two ends of the middle column, checkpoint on the start pad.

**Board 36 The Foundry** — a walled chamber with a gap in the middle of each
side, a furnace pit with one plank across it, four plungers on the four approach
lanes, a conveyor on the left corridor and a **sealed cup**: all four corner gems
must be taken. The kicks are not obstacles here, they are the transport.

Both were checked for solvability by hand against the collider grid — an earlier
draft of 35 had its bridges as *isolated islands* in the pit and was unwinnable;
that is exactly the class of bug the grid check catches.

**Board 34's bellows lanes** were three overlapping full-additive chevrons that
turned the middle of the board into a milky smear. Opacity is now 0.05 + k²·0.5
in a cooler blue: a hint at rest, a clear flare only while it is actually blowing.

### Verified with shot.mjs
All 36 boards built in one pass — **zero console errors**. Boards 1, 6, 18, 33,
34, 35 and 36 played and screenshotted flat and tilted; board 1 played with the
BFS bot (no errors, no NaN, 59-60 fps, drops and respawns behave). Win panel
checked. Level grid checked at 1280×720, 1024×700 and 1600×900 with 36 cards —
nothing clipped, captions legible.

### Still weak (honest list for round 7)
- **The bot cannot do the plungers.** It walks straight lines, so it walks off
  the one-cell planks. Boards 35/36 are argued solvable on paper (and by hand on
  the grid) but no autopilot has finished them. Board 34 is still unproven too.
- **No reward layer beyond stars and gems.** Still no per-board badges
  (no-drop / all-gems / under-par) and no reason to replay a 3★ board. This has
  been the top depth gap for **three** rounds.
- **The plunger has no sound of its own.** It borrows `SFX.click`; it wants a
  compressed-air *thunk* with body, audible across the board.
- **The gust decal is still a baked arrow**, not moving air. Real streaks with a
  scrolling offset would sell it; round 6 only turned it down.
- **Touch is still drag-only** (no tilt zones / no on-screen stick), and the
  drag sensitivity is unchanged.
- **The bench props are static.** The rack, the board stack and the pencil have
  not moved or reacted in six rounds; nothing in the room responds to a crash.
- **Level rebuild still hitches** a frame or two; nothing is pre-warmed.
- **The intro is not skippable.** Pressing a key during the drop-in does nothing,
  which is correct but feels dead for ~1.2s on the 5th replay of a board.

---

## Earlier rounds (compressed)

**Round 5 — bloom threshold, holes as voids, the brass start pad, the chrome
marble, and the bellows.** Bloom 0.30/0.55/1.35 so only emissive things glow;
plate clearcoat 0.55→0.22; thin hot lip on the hole shaft; `makePadTex()`;
`gusts` (a timing puzzle, not a constant); board 34 Bellows Gallery; shot.mjs
gained `keydown/keyup`, `tp` and a BFS `bot`.

**Round 4 — a chasing hazard, a sealed cup, machinery you can hear.** Crusher
bars (`sweepers`), `needGems`, a machine drone that follows the marble, a warden
`warn` pulse. Boards 32-33. Hint bar off the tray.

**Round 3 — conveyors, an enemy, swinging arms, checkpoints (28 → 31).** Brass
slat belts; the Warden; wreckers; checkpoint pins that a drop returns you to.

**Round 2 — the wood, the room, the light, the HUD.** Plank generator with a
derived roughness map; one wood family (brass is the only metal); a real room;
router-cut pit funnels; the goal cup collar; spiral gravity wells; boards 26-28.

**Round 1 — 25 boards, all open, the rendering bugs that were killing it.**
`isUnlocked` deleted; pits closed with `BackSide` boxes; camera drift and shake
made pure translations; combo multiplier and honest star gates.

**Round 0 and before — 22 boards, five new mechanics, scoring and juice.**
Phasing walls, crumbling plates, gravity wells, waypoints, teleporters; two
literally unsolvable boards fixed; pause, floating score text, hit-stop, shake.
