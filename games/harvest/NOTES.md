# Harvest Day - round notes

R1 start screen, fences, collisions, mud, wheat rebuild, grain economy, barn
guidance, minimap, day timer + ranks, driving feel, audio, camera re-tune.
R2 full art pass (ACES + bloom, skies, mountains/clouds/trees/pond/windmill,
glass HUD). R3/R4 campaign: shapes, stars, skins, localStorage, golden sheaves,
chain multiplier, popups, per-level goals and clocks. R5 slim stalks, bigger
plots, neighbour farms + hedgerows. R6 camera rebuilt, tuft v3, steering
authority. R7 material pass, GL-point dust pool, tilled soil texture. R8 crows,
night stage + headlights + fireflies, 16 levels. R9 windrow mounds, real sheaf
models, cut milestones. R10 swath snapped to the pass, open grain tank, auto
drive watchdog, 7-unit headland. R11 cut/swath readability, drill rows, live
medal chips. R12 crop regraded to deep gold, real time-of-day tinting, night
headlight fixed, sky rewritten, overview made an angled drone shot, clouds
rebuilt as cumulus, contact shadows. R13 (same pass as R12 notes) HUD tightened.

## Round 14 (this round) - focus: fun, depth, juice
Reviewed with 20+ screenshots: menu, level start, cutting, turning, off-field,
follow/overview/cinematic, day/sunset/night, the barn approach (before and
after), the win panel, the loss panel, and levels 6 / 9 / 15 / 16.

### The 10 worst problems at the start of the round
1. **Cutting had no visible feedback.** The straw pool was 0.6-unit slivers
   thrown *behind* the machine, where the combine body hides them. From the
   chase camera the header silently deleted wheat - the one effect the player
   watches every second of the game was invisible.
2. **The off-field penalty zone was invisible.** The tilled headland and the
   penalised strip beyond it were the same dirt, so driving on the "path" got
   you a nagging toast and a 3.4/s speed cut. Read as a bug.
3. **The unload moment was broken.** No destination for the grain: the stream
   fell onto a blank red wall in front of the door. `clearSight` shoved the
   camera over the barn roof so you never saw the pipe or the machine.
4. **The goal was trivial.** Level 1 asked for 30% of the plot; you could win
   having cut almost nothing. Cutting the field is the game, so the target had
   to be most of it.
5. **The HUD told the same story four times.** Goal %, tank %, field cut % and
   the big bar behind the goal - six stacked bars, no hierarchy.
6. **The medal chips were unreadable.** "★★ 0:36 spare  ★★☆ 80% cut" - two rows
   of unlabelled stars that read as a rendering bug.
7. **No end-game pressure.** The clock was a plain number; the last ten seconds
   felt identical to the first.
8. **No reason to replay a level you had already beaten.** Best score only, no
   best time, no unlock feedback during play.
9. **The chase camera was too tight.** The combine filled the bottom third and
   you could not see the swath behind you, so you could not plan the next row.
10. **The win panel contradicted itself** - "PERFECT"/3 stars alongside
    "grade B" and "next star: perfect run!", and the stars all appeared at once.

### What changed
- **Cut VFX rebuilt.** Straw is now 1.15-unit slivers flung *out of the header
  sides* (lat 7-19, up 8-17) with grain kernels mixed in, a 2-6 puff chaff
  plume, a 3-puff dust wall behind the machine and a dust puff off each header
  corner. Colours warmed to real straw (0xf3d383 / 0xd9942a) after the first
  pass read as white paper. `cutShake` nearly doubled and its camera gain went
  0.055 -> 0.09, so the machine visibly chews.
- **Off-field fixed.** `DIRT_HALF` (the outer edge of the visible tilled ring)
  is now the boundary, so the whole headland is drivable and the penalty only
  starts on grass, where the ground actually changes colour. Slowdown cut
  3.4 -> 2.2 and the toast throttled to once per 6 s and reworded.
- **Unload rebuilt.** A grain receiving tower (four posts, an open hopper, a
  spout, and a grain heap that grows with deliveries) now stands in front of
  the barn, `POUR_AT` moved into it, the pour spawns 14 kernels along the first
  third of the arc so it reads as a ribbon, dust puffs at the hopper mouth, and
  a dedicated side-on unload camera (28, 16.5, harv.z + 20) that bypasses
  `clearCamera`/`clearSight`. This is no longer the worst-looking moment.
- **Difficulty curve raised.** Fill fractions lifted (L1 0.30 -> 0.42, L2
  0.42 -> 0.50) and every later level re-planned, so the clock and the target
  both scale with a field that actually has to be cut.
- **HUD restructured.** DAYLIGHT and PLOT CUT are now one two-column readout
  with slim bars instead of two more full-width rows; the panel lost a row and
  gained a hierarchy (goal bar, tank bar, duo, hazards, score, chain, medals).
- **Medal chips named.** `★ DELIVER / ★ 0:50 SPARE / ★ 80% CUT`, each turning
  green with a tick the moment its own condition is met.
- **End-game pressure.** Under 10 s the screen edges go hot and pulse
  (`#vig.urgent`) and the clock ticks once per second.
- **Replay hooks.** Per-level **fastest finish** saved in localStorage and
  shown on the win panel ("beat your record by 0:12" / "0:08 to beat") and on
  every level card; stars pop in one at a time with a staggered scale animation;
  3 stars now says PERFECT HARVEST; a newly crossed skin threshold announces
  itself on the panel with a fanfare.
- **Chase camera** pulled back and up (Y 19.4 -> 21.0, D 24.5 -> 26.5) so the
  swath behind the machine is in frame.
- **Win text de-conflicted**: rank is now derived from the stars (D/C/B/A/S)
  and the last line names what is still missing, or tells you to beat your time.
- Bottom hint suppressed once the level is over (it used to read "Last 0 s").

### Still weak (start the next round here)
- **The horizon is still a white haze band.** I tried `fog:false` on the
  mountain ring to get a crisp ridge and it was far worse - they became huge
  brown pyramids - so it is reverted. The ridge needs a real solution: a second
  nearer ridge line, or fog that ramps non-linearly so the peaks stay readable.
- **The chaff blows out at night.** The headlight point light plus bloom 0.72
  turns the plume into a white glare blob. Needs a night-specific straw emissive
  or a bloom threshold that follows the sky.
- **The unload tower is small** and still visually overlaps the barn doorway
  from the follow camera; it wants to be bigger, off to one side, and lit.
- **Crow / locust messaging is still triple** - the HUD row, the toast and the
  bottom hint all say the same thing at once.
- **Straw particles lie on the ground** in a wide fan and stay there; they should
  settle into the swath or fade faster.
- **Neighbour fields still read as flat tan rectangles** from the drone camera;
  the row texture repeats only ~7x over a 200-unit patch.
- **Headless perf 37-60 fps** and it oscillates; the shadow pass over 4096 grain
  heads is the likely cost. Not measured on real hardware.
- **Sound is still unverifiable headless.** The mix has never been heard.
- **Auto drive** was not exercised this round; its watchdog is untested after
  the headland change.
