# golf — NOTES

## Iteration 23 (R20 — FULL PLAYTHROUGH POLISH: THE WORLD STOPPED BEING A VOID)

This round's brief was playthrough polish: start screen → win/lose → restart, zero console errors,
steady 60 fps, every rough edge. I played ~20 screenshots across the menu, holes 1/5/9/13/16/17/18,
the level select, the scorecard, the end card, SHARD RUSH and two real mouse putts. FPS measured
60 in every state. Zero console errors in every state, before and after.

### The 10 worst problems at the start of this round
1. **~40 % of every frame was flat near-black** (open since R17). R16 crushed the regolith to 13 %
   brightness past 62 m to hide its tiling; the price was that the brief's "cratered grey moon
   surface" never appeared and the courses floated in a purple void.
2. **The sink celebration was invisible.** Confetti chips were 0.13 m and lived < 1 s — at the sink
   camera that is 3 px. The "confetti in the cup" the brief asks for could not be seen at all.
3. **The "DRAG BACK & RELEASE" caption landed on the fairway** (open since R17) and, worse, the
   hint bar it duplicated is already at the bottom of the screen.
4. **The pin halo blew out into a white star** that covered the flag and read as a lens artefact.
5. **Modals stacked.** Opening SCORECARD while the level select was open dimmed the whole screen
   to mud and left an unreadable card on top of a grid.
6. **The scorecard was an empty box** ("SCORECARD / MOON MINI GOLF / KEEP PUTTING") before you had
   played anything.
7. **The gear-unlock toast landed dead centre over the cup** at the exact moment of the celebration.
8. **Every level-select tip was cut mid-word** (`white-space:nowrap` + ellipsis: "tap it,…").
9. **Crumble tiles looked like decorative pads at rest** — nothing about the tile said "this will
   not hold you twice"; only the tiny map chip warned you.
10. **The map had no legend** (open since R19) — six hazard glyphs, nothing taught them.

### What changed
- **THE REGOLITH IS A SURFACE NOW.** Falloff floor 0.13 → 0.44, horizon haze retuned (starts 40 m,
  ends 150 m) plus a new horizon lift band at 70-228 m, albedo 0xa9a2c2 → 0xbdb6d4, envMap 0.34 →
  0.42, hemisphere fill 0.46 → 0.62. The plain now reads as cratered grey-lavender regolith with
  visible relief, the frame is no longer half void, and the pastel course still wins on contrast.
  This is the single biggest visual change in the game since R17.
- **THE CUP CELEBRATION ACTUALLY HAPPENS.** Chips 0.13 → 0.19 m, life 0.7-2.4 s (was 0.5-0.9 s),
  110 + 2×40 chips, and a third burst from the flag pole itself so the celebration is anchored to
  the thing you aimed at.
- **The onboarding caption is gone**; the on-ball gesture keeps its travelling dot + direction
  arrow, and the bottom control bar still spells the gesture out. No text over the course, ever.
- **Pin halo** 0.30/0.9 m → 0.16/0.52 m, pulse 0.55 → 0.35: a small warm bloom behind a crystal.
- **One modal at a time.** `openScorecard()` closes the level select (and the end card path) first.
- **Empty scorecard explains itself** instead of showing a bare button.
- **Gear toast docked bottom-left**, out of the celebration; it still centres when a modal is open.
- **Level-select tips wrap to two clamped lines** — all 18 tips now finish.
- **Crumble tiles have cracks.** A code-drawn fractured-plate texture on the top face, and an idle
  bridge breathes faster and brighter as the ball comes within 2.2 m.
- **Hole map legend**: a glyph row under the plate listing ONLY the systems this hole contains
  (SAND / ICE / RIFT / CRUMBLES / GUST / JET / PAD / WELL / POD / RING / DOOR / LIFT / SWEEP / SHARD).

### Verified
Menu, `#all`, `#levels`, `#rush`, `#win`, holes 1/5/9/13/16/17, two real mouse putts on hole 1
(3 shards, 2,120 pts, PUTTS 2), the sink celebration, the scorecard over the level select, the
empty scorecard. 17 screenshots reviewed. 60 fps and zero console errors in every one.

### Still weak (honest — the next round starts here)
1. **Composition is still the #1 gap** (open since R17, better but not fixed). The plain is no
   longer black, but on wide holes the lower-left and right thirds are still empty ground. The
   fix is scenery density NEAR the course (crater rims, a derelict lander, dust devils) or a
   tighter default fit — not more lighting.
2. **Hole 16's second platform sits in shadow.** Two-platform holes read as "the important half is
   dark". `placeLights` frames the bounding box, so the far deck gets no key.
3. **The gust fan pods still have no colliders** (open since R18) — the ball rolls through them.
4. **Difficulty of 16-18 is still untested end to end.** Par 6 on hole 18 is a guess.
5. **The ball is a dull grey sphere at distance.** It has a dark contour and a contact ring, but
   against the now-brighter regolith it needs one more notch of separation (a coloured seam that
   reads at 20 px, or a faint ground projection).
6. **The pin beacon shaft is a visible grey pole** through the top of the frame on long holes;
   it should fade out with distance instead of reading as geometry.
7. **No daily seed / adaptive difficulty.** "One more try" is still carried only by localStorage.
8. **Floating text is still DOM** and can land over HUD panels.
9. **The end card's RANK box is still a third of the panel**; a one-line rank strip would give the
   table room to breathe.
10. **The menu's Earth is still dimmer than in play**, and the 46 m haze cylinder still cuts its
    base (open since R18).

## History (earlier rounds, summarised)
- **R19** — readability + rewards: live hole map, hazard briefing on the power gauge, gust lanes
  made visible, scorecard/level-select fit, personal-best event.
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
