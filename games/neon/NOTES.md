# Neon Drift - iteration notes

## Round 8 - NEW CONTENT: two threats, two sectors, ten colour worlds

Focus: real content. Everything old still runs.

### The 10 worst problems found (from 12 screenshots)

1. **THE BIGGEST BUG IN THE GAME: most hazards were dead content.**
   `spawnPattern` picked a pattern with `let r = Math.random(); for (k of mix)
   if ((r -= 0.34) <= 0) ...`. `r` starts below 1, so **nothing after the third
   entry of a sector mix could ever be chosen**. Drones, traffic, phase walls
   and gauntlets - added in round 3 and never seen since - never spawned at
   all. Sectors 6/7/8 were playing gate/pods/void over and over.
2. **Every sector looked pixel-identical.** One sky, one sun, one fog colour,
   one grid, one bloom. "Blackout" was not dark, "Redline" was not red.
3. **Only 9 hazard types for 10 sectors**, so the difficulty curve was "same
   nine things, slightly faster". No new idea after round 3.
4. **The only vertical content in the game is a 2 m hop.** Nothing in the game
   ever changes the shape of a run.
5. **Uncollected orbs turned into a white bloom blob** when they passed 4 m
   from the lens - a quarter of the screen went white (visible in the old
   Blackout shot, bottom right).
6. **The menu hid its own hero car again** as soon as a row was added, and the
   two mode cells spanned 2 columns so Time Attack sat alone on a 4th row.
7. **Sector 9's sun was a blown-out white disc** - palette bloom + a near-white
   sun top colour.
8. **The camera was still very wide** (carried over from R7, unfixed).
9. **Sound is unchanged** since round 1 and is still the thinnest part.
10. **No touch controls / no quality guard** (carried over).

### What changed

**Pattern picker fixed (1)** - uniform pick over the mix. Every sector now
actually serves its advertised threats; this alone changed Crossfire, Blackout,
Time Attack and Endless overnight.

**Two brand-new threats (3, 4)**
* **LAUNCH RAMP** (`makeRamp`, `pRamp`) - a 3-lane kicker with scrolling cyan
  chevrons, edge rails, light columns and a JUMP hologram, standing in front of
  a chasm that spans the whole road. Hit it and you leave the ground for
  ~1.4 s at 19.5 m/s; a 6-orb arc is placed along the launch parabola; landing
  pays `AIR x N` (90/orb + 140/s of air time). Miss the deck and the road is
  simply not there. This is the first content that changes *how* you drive.
* **HEAD-ON CAR** (`makeOncom`, `pOncom`) - traffic coming the wrong way with a
  16 m headlight glare, a road wash, a red WRONG-WAY holo and an underglow.
  It closes at your speed + 30..46 m/s, so reaction time is ~1.5 s. Overtaking
  pays a `HEAD-ON` chain bonus.

**Two new sectors (3)** - `09 HEAD-ON` (6200 m, 52 orbs) and
`10 SKYBRIDGE` (7400 m, 58 orbs), both weighted toward their new threat
(mix entries duplicated so they show up often), both added to Endless and
Time Attack. Level select is now a clean 4x3 grid of 12.

**Ten colour worlds (2)** - sky, sun, sun halo, horizon band, off-road grid,
fog, road/tower fog, key light, bloom strength and a global grade tint are all
uniform-driven now (`PALS[]` + `applyPalette(i)`, called from `resetRun` and
`pickSel`). Warm Up is magenta/violet, Traffic ice-blue, The Gap burnt orange,
Overdrive violet, Redline toxic green, Singularity hot magenta, Crossfire red,
Blackout almost black with bloom cut to 0.30, Head-On gold-on-navy, Skybridge
violet/cyan, Endless and Time Attack their own. Sectors are now recognisable
at a glance in the level select and in play.

**Orb blow-out fixed (5)** - orbs and pickups shrink to nothing over the last
6.5 m before the lens instead of filling the frame with bloom.

**Menu (6)** - mode cells no longer span 2 columns (no orphan row), title
scaled down, attract camera back to the R7 offset so the car and its trails sit
clear under the panel.

**Sector 9 sun (7)** - gold top / cyan base, bloom 0.48.

### Verified
Zero console errors on: menu, launch, lane change, jump, boost, pause,
sector 1 full HUD, sector 9 and 10 with the autopilot, forced `ramp` and
`oncom` spawns, crash + result panel.

### Still weak - start here next round

* **The ramp has never been screenshotted at speed.** It renders (verified
  close-up) but I have not seen a clean launch, orb arc or `AIR x N` pop in a
  real run - the autopilot dies at 131 m in Skybridge. **Play-test the ramp
  first thing.** It is also the only hazard whose "miss" is instant death with
  no shield-friendly tell; consider making the deck 3 of 5 lanes more obvious
  or letting a shield survive a missed ramp.
* **The head-on car is still small at distance.** The glare helps but at 140 m
  it reads as a smudge. It needs a screen-space warning (edge arrow) or a
  bigger silhouette.
* **The road itself is not palette-driven.** Only sky/fog/grid/bloom are; the
  tarmac and its magenta edge lines stay the same in all twelve sectors, so
  the near field is the least differentiated part of the new colour work.
* **Hazard readability at distance is still the worst thing in the game**
  (R7 item, still open).
* **The camera is still very wide** (R7 item, still open).
* **Speed streaks still unverified.**
* **Sound unchanged since round 1**; no new cues for the ramp, the launch or
  the head-on car beyond reused boost/jump blips.
* **No touch controls, no quality guard.**

---

## Older rounds (compressed)

**Round 7 - art direction.** Trail rebuilt as a real ribbon (was a bead
necklace), exhausts de-coned, car to clearcoated near-black paint, skyline
facades 4x4 -> 8x8 with the nearest tower pushed to 78 m, ridge gradients
inverted, horizon band added, off-road grid given a second lattice + light
runners, HUD/result panels given scanlines and neon edges, score pops became
chamfered plates.

**Round 6 - bugs, controls, camera, game feel.** Engine trails rebuilt (they
had never rendered once), car de-caged and de-metalled, lighting reduced to a
hard 3-point setup, camera committed to the car, boost payload doubled, sector
1 speed curve re-based, orb lines guaranteed reachable, menu compacted.

**Round 5 - full playthrough polish.** Fixed inverted winding in `loft()` (the
root cause of the "muddy pink car" for four rounds), rebuilt hull and tail,
barrier gate -> neon energy fence, dimmed skyline and lamp cones, cut the orb
halo, lane carpet -> lane tracker, softened the crash.

**Round 4.** Chain/near-miss scoring with a x6 multiplier, flawless-run bonus,
distance milestones, sector tags, personal-best tick on the goal bar.

**Round 3 - new content.** Rival traffic, hunter drones, phase walls, shield
and overdrive pickups, sectors 07 Crossfire and 08 Blackout, Time Attack mode.

**Round 2.** Per-sector music moods, level select with stars and unlocks, four
liveries, `#all` unlock hash.

**Round 1.** Core: 5-lane endless highway, lane/jump/boost, gates + sliding
pods + road voids, energy orbs, bloom + grade post FX, Web Audio synth bass,
slow-motion shard crash, localStorage bests.
