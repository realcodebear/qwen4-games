# golf — NOTES

## Iteration 32 (R28 — NEW CONTENT: two new systems + four new holes)

Brief: add real content; everything old keeps working. Played it with 20+ frames (menu, hole 1 tee
and a real drag putt, holes 9/13/21, all four new holes, a scripted jump probe on hole 23, the
level grid at 25 holes, a sweep of holes 0/5/9/13/17/19/24 for errors).

### The 10 worst problems at the start of this round
1. **No new content since R23.** 21 holes, every mechanic already shipped; a round felt like a
   re-run of the same twelve ideas.
2. **Every hazard pushes in a FIXED direction** (vent, gust, rail, door). Nothing curves a line,
   so the optimal shot is always a straight one.
3. **Nothing in the air is a target.** Jumps are blind: the arc beads tell you where to land but
   there is nothing to hit on the way.
4. **Hole 23 (first draft) was unsolvable**: a ramp + a boost pad fired the ball 10-20 m into
   space every time. Found by probing `__M.probe()` six times per shot, not by looking.
5. **A boost that only guarantees a minimum speed does nothing to a fast ball** — the first gate
   implementation (`add = max(0, power - cur)`) was invisible at 0.8 power.
6. **A wall in the middle of a ramp** (my far-end wall on hole 23) bounced a 9 m/s ball backwards
   and 3 m into the air. The collider list is not cosmetic.
7. **Level select broke at 25 holes**: 7x3 tiles is exactly 21, so holes 22-25 sat under the
   scroll fade looking like a rendering fault.
8. **New hazards bloomed into white blobs** at the play camera (ring emissive 1.15 + additive
   membrane + halo): LESSONS says keep emissive ~1.0 and it still took two passes.
9. **The map legend and minimap knew nothing about the new systems** — a hazard the map cannot
   draw is a hazard the player cannot plan.
10. **Nothing in the UI mentioned the new mechanics** (menu chip still said WINDMILLS/LOOPS/RAILS).

### What changed
- **SPIN DECK (new hazard).** `spinDisc(x,y,z,r,spin)` — a bolted turntable with a rotating
  spoke rotor, hub, three direction arrows and a swirl wash. Grounded balls inside it get a
  TANGENTIAL throw (`spin*3.1*(0.35+0.65k)`) plus a small inward pull, capped at 13 m/s so it can
  never become a centrifuge. The rotor speeds up while the ball is on it. It is the first hazard
  that makes a straight shot the WRONG shot.
- **SOLAR GATE (new mechanic).** `boostGate(x,y,z,yaw,r,power)` — a ring of light with fins, flow
  arrows and a membrane. Crossing its plane ADDS its power on top of the arrival speed (cap
  16.5), with a flash, a chime that rises per hit, sparks, fov kick and shake; in SHARD RUSH it
  pays 150 pts. The cooldown lives on the BALL (`b.gateCd`), never on the gate, so an aim-preview
  pass cannot eat the real shot's boost — and the preview runs the same code, so the dotted arc
  already bends through a gate.
- **FOUR NEW HOLES (course is now 25 holes, par 103):**
  - **22 SPIN CYCLONE** (par 4) — two counter-rotating decks across the lane; the middle is the
    worst place to be.
  - **23 SOLAR GATES** (par 4) — teaches the ring: two ground gates feed speed into a ramp, and a
    third gate hangs IN THE AIR over a crevasse. A 0.55-power putt threads it and sinks.
  - **24 TWIN CYCLONES** (par 5) — big opposing decks, a rift, a boulder, a pod, a gate and a
    launch pad to a side green.
  - **25 THE LAST ORBIT** (par 6) — door, twin decks, a gust lane, a ramp with a gate over the
    rift, a lift, a boulder, a pod: the whole toolkit.
