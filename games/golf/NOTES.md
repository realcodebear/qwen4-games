# golf — NOTES

## Iteration 24 (R21 — BUGS, CONTROLS, CAMERA, GAME FEEL)

Brief for this round: bugs / controls / camera / feel — it has to answer in the first ten seconds.
I shot the menu, TEE OFF, a live aim, two real putts, the rest framing, holes 9 and 16, and the
re-shoot of hole 1 after every edit. Zero console errors in every state. ~28 minutes, so the round
is deliberately narrow: four systems touched, everything else left alone.

### The 10 problems I could see at the start of this round
1. **The ball was a grey pebble.** The pink/cyan marks were 8 px hairlines on a 256 px map, so at
   the 45-55 px the ball actually occupies they averaged out to "slightly warm grey". The one
   object the eye must never lose was the least readable thing on the course (open since R20 #5).
2. **After one second of rest the frame stopped saying "your turn".** The ready ring popped for
   1 s and then went to opacity 0 forever; from then until you grabbed, nothing at the ball
   indicated a putt was available. On hole 1 that is the whole first-ten-seconds problem.
3. **The cup beacon read as a grey pole through the top of the frame** (open since R20 #6): a flat
   additive cylinder with hard top and bottom edges, drawn at full strength at any distance.
4. **The menu footer was a run-on sentence** ("ROUND — 12 holes against par. | SHARD RUSH — …")
   that wrapped to two lines under the buttons, and it still said 12 holes in an 18-hole game.
5. **Composition: the left third of a wide hole is empty regolith** (open since R17, third round
   running). R20 fixed the *brightness*; the *density* near the course is still missing.
6. **The camera floor of 6.2 m is very tight.** On a short approach the near wall, the pylon and
   the bunker fill the frame and the ball ends up in a corner; you lose the read on the lane.
7. **HUD duplication**: `MOON PTS 1,840 +1,840 LIVE` says the same number twice, and the 18 pips
   are identical dots that carry no information until a hole is finished.
8. **Floating messages sit at `top:136px`, dead centre**, i.e. over the Earth and often over the
   pin on the first putt of a hole (open since R20 #8).
9. **No speed feedback while the ball travels.** Dust puffs and a trail exist, but nothing sells
   8 m/s: no streaks, no exposure change, no roll pitch change with speed.
10. **Difficulty of 16-18 is still unverified end to end** (open since R20 #4) and the gust fan
    pods still have no colliders (open since R18 #3).

### What changed
- **THE BALL HAS A LIVERY NOW.** Bands 8 px → 46 px pink / 26 px cyan, opaque, base #fffdf8,
  emissive 0x223044@0.5 → 0x5a6a86@0.55. At 45 px the ball is unmistakably a marked golf ball on
  mint turf, pale regolith and in shadow. Verified on holes 1, 9 and 16.
- **THE "YOUR TURN" CUE NEVER STOPS.** After the 1 s pop the ring settles into a slow breathing
  pulse (0.10-0.23 alpha, 1.04-1.17 scale) for as long as the ball is at rest, and drops the
  instant you press. The frame now always tells you a putt is available.
- **THE BEACON IS LIGHT, NOT GEOMETRY.** 3.2 m flat cylinder → 2.5 m plume with a gradient alpha
  ramp that is gone before the sky, plus `updatePinShaft()` fading it with camera distance
  (0.18×-1×, full fade by 22 m). It no longer cuts the top of the frame on a long hole.
- **Menu footer rewritten** as two labelled facts on one line; "12 holes" → 18.

### Still weak (honest — the next round starts here)
1. **Composition is STILL the #1 gap** (open since R17). The dead space is the 15-120 m annulus
   between the course and the horizon: every prop goes through `sceneryGround()`, which clamps
   `t` to 18-120 m, so nothing ever stands in the middle ground. The fix is a mid-ground band
   (boulders, crater rims, dust devils, a derelict lander) at 12-40 m, or a tighter default fit.
2. **Camera floor 6.2 m is too tight** on short approaches — the frame fills with the near wall.
   A 7.4 m floor plus a slightly higher pitch on short gaps would keep the lane readable.
3. **No travel-speed feedback** (#9 above): add speed streaks / a little exposure lift / roll
   pitch that tracks speed. This is the cheapest remaining "satisfying" win.
4. **Floating messages still land over the world centre** (#8).
5. **HUD duplication and the inert 18-pip row** (#7).
6. **Gust fan pods still have no colliders** (R18) and **16-18 are still untested end to end**.
7. **No daily seed / adaptive difficulty**; "one more try" is carried only by localStorage.
8. **The menu Earth is dimmer than in play** and the haze cylinder still cuts its base (R18).
9. **End-card RANK box is still a third of the panel**; the table wants more room.
10. **Floating text is still DOM** and can collide with HUD panels.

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
