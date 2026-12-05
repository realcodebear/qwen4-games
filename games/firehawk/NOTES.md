# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank -> chain blazes for a combo -> beat your bonus objectives.

## Structure
13 missions + ENDLESS (Night Siege) + a WATCH AUTOPILOT demo. Level-select cards with stars,
best score, mechanic chips, 3 stars + localStorage, `#all` unlocks. ESC pause, R restart, M mute.

## Rounds 1-9 (summary)
- **R1** flight model + chase camera, fires, rooftop collision, water jet, HUD.
  **R2** dusk art direction, real asphalt/facade/roof textures, instanced traffic.
  **R3** minimap, burning cars, winch rescues, gas cylinders, fire spread, hull damage.
  **R4** water jet rebuilt, results screen, bonus objectives, marker de-stacking, FIRE SURGES.
  **R5** balance + water economy, autopilot as a test harness. **R6** blaze billboards, camera
  reframe. **R7** lighting/fog pass, incandescent fire heart, PLUME card, road tile rewrite.
  **R8** building COLLAPSE (whole tower comes down + rubble field), the WATER TENDER refill
  route, EMBER STORMS, 2 more missions, mission cards with mechanic chips, wider jet.
  **R9** polish round (tension beat on the last building, smoke tuning, HUD cleanup).

## Round 10 (this round) — focus: full playthrough polish
### The 10 worst problems found by playing it
1. **THE GAME WAS UNWINNABLE.** `heat += grow*dt*(1+heat*3.5)` meant a blaze nobody visited
   killed its tower in **23 seconds** (measured: 3 buildings gone in 45 s of idling on mission
   4, and the fire was only 40% "grown"). The comment above the line claimed ~1/grow seconds;
   the acceleration term had been forgotten from that estimate. No player can reach 5-9 blazes
   in half a minute, so every mission was a loss no matter how well it was flown. This was
   almost certainly the reason the game never felt good.
2. **THE CITY WAS ONE FLAT PINK-BROWN FIELD.** Fog near was 105 m, so at cruise altitude the
   whole play area was inside the haze; tarmac and pavement were the same warm hue; and every
   facade in the city was `setHSL(warm, .3-.5, .8-.96)` — one tan mass. Flagged in R7, R8, R9.
3. **GREY RECTANGLES AND WHITE BALLOONS.** The smoke shell/plume shaders let the noise term
   push alpha to 1 at the card border, so every blaze hung a hard-edged grey rectangle off its
   base; and 4-5 m steam puffs at 25 m still clamped to a fully opaque 60 px disc — a white
   balloon parked next to the heli.
4. **THE HINT BOX SAT DEAD CENTRE** (bottom:158px) on top of the reticle and the fire you were
   aiming at, for the first 7 seconds of every mission.
5. **MARKER SPAM.** 9 fires = 9 diamonds clamped to the right edge in a stacked, unreadable
   column; the fire that was actually about to take a tower down had no priority.
6. **THE RESULTS SCREEN WAS RAW TEXT OVER A SKYLINE.** No panel, half the rows unreadable, the
   stars appeared as a static label, and the orbit camera sat 26 m out at 9 m up — inside a
   tower half the time, framing nothing but facade.
7. **ALERTS FIRED DEAD CENTRE** (top:50%) over the fire you were fighting.
8. **WRONG COPY EVERYWHERE.** The start screen said "12 missions" (there are 13 + endless).
9. **NO COLOUR GRADE.** ACES + bloom only: no shadow depth, no highlight separation, no
   vignette, so dusk and night looked the same. Flagged in R7, R8, R9.
10. **THE WIN HAD NO AFTERMATH.** Confetti fired 6 bursts in the first second, around a heli
    the camera was no longer looking at, and the panel opened over a dead frame.

### What I changed
- **BALANCE REBUILT (problem 1).** New `GROW = 0.42` scale and the runaway term cut from
  `1+heat*3.5` to `1+heat*1.6`. A neglected blaze now takes ~120 s (mission 1) to ~70 s
  (mission 13) to bring its tower down. Verified: 50 s of idling on mission 4 now loses
  **0** buildings (was 3), and the autopilot wins mission 1 with 3/3 buildings and 75 s left.
- **ART PASS (problems 2, 9).** Fog pushed from `105/400` to `190/690` so the near and mid
  city keeps its contrast and only the skyline dissolves. Tarmac darkened and cooled
  (`#4d4640` -> `#33302f`, ground tint `0xb8b0a8` -> `0x9c9ea6`) against the pale concrete
  lots, so the street grid finally reads from altitude. Facade albedo lifted from #56-#8a to
  #8d-#ca (real concrete values) and every tower now picks one of nine facade families
  (`TONES`: pale concrete, cool greys, brick, sandstone, blue glass, soot) instead of one tan.
  New **colour-grade ShaderPass** before tone mapping: lift/gamma/gain, warm-highlight /
  cool-shadow split, saturation, vignette.
- **SMOKE FIXED (problem 3).** Hard border fade added to the shell and plume shaders
  (`f *= smoothstep(1.0,0.6,cx)`), the near-camera particle fade widened from 20 m to 34 m,
  and the dousing steam went from 54 puffs/second of 3-4 m white balls to 26/s of small cool
  grey ones.
- **HINT + ALERTS MOVED (problems 4, 7).** The hint is a slim one-line strip above the water
  bar; alerts fire in a strip under the score panel. Neither covers the action any more.
- **MARKERS (problem 5).** Capped to the 3 nearest blazes, with critical blazes (heat > 0.72),
  rescues and the tender always getting through; candidates now sort critical-first.
- **RESULTS SCREEN (problems 6, 10).** Everything sits on a dark glass **card** with a warm rim
  and an entrance animation; stars pop in one at a time (`starsHtml`); the camera climbs to a
  wide three-quarter orbit of the CITY (not the heli) so the after-action shot is the city you
  saved; the win keeps dropping confetti over the heli while the panel is open.
- **COPY (problem 8).** "13 missions + bonus mode".

### Still weak (start the next round here)
- **Difficulty is still only verified with the autopilot on mission 1.** I re-tuned GROW from
  an idle run and one bot win, but missions 2-13 have never been played through end to end
  this round. Missions 3+ (spread) and 12-13 (storms) may now be too EASY, or the spread
  cascade may still be too fast — that needs a real playthrough pass, mission by mission.
- **The buildings are still darker than a sunset should allow.** The facade lift helped, but
  shadow-side towers read as night. The sun direction is fixed at one corner; there is no
  per-face warm bounce and no ambient occlusion, so the city lacks depth between towers.
- **No camera occlusion** for setbacks at low altitude (open since R6) and the heli can still
  be half-clipped by the frame edge at spawn.
- **The water jet is still a smooth translucent cone** with no droplet structure, no impact
  decal and no audible-visual "hit" difference between a roof miss and a dead-centre soak.
- **Smoke still does not collide or billow**; the plume card carries the read, and at night
  the columns are thin.
- **The tender is only a refill** (no hose winch, no crew, nothing to defend) and ember storms
  are still a scripted timer that never reacts to how you are doing.
- **No music**, and the mission hints are still text strips. No heat shimmer over a blaze.
- **No "night report" on the lose screen** — it still lists numbers rather than showing what
  the city looks like afterwards (the new camera helps, the panel does not).
