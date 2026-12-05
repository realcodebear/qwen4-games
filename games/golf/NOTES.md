# golf — NOTES

## Iteration 29 (R25 — FULL PLAYTHROUGH POLISH: THE PICTURE WAS NIGHT, THE CARD DIDN'T FIT, THE HUD COLLIDED)

Brief for this round: start screen → play → win/lose → restart, zero console errors, steady 60 fps,
every rough edge fixed. I played it properly again (17 shots: menu, level select, aiming, a real
mouse putt, the roll, holes 2/5/10/16/21, the sink celebration, the scorecard, the round card,
shard rush, restart).

### The 10 worst problems I could see at the start of this round
1. **The game was still NIGHT.** R24's "light pass" shipped a picture whose ground, boulders and
   platform hulls all sat in the same dark navy value as the sky. The brief's words are "soft
   pastel sci-fi" and 15 of 17 frames read as a diorama at 2 am.
2. **The scorecard showed 16 of 21 holes and sliced row 16 in half.** One 21-row table needs
   640 px in a 676 px panel that also has a title and a pinned button — the screen that sells the
   course could not display the course.
3. **The camera went claustrophobic near the pin.** The 6.2 m floor made a 3 m tap-out a macro
   lens: the ball 90 px across at the frame edge, the green off shot.
4. **The roll camera and the aim camera disagreed.** The travel branch capped distance at 16 m
   while the aim framing on the long holes now goes to 23+ m, so the camera punched IN the instant
   the ball moved on holes 19-21.
5. **The HOT STREAK pill sat on top of the HUD panel.** The card grows to 243 px with a two-line
   hole tip; the pill and the message bar were pinned to fixed 212/272 px tops.
6. **The rush clock sat on top of the 21-pip strip**, hiding pips 5-14 for the whole mode.
7. **"MEDAL ★★★" before the first putt** — a small lie that has been on the list since R24.
8. **The ball wore a black ring.** The R16 "hard dark contour" shell at 1.17× / 0.78 alpha reads
   as a sticker outline at play size, especially against the now-lit regolith.
9. **The trail beads were pale bubbles.** Additive beads tuned for a dark plain turned into a
   chain of grey dots over a lit one; the ball looked like it was dragging soap.
10. **Locked gear was seven identical grey circles**, and the message chip's fade-out left 200 ms
    of ghost grey text floating over the regolith that looks like a rendering bug.

### What changed
- **REAL DAYLIGHT PASS.** Regolith base albedo #6f6b82 → #a5a2b8 and material colour 0xb4b2c0 →
  0xdad8e6, the distance falloff floor 0.50 → 0.92 and the far mix target lifted 2×, crater floors
  softened (they had become big dark ovals once the base was bright), boulders up a value step so
  they still sit ON the plain, hull plating #67618f → #8f88b8 (the platforms were black boxes with
  a green lid), hemi fill 0.95 → 1.18, env 0.40 → 0.62, fog 0x2a2950 → 0x474672, exposure 1.13 →
  1.17. The plain is now a lit lunar surface under a black sky, which is what the brief describes.
- **SCORECARD REBUILT AS TWO COLUMNS.** New `courseCardHTML()`: holes 1-11 | 12-21, each row
  number / name / par / your score / shards, the live hole highlighted, plus a summary strip
  (course par, played, strokes, ★, ◆). All 21 holes on screen with room to spare; the round card
  keeps its old short table.
- **CAMERA.** Framing floor 6.2 → 8.0 m (a tap-out reads as a putt, not a macro), ceiling now
  `13 + pinDist*0.78` capped at 26 m so an 18 m lane still contains its own flag, and the travel
  branch uses exactly the aim rule (the 16 m cap is gone) so the cut into the roll is invisible.
- **HUD LAYOUT IS MEASURED, NOT GUESSED.** `--hudh` is written from the card's real offsetHeight
  every HUD tick; the streak pill and the message bar hang off it. The pip row now carries a
  per-hole tooltip (name, par, your best) and scales on hover, so it is a readout, not decoration.
  The rush clock hides the pip strip instead of covering it.
- **HONEST MEDAL CHIP.** Before the first stroke it says `MEDAL PAR ★★★` (the target); once you
  are putting it shows the medal you are on pace for. "MOON PTS … live" became "… if holed".
