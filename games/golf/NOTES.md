# golf — NOTES

## Iteration 22 (R19 — READABILITY + REWARDS: HOLE MAP, HAZARD BRIEFING, LIVE GUST LANES)

This round's brief was fun and depth. The honest diagnosis was that the game already HAS depth
(18 holes, 10 hazard types, two modes, moon points, ranks, gear) but you cannot SEE any of it:
a two-platform hole cost a stroke to parse, gust lanes were a smudge, and the aim preview never
mentioned a hazard. So the round went into making the existing depth legible, then into rewards.

### The 10 worst problems at the start of this round
1. **No hole overview.** A two-platform hole (16, 18) took a stroke to understand; the map of the
   hole lived only in the player's head. Open since R17.
2. **The aim preview lied by omission.** `simulateShot` runs the real physics, so the dotted line
   crosses bridges and gust lanes — but nothing said so. A shot that ended on a crumble bridge
   looked SAFER than it was.
3. **Gust lanes were invisible in play.** Sheet at 0.42 additive over pale turf = a faint wash.
   On hole 17 the ball was the only thing that looked like it was doing anything.
4. **The scorecard clipped.** 18 holes in a 5-column grid and a 720 px window: row 16 was sliced
   in half and 17-18 were unreachable without discovering that the body scrolls.
5. **Level select had the same clipping** — holes 16-18 were half-cut by the gear strip.
6. **The end card contradicted itself**: "◆ 11/54" in the total row and "MOON SHARDS RECOVERED
   0/54" (a lifetime total) directly underneath.
7. **The sink camera at 7.4 m** put the flag pole and pin crystal across the whole frame.
8. **A new personal best was never celebrated** — the best score went into a table nobody reads.
9. **~40 % of every frame is still dark empty regolith** (open since R17) — worse on wide holes.
10. **No harness hooks**, so testing a specific hole meant a page reload and a hash; half the
    screenshots this round were of the menu by accident.

### What changed
- **NEW SYSTEM — HOLE MAP.** `#mapwrap` bottom-right: a live top-down plan drawn to a 2D canvas
  every 50 ms, oriented to the CAMERA (up on the map = away from you). It draws turf platforms,
  bunkers, rifts, **dashed** crumble bridges (dimmed once a bridge has actually dropped), bounce
  pads, gravity-well rings, gust lanes **with animated downwind arrows**, jet vents, rogue pods,
  pulsing shard diamonds, a flag + pulsing ring on the cup and the ball. Auto-fit is on the
  **bounding box** of every platform corner in map space, not on a radius — radius fit made a
  5 x 14 m lane 30 px wide inside a 158 px plate. This is the single biggest readability change
  in the game: hole 16 and 17 can now be planned from the tee.
- **NEW — HAZARD BRIEFING on the power gauge.** `previewHazards()` walks the simulated path
  (~40 points) and names everything on the line: `✖ THE LINE LEAVES THE COURSE`, `⚠ RIFT`,
  `⚠ BRIDGE — IT DROPS UNDER YOU`, `≋ CROSSWIND — IT WILL DRIFT`, `▨ SAND`, `❄ ICE`. Verified
  live: hole 16 at 40 % power shows the bridge chip, hole 1 shows nothing.
- **GUST LANES ARE REAL NOW.** Floor sheet 0.42 -> 0.85, colour wash 0.09 -> 0.20. Hole 17 reads
  as three distinct streams at a glance, and the map shows them too.
- **Scorecard + level select fit.** `#scbody`/`#endbody` got the same bottom fade mask as the
  level grid so a clipped row reads as "scroll me". Level select went 5 columns -> **6 columns**:
  18 holes now sit in three clean rows with nothing cut.
- **End card stopped contradicting itself.** The lifetime line is labelled `ALL-TIME` and now
  also shows `GEAR n/6`; the round's ◆ total is `max(lifetime, this round)` so it can never be
  smaller than the rows above it.
- **Personal best is an event.** Beating your card on a solo hole prepends a gold
  `★ NEW PERSONAL BEST — n BEATEN` banner, a three-note fanfare, extra confetti, a bloom punch
  and a camera shake.
- **Sink camera** 7.4 m -> 8.7 m: the cup is still the subject but the turf, the hazards and the
  confetti stay in shot.
- **`window.__M`** harness hooks: `hole(i)`, `sink()`, `rush()`, `unlock()`, `levels()`, `mm()`,
  `st()`, `draw(t)`. (Also exposed the stale-array trap: `window.X.crumbleList` is a snapshot,
  `clearCourse()` reassigns it.)

### Verified
Zero console errors on the menu, `#all`, `#rush`, `#levels`, `#hole9`, `#sink`, `#win`, a real
drag putt on hole 1 (PUTTS 1, 2 shards, 1,980 pts), holes 16/17 via the harness, the aim preview
with and without hazards, and the sink celebration. 20+ screenshots reviewed.

### Still weak (honest — the next round starts here)
1. **Composition is STILL the biggest visual gap** (open since R17). The map helps the corner but
   ~40 % of the frame is dark plain on wide holes. Needs real scenery density near the course, or
   a tighter fit + a stronger horizon.
2. **Difficulty of 16-18 is still untested end to end.** I forced sinks and aimed, but I have
   never finished hole 18 with the mouse. Par 6 on it may be wrong.
3. **The 'DRAG BACK & RELEASE' caption still lands on the fairway** (open since R17). It should
   live beside the ball over the kerb, not over the middle of the green.
4. **Crumble tiles still look like decorative pads at rest.** The chip now warns you, but the
   tiles themselves have no cracks and do not rattle before they go.
5. **The gust fan pods have no colliders** (open since R18) — the ball rolls through them.
6. **The 'SHARD RUSH' intro banner outlives its 2.2 s** (it was still up at 6 s) and the
   `NEW GEAR UNLOCKED` toast lands over the middle of the green.
7. **The map has no legend.** Six hazard glyphs are drawn but nothing teaches them; a first-time
   player will read the sand as a blob.
8. **The Earth is still dimmer on the menu than in play**, and the 46 m haze cylinder still cuts
   its base (open since R18).
9. **Floating text is still DOM** and can land over HUD panels.
10. **No adaptive difficulty / no daily seed.** "One more try" is carried entirely by the
    localStorage bests; a seeded daily card would be the cheapest real replay hook left.

## History (earlier rounds, summarised)
- **R18** — crumble bridges, gust lanes, holes 16-18; the shard sigils stopped blinding the course.
- **R17** — art direction: Earth relit and re-placed, regolith rebuilt as grain, boulders moved
  to the skyline, shadows halved, turf desaturated, power dial shrunk to a gauge.
- **R16** — bugs, camera and the first ten seconds: `clampFocus()` everywhere, losing the ball
  became an event, onboarding caption, honest REACHES.
- **R15** — full playthrough polish: analytic `framingDist`, lane yaw, docked power readout,
  level select with difficulty bars.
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