- **The map learns the new systems (9).** Minimap glyphs for both (a swirl arrow ring, a bar
  across the lane), legend entries, and two new aim-path briefings ("◎ SOLAR GATE — IT THROWS YOU
  ON", "◉ SPIN DECK — IT WILL CURL YOUR LINE").
- **Level select fits 25 holes (7).** Tiles compacted (padding, type scale, 1-line tips) so four
  rows of seven sit above the gear strip.
- **Tuned (8).** Gate ring 1.15→0.85 emissive, membrane 0.15→0.09, halo 3.6r→2.9r at 0.11; deck
  hub 1.15→0.8, wash 0.18→0.11, rim 1.2→0.9. The menu chip now reads SPIN DECKS · SOLAR GATES.

### Still weak (honest — the next round starts here)
1. **Gate physics is still not tuned as a system.** A gate-fed ball clears a 17 m lane easily, so
   holes 23/25 needed a raised FAR WALL (h 1.5) as a catch. That wall hides the pin at a low
   camera pitch and reads as a purple slab. The right fix is a shorter ramp + a lower gate power,
   and a real long-jump hole built around measured ranges, not around a catch wall.
2. **Spin decks have no ceiling on how much they help.** Riding one is usually faster than
   avoiding one, so they are a shortcut rather than a hazard. Needs a "the swirl costs you the
   line" case (e.g. a deck in front of the cup).
3. **Nobody has played a full 25-hole round.** Every sink test still uses scripted `__M.fire`.
4. **The 25-40 % empty regolith framing problem is unchanged** (R27 item 1) and holes 22-25 inherit
   it; the new decks fill the middle of the lane but not the near wedge.
5. **The floating greens / upper platforms are still appliances** (R27 item 2) — hole 24's side
   green is the same box with a lid.
6. **The Earth is still a pale washed ball** (R27 item 3).
7. **No third mode.** SHARD RUSH is the only alternative; a hoops/skill-shot mode was scoped and
   cut for time — the gate system is most of the machinery for it.
8. **Gate and deck are not yet used by any of the first 21 holes**, so a player who unlocks
   lazily may never see them before hole 22.
9. **No daily seed, no modifiers, no fail state beyond the stroke cap** (unchanged from R27).
10. **Scorecard and end panels are still plain tables** (R27 item 10).

## Iteration 31 (R27 — art direction: value, materials, ground, effects)
The plain stopped being a mottled lavender sheet (the dark maria/annulus ovals are gone; relief now
comes from geometry), the value ladder was fixed (turf #4fb98d, regolith 0xc3bfd6, boulders
0x5f5b78), bunkers became bowls with a berm, dust became soft gaussian billboards instead of hard
white boxes, the sink became a 6.6 m hero shot with a confetti fountain out of the cup, the
hole-intro toast became a goal line, pylons became lamps, the skyline got three aerial-perspective
bands and the menu footer became legible. Its honest list (empty framing, appliance greens, washed
Earth, flat mid-ground, no new content, plain tables) is what R28 attacked — content only.

## Iteration 30 (R26 — bugs, controls, camera, game feel)
Fixed the near-black paper-scrap rocks, anchored the Earth out from under the menu scrim, made
SELECT HOLE 7x3, made every modal close every other one, added speed streaks driven by real ball
speed, gave the bunkers a berm, shrank the turn ring.

## Iteration 29 (R25 — full playthrough polish)
Daylight pass on regolith/boulders/hull, hemi fill, fog and exposure; a full 21-row scorecard in
two columns; a pin-following camera ceiling; stretched trail beads and roll dust; BEST/MEDAL chips;
grey locked gear.

## Iteration 28 (R24 — light, HUD, camera, juice, scorecard)
Exposure/fill lift, a full scorecard, menu chips 11 → 7.

## Iteration 27 (R23 — new content)
MAG RAILS, CRACKER BOULDERS, holes 19-21 (SHATTER POINT, MAG RAIL, SMASH AND RUN), the 7th ball
QUASAR CORE, map glyphs and legend entries.

## History (earlier rounds, summarised)
- **R22** — art direction: mid-ground band, pylons are lamps, messages docked left.
- **R21** — ball livery, turn ring, cup beacon. **R20** — regolith void, sink celebration, one
  modal at a time. **R19** — live hole map, hazard briefing, visible gust lanes.
- **R18** — crumble bridges, holes 16-18. **R17** — Earth relit, regolith rebuilt, power gauge.
- **R16** — bugs, camera, first ten seconds. **R15** — analytic framing, lane yaw, level select.
- **R14** — moon points, hot streak, ranks, reactive sound. **R12** — lighting/art pass.
- **R11** — camera around the ball, world relit. **R10** — ghost comet, end-card loop, scorecard.
- **R09** — camera, hazard legibility, rush depth, rift geometry.
- **R08** — SHARD RUSH mode, jet vent, rogue pod drifter, rifts, holes 10-12.
- **R07** — grade pass, faceted crystals, light masts. **R06** — controls, first ten seconds.
- **R05** — compact HUD, contact disc, shards as a mulligan, gear perks.
- **R04** — collectible goal, unlocks, ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio,
  particles, bloom, hit-stop, IBL, confetti.