- **BALL AND TRAIL RETUNED FOR A LIT WORLD.** Contour shell 1.17× → 1.10×, alpha 0.78 → 0.52,
  colour lifted; trail beads 45 % smaller, fully saturated, so the ribbon reads as light again.
- **Message chip fades in 0.11 s** instead of 0.18 s (the ghost-text window is nearly gone), and
  locked gear keeps its own colour at low saturation so the reward row shows what you are working
  towards.

### Still weak (honest — the next round starts here)
1. **The Earth on the title screen is a grey-olive disc** while the in-game one is a lovely blue
   marble. Same object, same per-frame anchor, different phase/lighting read. It is the biggest
   single piece of art on the first screen and it still does not pay.
2. **Hole 21 is still visual noise** — six mechanics at one scale, the far green washes out to
   near-white mint, and the pin is a 12 px flag at the top edge. It needs a rebuild, not a tweak.
3. **Turf is still flat** (open since R22) and the bunker still reads as a beige blob.
4. **The mid-ground craters now read as big soft "eyes"** on the plain at 20-60 m. Better than
   before, but the tiling is findable.
5. **No new mechanic or hole this round** — R25 was picture, layout and camera. Content is still
   the 21 holes that landed by R23.
6. **No speed streaks** (open since R23): the mag rail and a full-power putt still go fast with no
   lines. The trail is the only motion cue.
7. **No daily seed, no modifiers, no fail state beyond the stroke cap.** "One more try" is still
   carried only by the personal best and the rush clock.
8. **The roll dust is invisible at the play camera.** 7 cm additive chips at 8-12 m are 1-2 px;
   the brief's "moon-dust puffs on every bounce" is nominally implemented and practically absent.
9. **The pylon light cones still have a visible silhouette** where they meet the turf.
10. **Nobody has verified a full 21-hole round end to end.** Every sink test in this round used
    `__M.sink()`; the stroke-cap pick-up path and the real end-of-round card have not been played
    through since R23.

## Iteration 28 (R24 — light, HUD, camera, juice, scorecard)
Played it and listed 10 problems: the world was night not pastel, the scorecard was an empty
panel, HUD text overlapped, dead chips, the camera cut the pin off on long holes, no roll juice,
no medal/record in the HUD, no reason to replay, a wall of menu chips, a grey Earth. Fixed with an
exposure/fill lift, a full 21-row scorecard, a pin-following camera ceiling, stretched trail beads
and roll dust, BEST/MEDAL chips, and menu chips 11 → 7.

## Iteration 27 (R23 — new content)
MAG RAILS, CRACKER BOULDERS, holes 19-21 (SHATTER POINT, MAG RAIL, SMASH AND RUN), the 7th ball
QUASAR CORE, map glyphs and legend entries. Course is 21 holes / par 84.

## History (earlier rounds, summarised)
- **R22** — art direction: mid-ground band, purple haze gone, pylons are lamps, messages docked left.
- **R21** — ball livery, turn ring, cup beacon, menu footer. **R20** — regolith void, sink celebration, one modal at a time.
- **R19** — live hole map, hazard briefing, visible gust lanes. **R18** — crumble bridges, holes 16-18.
- **R17** — Earth relit, regolith rebuilt, boulders to the skyline, power gauge. **R16** — bugs, camera, first ten seconds.
- **R15** — analytic framing, lane yaw, level select with difficulty. **R14** — moon points, hot streak, ranks, reactive sound.
- **R12** — lighting/art pass: exposure, bloom, mountain rings, craters, frosted HUD. **R11** — camera around the ball, world relit.
- **R10** — ghost comet, aim contrast, end-card loop, scorecard. **R09** — camera, hazard legibility, rush depth, rift geometry.
- **R08** — SHARD RUSH mode, jet vent, rogue pod drifter, rifts, holes 10-12. **R07** — grade pass, faceted crystals, light masts.
- **R06** — controls and the first ten seconds. **R05** — compact HUD, contact disc, shards as a mulligan, gear perks.
- **R04** — collectible goal, unlocks, ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio, particles, bloom, hit-stop, IBL, confetti.
