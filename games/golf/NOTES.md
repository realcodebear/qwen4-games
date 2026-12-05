# golf — NOTES

## Iteration 28 (R24 — PLAY-TESTED ROUND: LIGHT, HUD, CAMERA, JUICE, SCORECARD)

This round I actually PLAYED it (18 screenshots: menu, level select, hole 1 aiming/firing/sinking,
holes 5/10/16/19/20/21, the round card, shard rush) and listed what a harsh reviewer would see.

### The 10 problems I could see at the start of this round
1. **The world was NIGHT, not pastel.** Exposure 0.98 + 0.60 hemi fill: the fairway, the regolith
   and the boulders all sat in the same dark navy value. The brief's own words are "soft pastel".
2. **The scorecard was an empty panel.** On hole 1, Tab / SCORECARD showed a title and one button —
   the one screen that sells 21 holes of content said nothing.
3. **HUD text sat on top of other HUD text.** The hole title card (top 224 px) landed straight
   through the HOT STREAK pill (top 212 px) on every hole with a streak — illegible on 21.
4. **Dead HUD chips.** "ROUND 0" was zero on every hole you were on, "MAX 8" was unexplained, and
   the "TO THE PIN" gradient bar meant nothing.
5. **The camera cut the pin off the frame** on the long holes (19-21, 18 m of lane) — the 16 m
   distance ceiling meant the one thing you aim at was off screen.
6. **No juice while the ball moved.** Trail beads were additive at 0.20-0.40 lightness (a grey
   smudge) and the roll emitted two 7 cm boxes every 55 ms — a fast putt looked like a marble
   sliding on glass. The brief asks for moon-dust puffs on every bounce.
7. **Nothing in the HUD told you how the hole was going** — no medal, no record, only a stroke count.
8. **No reason to replay a finished hole** — the personal best existed only in the level-select grid.
9. **The menu was a wall of eleven feature chips** that had grown every round and said nothing.
10. **The Earth on the title screen was a grey-tan blob** (sun behind it → the whole disc was the
    0.62 night floor), which is the single biggest piece of art on the first screen.

### What changed
- **LIGHT PASS.** Exposure 0.98 → 1.13, hemi fill 0.60 → 0.95 (cool sky / warm ground), regolith
  bounce 0.30 → 0.52, fog pushed out (62/300) and lightened, vignette 1.15 → 0.82, grade gain 1.05,
  saturation 1.30, and the turf base #81d4ae → #68c99d so the fairway keeps its chroma against a
  now-bright plain. The course finally reads as a toy under a sun instead of a diorama at 2 am.
- **EARTH RELIT.** Night floor 0.62 → 0.95 and earthshine 0.09/0.14/0.26 → 0.13/0.19/0.36: the
  planet is a pastel marble from every camera angle, including the title screen.
- **HUD REBUILT AROUND GOALS.** "ROUND" became **BEST** (your record on this hole, from the save
  file); "TO THE PIN" moved next to **TO SINK** and gained a **MEDAL ★★★** chip that shows the
  stars you would bank if the next putt dropped. The title card moved to 272 px so nothing overlaps.
- **SCORECARD IS NOW A PROGRESS REPORT.** The in-game card always renders the whole 21-hole table
  (par, your best under the hole name, shards); only the round card keeps its short list.
- **CAMERA CEILING FOLLOWS THE PIN** (`12 + pinDist()*0.62`, capped 23 m) so the flag is in frame
  on holes 19-21 instead of clipped at the top edge.
- **ROLL JUICE.** Trail beads are 1.7× brighter and now STRETCH along the direction of travel with
  speed (a dash at 11 m/s, a dot at 1 m/s); the roll throws 2-4 dust puffs every 30 ms behind and
  beside the contact patch, scaled by speed, with a new short-life parameter on the burst pool so
  they fade like dust instead of lingering like confetti.
- **Menu chips 11 → 7**, one line each.

### Still weak (honest — the next round starts here)
1. **Hole 21 is still visual noise** — six mechanics at one scale, dark boulders, and the lane
   still fills the frame edge to edge. It needs a rebuild, not a tweak.
