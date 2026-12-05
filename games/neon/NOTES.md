# Neon Drift - iteration notes

## Round 6 - bugs, controls, camera and game feel

Focus was "it must feel responsive and satisfying in the first 10 seconds".
Two whole systems were rewritten (the car's shading rig and the engine
trails). Old rounds compressed at the bottom.

### The 10 worst problems found (from 14 screenshots)

1. **The engine trails had never rendered once.** The ribbon faded everything
   in front of `CAM_Z - 5.9`, but points are emitted at z=+2.5 and drift
   TOWARD the lens, so 100% of the ribbon was cut away every frame. The single
   most-branded effect in the brief ("light trails behind it") was absent.
2. **Fixing #1 exposed a second bug: the trail tore into a sawtooth.** A
   triangle strip stitches every vertex to the next; the road rises and falls
   while the frozen-Y ribbon did not, so it chopped through the tarmac.
3. **The car was a grey-brown loaf inside a cyan wireframe cage.**
   `EdgesGeometry(hull, 26deg)` put a line on every quad boundary of the loft,
   and metalness 0.62 against a pink/orange env map turned the panels brown.
   Five rounds of light rebalancing had never touched either cause.
4. **The lighting rig was five evenly-bright directional lights plus a bright
   hemisphere.** Every surface came out the same mid-grey, so the car had no
   value structure at all - this is the real reason it read as a blob.
5. **The exhaust cones pointed FORWARD, into the car.** `rotateX(-PI/2)` on a
   cone puts the apex at -z. What you saw under the tail were cone bases seen
   from the inside: two stray cyan triangles floating behind the car.
6. **The camera lagged the car.** Lens damp 9/s against a car that moves 16/s
   meant every lane change was the car sliding under a static lens. The dead
   bottom third of the frame was empty tarmac.
7. **Boost had almost no payload.** Speed streaks only appeared above 66 m/s,
   which the game never reaches without boosting; FOV +16 and cam pull +1.1
   were barely perceptible.
8. **Sector 1 opened at 116 km/h** with nowhere to grow, so the first twenty
   seconds had no sense of acceleration at all.
9. **Orb economy was still broken.** A straight run through sector 1 collected
   0-3 of the 8 the goal asks for; star 2 was unreachable.
10. **The menu panel ran to the bottom of the screen**, so the attract car was
    completely hidden behind it - a hero asset doing nothing.

### What changed

**Trails rewritten (1, 2, 5)**
* `Trail` is no longer a strip. It is an `InstancedMesh` of 20 soft additive
  quads lying on the tarmac, one per history point, each with its own width,
  length, height and fade. No topology to tear. Segments re-project onto
  `surfaceY()` every frame so they follow the rise and fall of the road.
* Points now carry a height *above* the road instead of a world Y.
* Points that drift past the lens are parked off-screen rather than folded
  onto a degenerate vertex.
* Continuous exhaust motes stream back past you (`emit` every 16-50 ms, more
  and faster while boosting), which is what sells the speed.
* Exhaust cones rebuilt pointing backwards and made 2.4x brighter.

**Car and lighting (3, 4)**
* Hull metalness 0.62 -> 0.22, roughness 0.28, base 0x191b46 -> 0x2b2a86,
  emissive raised. Dark panels de-metalled (they were reflecting the orange
  sun and reading as rust).
* Light rig is now a hard 3-point setup: violet key 2.05, cyan rim 1.75,
  magenta kick 0.55, back 0.42, fill 0.16, hemisphere 0.30. Real value
  structure for the first time.
* `EdgesGeometry` deleted. Replaced by four hand-built longitudinal design
  lines (shoulder + deck edge each side) at 0.55 opacity, plus a tight
  back-face rim shell and a dark outer shell so the silhouette has a hard edge.
* Canopy wireframe dome replaced by one windscreen frame line and a lit
  interior glow.
