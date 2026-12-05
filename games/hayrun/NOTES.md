# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** campaign: contracts (quota + clock + load), score/combo, stars + best score in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge, landmarks.
**R5** fixed the runaway score / invisible stars bug, rebuilt the night contract and the river,
pulled the camera back, re-textured bales/road/grass, wooden toast pill, menu fixes.
**R6** golden bales, camera re-framed, lit-tinted grass, distance score, new delivery crane camera,
fail-card time, clocks loosened, start swoop, load feedback.
**R7** art direction: lit grass, higher-contrast lighting, contact shadows, de-neonised ground,
wider tree palette, 3-depth horizon, unified HUD panel, soft night beam (no more headlight blob).

## Round 8 - focus: NEW CONTENT

### The 10 worst problems found by playing it
1. **One route for 8 contracts** (unchanged since R4) - every contract was the same drive with
   different weather, so there was nothing new to learn after minute 3.
2. **Nothing ever moved in the world.** Every hazard was a static decal or a static prop; the only
   moving things were the windmill blades and the cows' heads.
3. **No risk/reward mechanic** - driving fast only ever cost you bales; there was no reason to
   take a risk at all.
4. **Shadow sides of the trees were near-black navy.** A hedgerow next to the road filled a third
   of the frame with a black hole (seen in every daylight shot).
5. **The grade pass crushed the darks** (`(c-0.5)*1.10+0.5`) so anything unlit went to black.
6. **The menu grid was built for 8 cards**; a 12-contract campaign would have overflowed the panel.
7. **The jump/kicker idea had no vehicle**: no air state existed at all (`car.hop` was clamped to
   0.9 m by the suspension), so "bigger stunts" was impossible.
8. **The old ramp-less kickers read as flat pallets** lying on the dirt - invisible as an obstacle.
9. **Fleeing cattle/sheep vanished in 1.5 s**, so the one piece of animal animation was never seen.
10. **Debug tooling could not place the rig next to a hazard**, so the new content was almost
    impossible to test (`w2` needed hand-picked coordinates and put the rig off-road).

### What changed (all of it additive - every old contract still works)
- **Four new contracts (9-12)** on the same farm, each adding one new idea:
  9 `Sheep on the Lane` (dusk, a flock on the road), 10 `The Big Jump` (kickers),
  11 `Market Day Traffic` (haze, oncoming lorries), 12 `Midnight Nightmare` (night storm,
  everything at once). 12 contracts / 36 stars, `#all` still unlocks them all.
- **Sheep flocks** (new entity): 3-5 woolly sheep graze across the carriageway, bob their heads,
  bolt off the road with dust puffs when the rig or the horn gets near, and topple onto their side
  if you hit one: **-250, combo reset, hit-stop, wool burst**. Honk (H) clears the herd.
- **Oncoming lorries** (new enemy): a mustard tipper with a hay load drives down the lane at
  10-12 m/s, swerves round the rig instead of driving through the trailer, kicks up exhaust and
  warns `ONCOMING TRAFFIC!`. Pass close without touching it for **+200 NEAR MISS**. It recycles
  up the road so traffic keeps coming, and a head-on hit is a hard crash.
- **Jump kickers** (new mechanic): a real **air state** (`car.airT/airV/airTime`) replaces the
  suspension clamp while airborne - nose-up pitch, a wobble on the way up, a ballistic arc,
  dust ring + hit-stop + bale jolt on landing, and a **BIG AIR bonus** scaled by hang time.
  At speed the hay slides in the air, so the kickers are a real gamble.
- **Ramp readability**: yellow chevrons up the slope, black/yellow hazard lip, side flags and
  lit boards, so a kicker reads from 40 m and at night.
- **Lighting**: a warm `bounce` directional from below (per-contract intensity, dimmed at night),
  a brighter/warmer hemisphere ground colour, a softer cool split tone and an S-curve that no
  longer crushes the blacks. Hedgerows and tree canopies keep their colour on the shadow side.
- **Menu** rebuilt for 12 contracts: compact cards, smaller title/keys/button, 3 tidy rows that
  still fit 720 px. Tips gained the three new mechanics; a start toast names whatever is new in
  the contract you picked.
- **Debug**: `__hr.near(x,z,back)` drops the rig on the road a given distance behind any point,
  and `__hr.hazs()` now reports sheep / trucks / ramps, which is how all of this was tested.

### Still weak (start the next round here)
- **Still one route.** The 12 contracts share the same 740 m of road; only the contents differ.
  A second track (or a reverse run from the barn back to the yard) is the biggest remaining gap.
- **No new mode.** Everything is still "one delivery per contract". A gauntlet / endless-delivery
  mode with escalating hazards would give the "one more try" hook a second engine.
- **Sheep have no penalty feedback loop**: -250 is flat and there is no way to recover it.
- **Trucks are dumb**: they always swerve the same way and never meet each other; two-way traffic
  or a slow tractor you have to overtake would read better.
- **Air physics is per-ramp only** - the bumps still just clamp `car.hop`, so the jumps and the
  humps feel like two different games.
- **Trees are still boxes** (R7 note, untouched): four stacked cubes per canopy.
- **Contact shadows are still guesswork quads**, and perf is still unverified outside headless
  (220 individual particle meshes, 10k grass instances, the composer).
- Sound has never been heard by a human; the new horn/blip cues are untested by ear.
