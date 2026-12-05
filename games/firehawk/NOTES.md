# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank -> chain blazes for a combo -> beat your bonus objectives.

## Structure
11 missions + an ENDLESS mode (level-select cards with stars, best score, 3 stars +
localStorage, `#all` unlocks, the endless card is always open) + a **WATCH AUTOPILOT** demo
(button on the menu, or `#bot` in the URL; any key hands the stick back to the player).
Start -> level select -> play -> win/lose panel with rank. ESC pause, R restart, M mute.

## Rounds 1-4 (summary)
- **R1** flight model + chase camera rewritten; fires rebuilt; rooftop collision; water jet +
  reticle; balance pass; street furniture; HUD at 10 Hz.
- **R2** art direction: nested flame sheets, camera kept the horizon, cool dusk palette,
  real asphalt/facade/roof/pavement textures, instanced parked traffic, richer HUD panels.
- **R3** killed the black-frame bloom bug (8-bit composer target), one shared window layout for
  albedo + emissive, real outskirts, silhouette variety, tactical minimap, and the CONTENT:
  burning cars, civilian winch rescues, exploding gas cylinders, fire spread, hull damage,
  3 new missions and ENDLESS Night Siege.
- **R4** water jet rebuilt (normal-blended body + fresnel + foam + bending hose), flames
  de-additived so they stop being white cones, dousing slowed to 2.5-6 s per blaze, results
  screen with rank/stars/stat table, bonus objectives, marker de-stacking, FIRE SURGES.

## Round 5 (this round) — focus: full playthrough polish
### How I tested it (new tooling)
I could only fly it properly once the game had an **autopilot** (`autoPilot()` writes into the
same `keys` object a human uses). It is now a real feature (menu button + `#bot`), and
`window.__firehawk.st()` exposes position, fps, draw calls and the whole HUD state. Every
screenshot below came from an actual autoplayed run, not a static pose.

### The 10 worst problems found by playing it
1. **MISSION 1 WAS OVER IN 26 SECONDS.** The autopilot finished 3 fires with 118 s of a 140 s
   clock still running. The whole campaign was a formality: 3-9 fires against 140-210 s.
2. **The camera regularly threw the helicopter off screen** — bottom edge, half cut off, or
   parked behind the water bar / the minimap. The reframe was computed on the camera *target*
   while the render used the lagging camera, so the correction never landed.
3. **Blazes were traffic cones.** ~3 m of orange on a 14 m roof, with a perfectly smooth cone
   silhouette, so they read as props and you could not judge how bad a fire was.
4. **The water tank was not a resource.** 10/s drain against 9/s regen = permanently full.
   No tank decisions, no reason to burst.
5. **Steam after a douse was a single white balloon** hanging over the roof (one 8 m particle).
6. **While dousing you could not see the fire** — the heli sat between the camera and the blaze.
7. **Every tower was the same cold navy slab.** The facade tints were all white and the fill
   light was blue, so the skyline was one flat colour.
8. **The sun was a hard white golf ball** (`pow(sd,30)` = a 6-degree disc with no halo).
9. **Stars ignored the city.** You could burn two buildings down and still get 3 stars for
   speed; the S rank was free.
10. **HUD collisions**: the hint bar and the SOPRING meter were stacked on the same pixels
    (bottom 78/74 px), and nothing told the player the autopilot had taken over.

### What I changed
- **Balance pass over the whole campaign**: fires 3->5, 4->6, 5->7 ... 9->11 and the clocks cut
  from 140-210 s to 110-190 s, with `grow` raised across the board so a neglected blaze really
  does come down. Mission 1 now runs ~60-90 s for a human. Early-finish bonus 40%->26%.
- **Stars now need the city as well as the clock**: 3 stars needs 30% of the clock AND no
  buildings lost; losing one caps you at 2, losing two caps you at 1.
- **Camera reframe rewritten** (`heliNdc()`): the shot is checked against the camera we actually
  render from, and up to five passes walk the look point onto the helicopter and restore a 40 m
  standoff until it is inside a safe box that keeps it clear of the top HUD and the bottom bars.
  Working view also climbs (+4.5 m) and swings further round (+6.5 m) so the blaze under the
  belly stays in shot.
- **Fires**: 25% bigger geometry, scales raised (min size no longer collapses to a nub), and the
  flame vertex shader now displaces the tube with two travelling waves so the outline licks and
  folds instead of drawing a cone. The dark smoke shell was cut to 0.34 so it stops mottling.
- **Water economy**: 13/s drain, 6.2/s refill (x mission regen). One tank is now about two
  blazes; the pause between blazes is a decision.
- **Steam** is 54 small fast puffs instead of one big one.
- **Facades** get a per-building warm HSL tint, so towers vary from sand to brick to slate.
- **Sun**: small bright core + wide halo instead of a hard disc.
- **Autopilot** (feature + test harness), HUD chip "AUTOPILOT — press any key to take over",
  hint bar moved off the SOPRING meter.

### Still weak (start the next round here)
- **Difficulty is still only measured with the autopilot**, which is a perfect pilot. A human on
  mission 6-8 has never been played. The grow rates are a guess again.
- **No music.** Still beds and stingers only; the tension drone is the only dynamic element.
- **The flame is still a cone at close range** — the wobble helps a lot at 20-80 m, but from
  10 m you can still see a tube. It wants crossed billboard cards.
- **Street level is dead**: no moving traffic, civilians only on roofs, wrecks are static.
- **Rain is still cosmetic + a tank nerf** (no visibility loss, no drag, no wet sheen).
- **Pop-ups still land in the middle of the screen** in pairs and can sit on the objective.
- **Endless mode** is only verified to wave 2; the wave ramp is guesswork.
- **No camera occlusion handling** for setbacks/crowns at low altitude (it rises above roofs,
  but a setback can still clip the lens).
- The **start screen** is still three paragraphs of text over a dark orbit; it wants a live
  attract shot of a real blaze instead.
