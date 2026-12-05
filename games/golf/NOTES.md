# golf — NOTES

## Iteration 33 (R29 — the picture was lying: contrast, legibility, UI)

Brief this round: fun and depth. Time ran out before any new mode could be built, so this round
spent its budget on the thing every screenshot proved was wrong first: **the game was washing
itself out**. Every late hole was a milky white soup, the gates were invisible as targets, and a
quarter of the level-select grid was clipped. Fixing those is worth more than one more hazard.
Played with 17 frames: menu, tee-off, a real drag putt on hole 1, holes 9/12/19/20/21/22/23/24/25,
the sink celebration, SHARD RUSH, level select, scorecard, and a scripted sweep that loads all 25
holes (`sweep` eval, all 25 built with zero errors).

### The 10 worst problems I could see at the start of this round
1. **Bloom fired on the turf, not on the neon.** Threshold 1.12 is *below* the luminance of
   sunlit mint, so every hole bloomed: fairways went pastel-white, hazard edges dissolved, and on
   hole 25 the cup vanished entirely.
2. **Exposure 1.17 on a 3.7 sun + 1.18 fill clipped the whole value range.** Shadows had no shape,
   the sand and turf were the same value, and "pastel" had turned into "bleached".
3. **Hole 25 (the finale) read as a bug**: two white discs, no visible pin, no readable lane.
4. **Solar gates were invisible as targets.** A ring seen from the play camera is a circle lying on
   the green; nothing said "roll THROUGH here" or "it throws you that way".
5. **Level select clipped its own content**: 25 holes is four rows of seven and the fourth row sat
   under the scroll fade, so holes 22-25 looked like a rendering fault.
6. **Framing after a short putt wastes the frame**: bottom third is empty tee apron, ball in the
   lower-left, ~30 % of the picture is bare regolith (holes 1, 21, 25).
7. **Hole 23's far catch wall** is still a purple slab that hides the pin at a low pitch.
8. **No third mode.** SHARD RUSH is the only alternative to ROUND; the RINGS idea is still unshipped.
9. **Gates and spin decks are still absent from holes 1-21**, so a lazy player never meets them
   before hole 22.
10. **No replay system beyond per-hole bests**: no daily seed, no modifiers, no fail state other
    than the stroke cap, no run-level stakes.

### What changed
- **Bloom retuned as a system (1).** Threshold 1.12 → 1.62, radius 0.60 → 0.52, base strength
  0.28 → 0.22 (boost peak 0.50 → 0.48). Bloom now only fires on genuinely emissive things —
  gates, shards, pylons, the sink — and the course keeps its value structure. Verified on holes 1,
  21, 23, 24, 25: the spin decks now read as a brown deck and a cyan deck instead of two white
  blobs, and the pin on 25 is visible from the tee.
- **Exposure 1.17 → 1.05 (2).** The turf is green again, sand is warmer than turf, cast shadows
  have an edge. No re-lighting was needed; the rig was fine, the lens was not.
- **Solar gates got a GROUND CORRIDOR (4).** New `gateCorrTex` (edge rails + throat + forward
  chevron) painted under every gate, in the gate's own colour, pulsing gently. It is added inside
  `boostGate` at `-y`, so it lands on whatever platform is below the ring — air gates over a rift
  now mark the landing lane too. The line you must hit is drawn on the green.
- **Level select fits 25 holes for real (5).** Locked-tile tips clamped to one line (they were the
  only vertical slack) plus tighter line-height: four rows of seven sit clear of the gear strip in
  a 720 px window, nothing under a fade.
- **Framing floor investigated and REVERTED (6).** 8.0 → 9.6 m was tried and shot: the extra
  distance shrank the ball (the one thing you must read) and did not remove the near apron. The
  comment in `framingDist` now records the attempt so R30 does not repeat it. The real fix is
  per-hole camera angles + dressing the near wedge, not a global distance.