2. **The purple haze band at the horizon** is still there in the mid-ground and flattens the sky.
3. **No new mechanic or hole this round** — R24 was light/HUD/juice. The content is still 21 holes
   that all landed by R23.
4. **No daily seed, no modifiers, no fail state beyond the stroke cap.** "One more try" is still
   carried only by the personal best.
5. **Speed streaks are still missing** — the mag rail and a full-power putt go fast with no lines.
6. **Level select: the third row is behind a fade mask** and looks clipped; gear spheres are all
   identical grey until earned, so the reward row reads as seven empty circles.
7. **Turf is still flat** (open since R22) and the bunker still reads as a beige blob.
8. **The 21-pip row top-right is still inert decoration.**
9. **The medal chip shows ★★★ before the first putt**, which is a small lie.
10. **The end card's "0 MOON PTS" and the HUD's live total can disagree** (open since R14).

## Iteration 27 (R23 — NEW CONTENT: TWO NEW MECHANICS, THREE NEW HOLES, A SEVENTH BALL)

Brief for this round: add real content; everything old keeps working. Zero console errors in every
state I could reach (menu, level select, shard rush, every one of the 21 holes, a sink, a smash).

Problems then: no new content in five rounds, nothing destroyable, nothing that GIVES speed, no
new reward, a stale menu, no way to fire a shot from the harness, a hole map that could not draw
rails or rocks, boulders built 3 m tall, and a smash that bounced the ball back.

What changed: **MAG RAILS** (`magRail`, a recessed channel that pumps the ball to the rail's speed
— the first thing in the game that gives you speed, and the aim preview runs the same `stepBall`);
**CRACKER BOULDERS** (`cracker`, real sphere colliders that take `imp*smash - 1.6` and shatter into
pooled rock debris, letting the ball through at 60 % instead of bouncing); **holes 19-21** (SHATTER
POINT, MAG RAIL, SMASH AND RUN — course is now 21 holes / par 84); the 7th ball **QUASAR CORE**;
map glyphs, legend entries and hazard pills for both; blast doors re-phase on hole load.

Still weak after R23 (most are fixed now or carried into R24's list): holes 19-21 unplayed, the mag
rail has no collider of its own, debris chips read as confetti, boulders are navy blobs, no speed
streaks, flat turf, an inert pip row, gust pods without colliders, no daily seed.

## History (earlier rounds, summarised)
- **R22** — art direction: the mid-ground band exists, the purple haze is gone, the sky is space
  again, the pylons are lamps, messages docked left.
- **R21** — bugs/controls/feel: ball livery, turn ring, cup beacon, menu footer.
- **R20** — playthrough polish: regolith void fixed, sink celebration, one modal at a time.
- **R19** — readability + rewards: live hole map, hazard briefing, gust lanes made visible.
- **R18** — crumble bridges, gust lanes, holes 16-18; shard sigils toned down.
- **R17** — art direction: Earth relit, regolith rebuilt, boulders to the skyline, power gauge.
- **R16** — bugs, camera and the first ten seconds.
- **R15** — full playthrough polish: analytic framing, lane yaw, level select with difficulty.
- **R14** — moon points, hot streak, 5 ranks, reactive sound, lathe-cut gems.
- **R12** — lighting/art pass: exposure, bloom, mountain rings, craters, frosted HUD.
- **R11** — camera around the ball, pin chevron, world relit to daylight.
- **R10** — playthrough polish: ghost comet, aim contrast, end-card loop, scorecard.
- **R09** — camera, hazard legibility, rush depth, real rift geometry.
- **R08** — new content: SHARD RUSH mode, jet vent, rogue pod drifter, rifts, holes 10-12.
- **R07** — art direction: grade pass, faceted crystals, light masts, crater relief.
- **R06** — controls and the first ten seconds.
- **R05** — compact HUD, bloom retune, contact disc, shards as a -1 mulligan, gear perks.
- **R04** — collectible goal, unlocks, ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio,
  particles, lighting rig + bloom, hit-stop / fov punch / squash, IBL, recessed cup, confetti.