* Tail got a real deck break: a centre spine stepping up out of the deck with
  a cyan top line, and two short vertical fins with magenta edge lights.

**Camera, controls, feel (6, 7, 8)**
* CAM_Z 9.3 -> 10.1, eye 3.05 -> 2.72, look-at dropped 1.55 -> 0.95 and now
  half-locked to the road centre. The car sits higher in frame, the dead
  bottom third is gone, and the road reads earlier.
* Lens lateral damp 9 -> 13 and lane damp 12.5 -> 16.5; camera roll on lane
  change doubled. Lane changes now commit with the car.
* Boost: FOV +16 -> +24 with a faster approach, cam pull 1.1 -> 2.0, speed
  streaks start at 44 m/s and peak at 0.95, hit-stop 0.05 and shake 0.5 on
  engagement, +42 km/h instead of +38.
* Speed curve: `28 + base*20 + prog*15`. Sector 1 opens at ~87 km/h and has
  somewhere to go.

**Loop (9, 10)**
* Every hazard pattern now always leaves a line of 4 orbs in a reachable free
  lane (blocked lanes are computed from what was just placed). Sector 1 is
  clearable.
* Menu panel compacted (padding, cell padding, grid gap) - the attract car
  and its trails are now visible underneath it.

### Verified
Zero console errors in every run. Menu (compact, car visible), launch, lane
change left and right, jump, boost at 158 km/h with streaks and FOV, mid
sector, NEW THREAT banner, crash -> Wiped Out panel with score/dist/best,
retry.

### Still weak - start here next round

* **The car still does not read as a car.** Lighting and the cage are fixed
  and it is much better, but from the chase camera it is still a rounded
  grey-violet lump: the nose is invisible, the spine/fins are too small to
  register, and the canopy is a dark smear. It wants a hard-edged wedge
  silhouette (sharp nose, defined haunches) rather than another loft tweak,
  and probably a real material break: dark body, bright top plane.
* **The trail is a row of soft blobs, not a streak.** It works and it follows
  the road now, but the quads overlap into a beaded ribbon. Next: overlap the
  segments more (seg * 3) with less width, or swap to a single stretched
  quad with a gradient.
* **Nothing was playtested past sector 1 this round.** Traffic, drones and
  phase walls only got a visual check, and the new light rig dims the
  skyline - sectors 7-8 need a look.
* **Hazard readability is still the weak point of the road.** The lane
  tracker and the lane dashes are louder than the barriers. The gate at 190 m
  is a small pink smudge.
* **The ground beside the road is still a dull grey plane** with a faint grid.
* **Sound is unchanged** and is still the thinnest part of the game.
* **No touch controls** and no quality guard for weak GPUs.

---

## Older rounds (compressed)

**Round 5 - full playthrough polish.** Fixed inverted winding in `loft()`
(the root cause of "muddy pink car" for four rounds), rebuilt the hull and the
tail, replaced the barrier gate with a neon energy fence, dimmed the skyline
and the lamp cones, cut the orb halo, replaced the lane carpet with a lane
tracker, softened the crash, pushed sector 1's first hazard from 132 m to
235 m, brightened the HUD.

**Round 4.** Chain/near-miss scoring with a x6 multiplier, flawless-run
bonus, distance milestones every 500 m, sector tags, personal-best tick on
the goal bar.

**Round 3 - new content.** Rival traffic (overtake for bonus), hunter drones
(lock your lane, paint it red, fire), phase walls (deadly magenta / free cyan
shortcut), shield and overdrive pickups, sectors 07 Crossfire and 08
Blackout, and a Time Attack mode (42 s clock, orbs add time).

**Round 2.** Per-sector music moods, level select with stars and unlocks,
four unlockable liveries, `#all` unlock hash.

**Round 1.** Core: 5-lane endless highway, lane/jump/boost, gates + sliding
pods + road voids, energy orbs, bloom + grade post FX, Web Audio synth bass,
slow-motion shard crash, localStorage bests.
