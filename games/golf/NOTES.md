# golf — NOTES

## Iteration 21 (R18 — NEW CONTENT: CRUMBLE BRIDGES, GUST LANES, HOLES 16-18)

Focus this round was new content, and the first job was finding it: the shard sigils had been
turning the middle of every fairway into a white bloom cloud, so most of the game was literally
unreadable while aiming. That is fixed, then two new hazards and three new holes went in.

### The 10 worst problems at the start of this round
1. **THE MOON SHARDS BLINDED THE COURSE.** Three shard sigils per hole were 1.15 m ADDITIVE plates
   at 0.85 opacity, plus a 0.26 additive light shaft, plus a 1.25-strength fresnel shell, plus
   0.7-opacity glint sprites — all through bloom. On hole 1 the result was a 500 px white blob
   over the middle of the green: no turf, no aim line, no hazards (verified by hiding the shards
   with `eval`). This was the single worst thing in the game.
2. **No new content.** 15 holes, 2 modes, and every hazard type had existed since R08-R10.
3. **`MOON PTS 0` was a dead readout** — it only moved when a hole ended (open since R17).
4. **The menu chip row did not advertise the game**, so a first-time player could not see the
   range of mechanics; it still said nothing about the two newest ideas.
5. **The hole count was a lie the moment the roster changed** — anything hardcoded to 15 would
   have been wrong (`holecount` is dynamic, good, but the chips were not).
6. **Composition** (open since R17): ~40 % of every frame is dark plain on both sides of the lane.
7. **No hole overview / mini-map** (open since R17) — a two-platform hole takes a stroke to parse.
8. **The sink camera is too tight** (7.4 m on the cup): the flag pole and the pin crystal fill the
   frame and the celebration reads as "one big grey tube".
9. **The 'DRAG BACK & RELEASE' caption lands in the middle of the green** and is barely legible
   over pale turf.
10. **Difficulty is still unmeasured** — the pars on 16-18 have never been playtested end to end.

### What changed
- **NEW HAZARD — CRUMBLE TILES.** `crumblePad(cx, topY, cz, w, d, {cols, rows, delay, hold, color,
  trim})`: a bridge of rounded tiles, each with its own collider. Touch one and the whole pad
  rattles for `delay`, drops and tumbles into space (colliders go `off`, so the ball genuinely
  falls), hangs for `hold`, then re-materialises with a spark pop. The aim preview never triggers
  one (`!b.silent` guard) so the dotted line stays honest. Verified live: state goes
  idle -> wait -> fall -> rise and the ball drops through.
- **NEW HAZARD — GUST LANES.** `gustZone(cx, topY, cz, w, d, dx, dz, power, color)`: a rectangle
  of moving air with a steady sideways push (soft-edged, stronger in the middle), a scrolling
  4-stripe flow texture, a colour wash, neon boundary bars, downwind chevrons, and two spinning
  fan pods on the upwind/downwind edges. It is a LANE hazard, not a point source: you aim
  upwind and the read has to be made while you are already in the stream.
- **THREE NEW HOLES** (15 -> 18, par 57 -> 71):
  - **16 BREAKING GROUND** — par 4. Tee, a crumble bridge, a mid platform, a second crumble
    bridge, then the sunken green. Two bridges with different timings (0.45 s / 0.40 s) and
    different colours so the player learns which is which.
  - **17 CROSSWIND** — par 4. A wide 8 x 15 m fairway with three alternating gust lanes
    (right, left, right) plus bunkers, ice and a sweeper. The whole hole is an argument with
    the air.
  - **18 EVENT HORIZON** — par 6. The finale: blast door, a 7 m gust lane, a 4x2 crumble span,
    a gravity well, a jet vent, a rogue pod, a rift and a last crumble step before the cup.
  Everything old still builds: `clearCourse()` resets `gustList`/`crumbleList`, the level grid
  wraps to 4 rows, the end card and scorecard adapt (verified: "13 UNPLAYED HOLES NOT SHOWN").
