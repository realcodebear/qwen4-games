# Neon Drift - iteration notes

## Round 18 - focus: NEW CONTENT (two new enemies, three new sectors, a new verb)

### Older rounds, condensed
* **R5-R9** - nine rounds on the hero car (angular 12-point wedge). Engine
  trails, 3-point light rig, sector palettes, badges, combo, shield/overdrive
  pickups, phase walls, ramps, head-on traffic, drones, the lane threat strip,
  touch controls, near-miss chains, an FPS guard.
* **R10** - rebuilt the car, deleted ~20 box parts, rear wing, FOV kick fix.
* **R12** - art direction: killed the hot-pink env horizon, raised the chase
  camera, two-tone deck, tail light bar, wet-asphalt road.
* **R13** - the sweeper, the tractor beam, the interceptor (state machine,
  slipstream, pursuit rail), guard rails, two new sectors.
* **R14** - pacing, NITRO PADS, CHECKPOINTS, reactive music, tamer bloom.
* **R15** - the hazard "giant chevrons" bug, tail pinch, wreck camera, pause exit.
* **R16** - car readability, camera height, lane-dash payload, filled first 10 s.
* **R17** - the sun, the horizon (ridge valley + two city bands), the car's
  hover pods and value structure, HUD plates, pops off the skyline.

### The 10 worst problems at the start of R18

1. **THE NEW SECTORS WOULD HAVE BEEN EMPTY.** The rhythm (nitro every 6th
   beat, pickup every 7th, orbs every 4th, weave every 3rd) claims five beats
   in six, so the sector `mix` was only ever consulted twice a dozen. A whole
   sector built around a new enemy could run 30 s without one. Verified:
   12 s of autopilot in "Sentry Line" produced **zero** turrets.
2. **THE BANNER AND THE POPS WERE PRINTED ON TOP OF EACH OTHER.** `#banner` at
   27 %, `#pops` at 31 % - every "COMBO x4" landed inside "NEW THREAT /
   BARRIER GATE", over the sun. Unreadable in three separate screenshots.
3. **A HAZARD YOU CANNOT SEE IS NOT CONTENT.** The first mine was a 1.2 m red
   speck at 90 m, lost in the cyan orb smear and the bloom.
4. **THE MINE GAVE NO LANE INFORMATION** before it armed, so it was an
   unmarked ball of nothing until the lock.
5. **THE MINE WAS UNDODGEABLE.** It homed all the way in, so it always knew
   where you were; the test bot died to it every single run.
6. **THE SENTRY WAS A WIREFRAME DIAMOND IN THE SKY.** At y = 4.7 with only a
   wireframe cage it read as nothing, and the top of it left the frame.
7. **BOOST WAS ONLY A SPEED TOOL.** Nothing in the game could be answered with
   the resource you accumulate every second.
8. **THE SPEEDOMETER LIED** (`G.speed * 3.1`, open since R16).
9. **THE THREAT STRIP HAD NO DISTANCE** (open since R17) - it said WHICH lane
   but never how far, so it was a legend, not a warning.
10. **NO VERB FOR "IT IS 10 METRES AWAY AND IN MY LANE".** Every hazard so far
    was answered by steering or jumping; there was no third answer.

### What changed - NEW CONTENT

**SEEKER MINE (`mines`, sector 14 "Minefield").** A spiked naval-mine hull
built in code: dark icosahedron shell, six axis spikes, a wire cage, two
counter-rotating rings, a hot eye and halo. Built at 1.8x with a 4.6 m ground
decal so it reads at 90 m (problem 3). It holds its lane, then at 64 m it
arms - lock sound, a blazing light column and a ground reticle - and homes
onto your lane. It **commits in the last 20 m** (problem 5) so a late swerve
is the answer. Boost **shatters** it from 12 m for +180 and a combo step
(problems 7, 10); otherwise it is a contact detonation that eats a shield.
New `mine` sound (crack + dropping body), `mineBlast()` shards + double ring.

**PLASMA SENTRY (`turret`, sector 15 "Sentry Line").** A hovering turret:
dark husk + solid belly cone, wire cage, two prongs, a barrel, a ring, and a
light column down to the tarmac (problem 6, lowered to y = 3.35). It charges
for ~1 s - a white ball swells in the barrel, a reticle appears in the lane it
locked - then fires a **plasma lance**: a new entity type with a white core,
an additive shell, a 4 m tail cone and a particle trail, closing at 30 m/s
plus your speed and dropping out of the sky as it arrives. Dodge by lane
change (or a late jump). New `zap` sound, `boltBurst()` splinters.
Turrets are never placed alone: a barrier drops 20 m past them.

**THREE NEW SECTORS**, each with its own palette:
* **14 MINEFIELD** (4000 m, 44 orbs) - cold steel blue, red hunt lights.
* **15 SENTRY LINE** (4600 m, 50 orbs) - ultraviolet and bone white.
* **16 ZERO HOUR** (7200 m, 66 orbs, rival) - the finale: mines + turrets +
  sweeper + phase + drone + ramp + head-on + an interceptor that never leaves.
Mines and turrets also joined ENDLESS and TIME ATTACK. Star count is now 51.

**THE FEATURED-THREAT SYSTEM (problem 1).** Every sector names its idea in
`FEAT`, and `spawnPattern` reserves every 5th beat for it. Minefield and
Sentry Line now actually contain mines and turrets within the first seconds
(verified: 5 mine/turret/bolt entities alive inside 14 s of autopilot, and a
run ended by "CUT DOWN BY A SEEKER MINE").

### What changed - fixes

* **Banner moved to 13.5 %** (problem 2): it now sits in the empty band under
  the threat strip and the pops keep the sky to themselves.
* **Speedometer 3.1 -> 4.4** (problem 8): 190-205 km/h where it used to say
  130 for the same tarmac.
* **Threat strip range bars** (problem 9): each lane slot fills left-to-right
  as its nearest hazard closes (`--f`, 115 m range), so the strip is now a
  radar. Bolts paint it too; turrets deliberately do not (only their lance
  is a threat).

### Verified
Zero console errors on: the menu and the 17-cell grid, launch, Minefield and
Sentry Line with autopilot, a forced mine spawn at 1.8x scale, a forced turret
spawn, Zero Hour, the pause card, the death panel and the win panel.

### Still weak - start here next round

* **THE CAR IS STILL THE WEAKEST THING ON SCREEN.** It has pods and value
  breaks but from the chase camera it is still a dark loaf with two cyan bars.
  This has now survived four rounds of notes.
* **THE ORB RIBBONS DROWN THE HAZARDS.** Five lanes of cyan bloom at the
  horizon; a red mine next to them disappears. Orbs need less halo, or a
  darker core, so hazards pop.
* **THE SENTRY HAS NO GROUND PRESENCE.** No scorch decal where its lance lands,
  and its lock reticle is small. It also only exists in two sectors.
* **NO SECTOR-SPECIFIC REWARD.** The three badges are the same everywhere;
  nothing rewards "cleared a minefield" or "shattered 10 mines with boost".
* **THE ROAD STILL REFLECTS NOTHING** (open since R17) and the off-road grid
  still ends abruptly at the guard rail.
* **CHECKPOINTS STILL HAVE NO STAKES** (open since R14).
* **The new palettes are untested at 4K/aspect ratios** and Zero Hour was never
  played end to end (7.2 km is longer than the test window).
* **The threat-strip range bar is subtle** - it works but is easy to miss.
