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
**R8** content: 4 new contracts (12 total / 36 stars), sheep flocks, oncoming lorries, jump
kickers with a real air state, ramp readability, bounce light + softer grade, 12-card menu.

## Round 9 - focus: FUN AND DEPTH

### The 10 worst problems found by playing it
1. **850 m of empty road.** Between hazards there was literally nothing to do: no rhythm, no
   reason to steer precisely, no feedback. This was the single biggest reason the game felt
   like a tech demo after minute one.
2. **Trees were stacks of axis-aligned cubes.** A hedgerow tree next to the road filled a third
   of the frame with a black cardboard box (seen in the R8 mid-game shot).
3. **The chase camera sat inside canopies**, so the worst view of the game was also the most common.
4. **No skill test.** Driving fast only ever cost you bales; there was nothing to aim at and
   nothing to master, so the drive had no depth.
5. **Rewards were a single abstract number.** No rank, no per-run goals beyond the bale quota,
   no reason to replay a contract you had already beaten.
6. **Night was unreadable**: the headlight pool was a dim smudge, the road verge went black and
   you could not see where the lane ended.
7. **No tyre feedback**: no screech when the load slides, no visual sense of speed.
8. **The result card never mentioned half of what you did** (gates, streaks, near misses).
9. **Speed had no presentation** - 20 km/h and 55 km/h looked identical apart from the dial.
10. **Gates/checkpoints did not exist**, so the clock was a flat countdown with no way to earn
    time back - a failed run had no "I was 4 seconds short" hook.

### What changed
- **CHECKPOINT GATES (new system, the big one).** Six lit wooden arches spread along the route,
  each with an off-centre pair of glowing gold pylons marking a **perfect line**. Drive through
  for `+120` and `+2.5 s`; hit the pylons dead centre for `+320 x streak` and `+5 s`. Consecutive
  perfect gates build a **streak multiplier** (up to x2.25) shown in the HUD; missing a gate
  resets it. The lateral offset of the target grows gate by gate, so the last gates are the real
  test - that is the difficulty curve the campaign was missing. Juice: pulsing light bar, straw
  spark burst off both posts, whoosh + chime, camera nudge, hit-stop on a perfect, floating
  `+points +seconds PERFECT LINE`. HUD shows `GATES 1/6 x3 LINE`.
- **Trees rebuilt as low-poly canopies.** Round and poplar trees are now clumps of flat-shaded
  icosahedron blobs (dark underneath, bright on top) instead of four stacked cubes. Pines keep
  their cones. This is the biggest single visual upgrade the game has had.
- **Canopy dissolve.** Any foliage the chase camera is about to sit inside is scaled to zero
  (throttled instance-matrix rewrite over the canopy + pine InstancedMeshes), so a hedgerow can
  never fill the screen with a black box again.
- **Ranks.** The result card now grades the run `S / A / B / C` next to the stars; 3 stars is
  also reachable with an all-perfect gate run even if you drop bales.
- **Result card reports gates**: `Checkpoint gates 4/6 (3 perfect, best x3)` plus a `Gate bonus`
  row, so the new mechanic is visible in the rewards.
- **Night readability**: headlight spotlights roughly doubled (intensity 95 -> 190, range 46 -> 58,
  wider cone) and the road verge is darkened 40% instead of 60% at night, so the lane edges read.
- **Juice**: edge-masked speed-line overlay that fades in above ~30 km/h; a looping resonant
  tyre-screech layer whose gain follows load slip and the handbrake; gate chimes/whooshes.
- **Start toast** now always names the gate mechanic, the start-screen one-liner and the first
  tip are about gates; `__hr.gates()` debug hook added.
- Verified: 60 fps in headless, zero console errors on every contract tested, win card, fail
  card, night contract and a full autopilot run.

### Still weak (start the next round here)
- **Still one route.** The 12 contracts share the same 850 m; only the contents and the gates
  differ. A second track (or a reverse run from the barn back to the yard) is still the biggest gap.
- **The flat "perfect line" paint patch on the dirt never renders** - it is occluded by something
  in the transparent pass (a flat plane at any height under ~1 m disappears; the vertical pylons
  do render). The pylons carry the signal, but the painted target should be fixed or deleted.
- **Night sky is still muddy**: a brown/tan wash over the top of the frame and daylight-bright
  distant hills against a black foreground. Probably the grade pass split-tone plus the far hill
  rings not being darkened. Night is playable but the least attractive contract set.
- **No new mode.** Still one delivery per contract. A gauntlet / endless-delivery mode with
  escalating hazards (and the gates re-armed each lap) would give the "one more try" hook.
- **Trucks are dumb**: they always swerve the same way and never meet each other.
- **Air physics is per-ramp only** - bumps still just clamp `car.hop`.
- **Sound has never been heard by a human**; the new screech and gate cues are untested by ear.
- **Perf is only verified in headless** (~60 fps there): 10k grass instances, the composer and
  the new per-frame canopy cull loop are unmeasured on real hardware.
- **Sheep penalty is still flat** (-250, no recovery) and cattle still vanish in ~3 s.