- **SHARDS ARE PAINT NOW, NOT LAMPS.** Sigil 1.15 m additive 0.85 -> 0.82 m NORMAL 0.38; shaft
  0.26 -> 0.11; fresnel shell k 1.25 -> 0.62; glints 0.7 -> 0.34. The green is readable again and
  the gems still read as gems (verified on holes 1, 16, 17, 18).
- **MOON PTS IS LIVE.** The HUD tag now shows total + the points the CURRENT hole is worth
  (`holePoints(...).total`, marked "+N live"), so the number moves on every shot. (This exposed
  and fixed a real bug: `holePoints` returns an object, so the naive version printed
  `[object Object]`.)
- **Menu chips** advertise `CRUMBLE BRIDGES · GUST LANES`; the hole count and par chips are live.
- **`window.X`** debug hook (scene, camera, B, crumbleList, gustList) added for the harness.

### Verified
Zero console errors on the menu, `?hole1/16/17/18`, `?hole1&aim`, `?sink`, `?win`, `?rush`,
`?levels`, a real drag putt on hole 16 and a forced crumble trigger. 12 screenshots reviewed.

### Still weak (honest — the next round starts here)
1. **Difficulty of 16-18 is untested.** I never finished hole 16 or 18 with the mouse; the pars
   are guesses. Play them properly and re-tune par / `delay` / `hold` / gust `power`.
2. **Gust lanes are still subtle in play.** The floor stripes read at rest but the ball is often
   the only thing moving; a lane needs a stronger tell while the ball is inside it (the dust
   puffs are there but tiny).
3. **Crumble tiles read as decorative pads at rest.** Nothing says "this will drop" until you
   touch it — a hairline crack, a warning pulse when the aim preview crosses one, or a tile that
   dims as it is about to go, would make it a readable mechanic instead of a surprise.
4. **The aim preview does not show the crumble or the gust.** `simulateShot` runs the real
   physics, so a preview that crosses a gust lane SHOULD bend — it probably does, but nobody has
   looked. The preview never triggers a crumble, so a shot that ends on a bridge looks safer
   than it is.
5. **No mini-map / hole overview** (open since R17, still the biggest readability gap on a
   two-platform hole).
6. **Composition** (open since R17): the lane is still a strip in the middle of a dark plain.
7. **The sink camera is still 7.4 m on the cup** and the flag pole dominates the celebration.
8. **The menu Earth is still dimmer than the in-play one**, and the 46 m haze cylinder still cuts
   its base.
9. **Floating text is still DOM** and can land over HUD panels.
10. **The gust fan pods have no colliders**, so the ball rolls through them.

## History (earlier rounds, summarised)
- **R17** — art direction: Earth relit and re-placed, regolith rebuilt as grain, boulders moved
  to the skyline, shadows halved, turf desaturated, power dial shrunk to a gauge.
- **R16** — bugs, camera and the first ten seconds: `clampFocus()` everywhere, losing the ball
  became an event, onboarding caption, honest REACHES.
- **R15** — full playthrough polish: analytic `framingDist`, lane yaw, docked power readout,
  5x3 level select with difficulty bars.
- **R14** — moon points, hot streak, 5 ranks, reactive sound, lathe-cut gems.
- **R12** — lighting/art pass: exposure, bloom, mountain rings, power-law craters, frosted HUD.
- **R11** — camera around the ball, pin chevron, world relit to daylight.
- **R10** — playthrough polish: ghost comet, aim contrast, end-card loop, scorecard.
- **R09** — camera, hazard legibility, rush depth, real rift geometry.
- **R08** — new content: SHARD RUSH mode, jet vent, rogue pod drifter, rifts, holes 10-12.
- **R07** — art direction: grade pass, faceted crystals, light masts, crater relief.
- **R06** — controls and the first ten seconds: honest readout, camera ceilings.
- **R05** — compact HUD, bloom retune, contact disc, shards as a -1 mulligan, gear perks.
- **R04** — collectible goal, unlocks, six ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio,
  particles, lighting rig + bloom, hit-stop / fov punch / squash, IBL, recessed cup, confetti.
