# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 16 shifts + endless, 1-3 medals by
par time and two bonus contracts per shift.

## Older rounds (summary)
* **R1** — real gantry crane, one-button SPACE loop, ground reticle, pause, best-kg save, level grid.
* **R2** — bloom + graded finish, sky baked to PMREM IBL, lattice girder, operator cab, truck rebuild.
* **R3** — 12 shifts each adding one idea; HAZMAT + orange skip, fragile CRTs, prize brass, bulldozer
  patrols, telegraphed wind gusts, Endless Night.
* **R4** — yard tightened, weight ladder, two authored bonus contracts per shift, medal rule, chain
  multiplier, held-load tag, off-screen pad arrows, Web Audio music.
* **R5** — girder fade shader, camera as an operator's eye, reticle aim readout, live contracts.
* **R6** — killed the girder slash + phantom shadow, rebuilt camera framing, fixed 3rd star, DBG.auto.
* **R7** — art direction: palette re-grade, plate girder, bed rim shader, hologram reticle, HUD plates.
* **R8** — coil heat mechanic, 4 new late shifts, magnet skins, contact shadows / oil decals / ruts.
* **R9** — precision bullseye drops, magnet paints, auto-framing camera, curve rebuilt from measured
  bot rates, medal rating, HUD declutter, cinematic end shot.

## Round 10 (this round) — FOCUS: full playthrough polish

### The 10 worst problems (screenshots + a bot playthrough of shifts 1, 3, plus win/lose/pause)
1. **The bed load was invisible again.** R9's "3x3 grid of coloured bricks" was 0.35 units in a
   6.2 x 9.6 m bed — the truck still looked empty at 60%. The prototype group is authored at scale
   1.45 and the drop code overwrote that scale, so every delivered kilo was a third of its size.
2. **The bed was a black pit.** The drop sides block the key light, so even when something landed in
   there it was pure shadow. Nothing in the game's main feedback loop was lit.
3. **The camera fitted the delivery pad.** The moment you picked anything up the rig pulled back to
   ~40 m to keep the bay in frame, so the load you were hauling shrank to a speck and the shot read
   as a map. The old .74 elevation also looked straight down: a flat diorama, no crane, no horizon.
4. **Half-cut targets got no arrow.** `edgeArrow` only fired when the *centre* of the bay left the
   screen, so a bed half off the right edge gave you no help at all.
5. **The end cinematic swung the lens through the cab.** R9's orbit ended the shift inside a red
   wall with the loaded bed in shadow, and the win panel sat dead centre on top of it anyway.
6. **The truck froze at the win.** `truckLeaving` only advanced inside the play branch, so the
   "pulls away" beat stopped dead the instant the panel appeared.
7. **The grade was mud.** Vignette .20 + desaturate + a hard S-curve crushed every shadow to one
   brown-grey; the yard had no light in it and the scrap had no metal in it.
8. **The cable was a black stick** diagonally across the frame — a thin dark cylinder at metalness
   .6 has nothing to reflect from that angle, and it was the single loudest line in every shot.
9. **Panels were mouse-only.** A one-button game that makes you hunt for the mouse on the end screen
   is not a one-button game; SPACE/ENTER on the shift board did nothing either.
10. **No debug visibility into the bed**, which is how problems 1 and 2 survived a whole round.

### Fixed
- **The bed now fills with real scrap.** Every delivery drops a scaled clone of the very object you
  hauled (drum, door, engine, coil, CRT…) into a 3x4x2 slot grid inside the deck, tinted and
  tumbled at random, sized from its kg, and *measured with a Box3 so it sits ON the deck* instead of
  guessing. Slots recycle past 16 so late shifts stay a heap, not a spill. Materials are disposed on
  recycle and on restart.
- **The bay is lit.** A warm work-lamp hangs over the truck bed and swells with the load
  (16 → 42 intensity); the deck plate went from 0x2a2622 to 0x4e483e. You can now watch the pile
  build, which is the whole point of the game.
- **Camera: tight on the load, not on the map.** The pad is out of the fit set — it is now a soft
  26% pull on the focus plus the arrow. Elevation dropped .74 → .60 for a three-quarter view where
  the crane and truck have silhouettes again, the safe box widened, and the distance clamp is
  11-21 m instead of 15.5-44. A heavy carry gets a tighter shot than an empty magnet.
- **Arrows test the footprint.** All four corners of the bay are projected; a half-cut bay raises
  the arrow now.
- **Win/lose shot rewritten** as a fixed three-quarter push-in that *rides along with the truck* as
  it leaves (the truck keeps rolling and throwing exhaust dust during the panel), and the panel moved
  to the right third so the loaded truck stays in shot. Verified on a win and on a loss.
- **Every screen is keyboard-drivable**: SPACE/ENTER advances (menu → shift, end → retry or next,
  shift board → play), R restarts from anywhere, N takes NEXT, ESC walks back out.
- **Grade lifted out of the mud**: vignette .20 → .15, desaturate removed, a value S-curve added,
  shadows kept cool but no longer crushed; sun 3.2 → 3.9, hemi 1.25 → 1.55.
- **Cable** is light wire rope now (0xcfc6b6, metalness .25, no shadow).
- `DBG.stack()` reports every delivered item's scale, position and world height — the tool that
  would have caught problem 1 in R9.

## Still weak (honest, for round 11)
- **The bullseye ring lies.** The gold ring is a circle of radius 1.32 but the real sweet spot is a
  rectangle of half-extents .87 x 1.34. The bot still scores 0 bullseyes in 11 runs, so the headline
  precision mechanic is effectively dead content. Match the ring to the zone (or make the zone an
  ellipse) and make it reachable.
- **The camera is still a top-down-ish crane cam.** The three-quarter drop helped, but with a 12 m
  cable the drum is 6 m above the aim point and the rig still has to stand far back. A slight
  camera roll / dolly-in on the carry would sell the weight more than any shader.
- **The yard is still procedurally scattered** — six random mounds, no authored layouts, nothing to
  learn. Two or three hand-placed heaps per shift would add real mastery.
- **Delivered clones read as flat cards** when the type is a door or a panel (thin plate, small
  tumble). Bias the rotation so plates lie at an angle instead of standing in a slot.
- **Curve is still calibrated to a bot, not a human**, and shifts 2-9, 11-13 are interpolated rates.
- **The bottom of the screen still stacks five widgets** (bar / prompt / coil / care / hint) and the
  briefing toast lands mid-screen. Merge them into one cluster.
- **No hit-stop or slow-mo on the final load**, and the music still does not react to the clock.
- **No touch / gamepad.** Keyboard only.
