# golf — NOTES

## Iteration 27 (R23 — NEW CONTENT: TWO NEW MECHANICS, THREE NEW HOLES, A SEVENTH BALL)

Brief for this round: add real content; everything old keeps working. Zero console errors in every
state I could reach (menu, level select, shard rush, every one of the 21 holes, a sink, a smash).

### The 10 problems I could see at the start of this round
1. **No new content in five rounds.** The game had 18 holes and every mechanic (windmill, loop,
   ferry, ice, wells, rings, jets, pods, rifts, doors, lifts, crumbles, gusts) landed by R18. The
   last three rounds were all art direction, so the *game* had not grown at all.
2. **Nothing in the game is destroyable.** Every obstacle is permanent, so a bad line is a dead
   line forever and there is no "I made that happen" moment.
3. **Nothing ever gives you speed.** Every surface only takes speed away (turf, sand, ice just
   takes it less). There is no mechanic where the game throws you.
4. **No new reward.** The 6-ball gear row and the star/shard unlocks have been static since R05.
5. **The menu sells a 5-chip feature list that stopped growing** — a player who finished hole 18
   sees the same menu as a new player.
6. **No harness way to fire a shot** — every physics test had to be driven with a mouse drag, so
   new mechanics were effectively untestable (this is why R22 shipped untested holes 16-18).
7. **The hole map cannot draw a rail or a rock** — new content would have been invisible on it.
8. **The hazard briefing only knows hazards** — nothing tells you when the dotted line is about to
   do something GOOD for you.
9. **The boulders I added were 3 m mountains** (found immediately: `r*1.9` scale on a 1 m rock
   mesh swallowed the fairway and hid the pin).
10. **The first version of "smash the boulder" bounced the ball BACK** — three rocks in a row
    killed the shot dead, so the smash lane was strictly worse than threading the gap.

### What changed
- **MAG RAILS (new mechanic).** `magRail(x,y,z,w,d,dx,dz,power,color)`: a recessed dark channel
  cut into the turf with side rails, a scrolling arrow texture (per-rail texture clone, so rails
  never sync), sequenced coil rings and two kicker posts. Physics: while the ball is grounded on
  the strip its along-axis speed is pumped at 15 m/s² up to the rail's own speed. Spark trail,
  a rising magnetic whine, trail heat and a small fov kick on entry. It is the first mechanic in
  the game that GIVES speed, and the aim preview runs the same `stepBall`, so the dotted arc
  already knows you get flung.
- **CRACKER BOULDERS (new mechanic).** `cracker(x,y,z,r,{glow,hp})`: a faceted hollow rock with
  glowing seams, a turf ring and a halo, on a real sphere collider. Every hit does
  `imp*smash - 1.6` damage; a hit that exceeds its hp **shatters** it — rock-chip debris
  (new 120-instance pooled system), dust, sparks, screen flash, camera shake, hit-stop, a
  low boom and a "SMASH" float — and the ball **punches through with 60 % of its speed** instead
  of bouncing. A rock that is only dented shrinks, glows hotter and wobbles as it cracks.
  The preview ball bounces off but never breaks one, so the dotted line stays honest.
- **THREE NEW HOLES (19-21, the course is now 21 holes / par 84).**
  19 **SHATTER POINT** (par 4) — a wall of four boulders with one baited gap on the right;
  verified: a full-power straight smash leaves you 1.7 m short of the pin (smash + 2 = birdie).
  20 **MAG RAIL** (par 4) — tee deck → a rail guideway that ends in mid-air → a lower green;
  verified: a 0.7-power putt rides the rail at 9.5 m/s, flies the void and sinks. A second short
  rail on the green is the bailout line.
  21 **SMASH AND RUN** (par 5) — door, a boulder gate flanked by two rails, a gust lane, a rift,
  a pod patrol and a launch pad to a side green: the whole toolkit in one hole.
- **SEVENTH BALL: QUASAR CORE** (42★ + 45◆, +20 % power, `smash: 1.9` — it cracks boulders at a
  fraction of the impact). `GEARFX.smash` is new and feeds both the damage and the preview.
- **The new content is legible everywhere**: hole-map glyphs (rail strip with an arrow, hex rock
  that goes hollow once smashed), two new legend entries, and two new gold hazard pills —
  "◆ BOULDER — HIT IT HARD TO SMASH" and "≫ MAG RAIL — FREE SPEED". Menu chips now say
  MAG RAILS · SMASHABLE BOULDERS and 7 BALLS.
- **Harness hooks** (kept): `__M.fire(power,dx,dz)` fires a shot without a mouse, `__M.probe()`
  returns ball/vel/state/cracker hp. This is what found problems 6, 9 and 10.

### Still weak (honest — the next round starts here)
1. **Blast doors now re-phase on hole load** (`d.t0 = gT`, the cycle is measured from load) so
   every door starts wide open — verified on hole 21, the drive now runs end to end. But the
   doors are still only timing obstacles; nothing else uses the new per-hole clock.
2. **Holes 19-21 have never been played by a human.** The physics is verified by probe, but the
   pars, the shard placement and the camera framing are unjudged.
3. **The mag rail has no collider of its own** — it only works where I remembered to build a
   guideway slab under it (hole 20's first attempt flung the ball into the void). A rail should
   either lay its own track or refuse to be built over a gap.
4. **The debris chips are darker now** but still small and square: at the smash camera distance
   they read as confetti rather than rock. Bigger, fewer, more spin.
5. **Cracker boulders are dark against the turf** — the key light only frames the course, so a
   rock in the middle of a lane is a navy blob. A per-rock fill or an emissive rim would fix it.
6. **Still no travel-speed feedback** (open since R21/R22 #3/#7). The rail is the first thing in
   the game that goes fast and it still has no streaks.
7. **The turf is still the flattest surface in the game** (open since R22 #4).
8. **The inert 18-pip row and HUD duplication** (open since R21 #7) — now 21 pips, same problem.
9. **Gust fan pods still have no colliders** (open since R18).
10. **No daily seed / adaptive difficulty** — "one more try" is still carried only by localStorage.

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