### Still weak (honest — R30 starts here)
1. **Nothing new was added to the game this round.** Zero new holes, mechanics or modes; the value
   was repair, not content. R30 should ship ONE of: the RINGS skill-shot mode (the gate system is
   80 % of the machinery), a daily/seeded modifier run, or three new holes.
2. **The empty near wedge is still there** (old problem, now measured, not fixed). Holes 1, 21, 25
   all put 25-35 % of the frame in bare regolith and the rest in empty tee turf. Needs per-hole
   camera pitch/angle tuning plus scenery in the near wedge, not a camera constant.
3. **Hole 23's catch wall** still hides the pin. The honest fix is a shorter ramp + a lower gate
   power, then a measured long-jump hole built from real ranges.
4. **Gates/spin decks still unused before hole 22.** Two or three of holes 15-21 should teach them.
5. **No fail state, no stakes.** ROUND mode cannot be lost except by the stroke cap; there is no
   reason to feel tension on a hole.
6. **The HUD is a wall of eight chips** and the goal is stated twice ("SINK IN 5" panel + TARGET
   PAR chip). It should collapse to one objective line plus a compact stat strip.
7. **The Earth is still a pale washed ball** (open since R27) and the ball itself is small and
   low-contrast against pale turf at the play camera.
8. **Nobody has played a full 25-hole round.** Every sink test still uses scripted `__M.sink`.
9. **Scorecard and end panels are still plain tables** (open since R27).
10. **No sound pass this round** — nothing regressed, but the putt/sink/hazard cues were not
    re-checked against the new picture.

## Iteration 32 (R28 — new content: spin decks, solar gates, holes 22-25)
`spinDisc` (tangential throw, first hazard that makes a straight shot the wrong shot), `boostGate`
(additive speed with a per-BALL cooldown so the aim preview cannot eat the real shot), four new
holes to 25 (par 103), map glyphs + legend for both, level grid compacted to fit. Its honest list
(gate tuning, decks as shortcuts, no full round, empty framing, appliance greens, washed Earth, no
third mode, gates unused early, no modifiers, plain tables) is what R29 attacked — legibility first.

## Iteration 31 (R27 — art direction: value, materials, ground, effects)
Value ladder fixed (turf/regolith/boulders separated), bunkers became bowls, dust became soft
billboards, the sink became a 6.6 m hero shot, pylons became lamps, aerial-perspective bands.

## Iteration 30 (R26 — bugs, controls, camera, game feel)
Anchored rocks, SELECT HOLE 7x3, one modal at a time, speed streaks from real ball speed, bunker
berms, smaller turn ring.

## Iteration 29 (R25 — full playthrough polish)
Daylight pass, 21-row scorecard in two columns, pin-following camera ceiling, stretched trail
beads, BEST/MEDAL chips, grey locked gear.

## History (earlier rounds, summarised)
- **R24** — light, HUD, camera, juice, full scorecard. **R23** — mag rails, cracker boulders,
  holes 19-21, QUASAR CORE.
- **R22** — art direction. **R21** — ball livery, turn ring, cup beacon. **R20** — regolith void,
  sink celebration, one modal at a time. **R19** — live hole map, hazard briefing, gust lanes.
- **R18** — crumble bridges, holes 16-18. **R17** — Earth relit, regolith rebuilt, power gauge.
- **R16** — bugs, camera, first ten seconds. **R15** — analytic framing, lane yaw, level select.
- **R14** — moon points, hot streak, ranks, reactive sound. **R12** — lighting/art pass.
- **R11** — camera around the ball. **R10** — ghost comet, end-card loop, scorecard.
- **R09** — camera, hazard legibility, rush depth. **R08** — SHARD RUSH, jet vent, pods, rifts.
- **R07** — grade pass, crystals, light masts. **R06** — controls. **R05** — HUD, shards as a
  mulligan, gear perks. **R04** — collectibles, unlocks, skins. **R01-R03** — first build.
