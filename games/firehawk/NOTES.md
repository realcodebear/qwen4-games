
## Round 20 (this round) — focus: FULL PLAYTHROUGH POLISH (start -> win/lose -> restart)

### The 10 problems I saw, all from my own screenshots
1. **Flat SALMON ELLIPSES painted on the rooftops.** The scorch decal (emissive orange circle,
   up to 1.75 intensity) and the ground glow (a 24 m additive orange ellipse at 0.88 alpha)
   stacked into hard-edged pink discs. Confirmed by hiding `f.patch`/`f.glow` and re-shooting:
   the frame went from amateurish to genuinely moody. This was the worst thing in the game.
2. **Every fire threw a pale GREY FOG CONE** at the skyline. The plume card wrote mid-grey
   straight into a linear buffer (no gamma), so 0.40 came out as 50% grey; the profile was
   also too smooth, so it read as a searchlight beam, not soot.
3. **The water jet was a solid white TRAFFIC CONE** under the belly — a rocket plume, not
   water. Sheet alpha 0.80 + additive core 0.22 + 35 fat additive droplets a frame all
   saturated to white in a 1 m column.
4. **The objective strip was a wall of grey slabs.** On missions 12-17 it grew to six 40 px
   rows covering a third of the left side of the screen.
5. **Overdrive was invisible.** An 8 s power spike had a faint vignette and a small bar; I
   could not tell from a screenshot whether it was running.
6. **The mission-select livery bar sat exactly on the fold** — only its heading was on screen.
7. **The wet-patch splash rim was a hard neon cyan circle** on the roof: a decal bug.
8. **A GREY BALL hung in the sky** (title screen, and one over a street in mission 17). R19
   "fixed" the sun disc; hiding the Points pools proved it was a 5.6 m SMOKE PUFF.
9. **No end-to-end verification existed**: I had never watched win -> NEXT MISSION, the
   time-out fail panel, or RETRY in one session.
10. **The night missions had no value structure** — once 1-3 were fixed the same city read as
    a dark, dramatic skyline, which proved the palettes were fine and the ASSETS were the bug.

### What I changed
- **Fire ground read rebuilt**: scorch is now a near-black burn mark (emissive 0.06-0.40),
  the glow is a 5-13 m dim warm pool at 0.20-0.44 alpha. The pink discs are gone.
- **Plume card rewritten**: colour ramp 0.010 -> 0.042 -> 0.105 (real soot values for a linear
  buffer), noise tearing 1.15 -> 1.95 and a tighter falloff, so the column tears instead of
  reading as a smooth cone.
- **THE GOLF BALL IS FINALLY DEAD** (round 4 of trying). Hiding the Points pools proved the
  ball on the title screen was a SMOKE PUFF, not the sun: `smoke.smax` was 5.6 m, so any puff
  that rose clear of the plume became a 5.6 m grey sphere over the skyline. Cap is now 3.0 m,
  the fade power is 0.8 -> 1.35 and the soot colour 0.175 -> 0.130. The sky sun disc was also
  deleted outright (a hard smoothstep disc always reads as a flat ball); the sun is now purely
  a soft warm gradient.
- **Water jet re-tuned to droplet-led**: sheet clamp 0.46 -> 0.30 and alpha 0.80 -> 0.40,
  core 0.22 -> 0.07, mist fan 0.70 -> 0.30, fat droplets 8 -> 4 and thinner/dimmer, mid drops
  5 -> 3. It is now a translucent blue cascade; the FIRE OUT moment reads cleanly.
- **Objective strip capped at FOUR live chips**, most urgent first (chem > drone > car fires >
  rescue), with a `+N` overflow pill. The static mechanic list became ONE small line of text
  under the goal (`#mechTxt`) instead of a row of chips.
- **OVERDRIVE banner**: a big pulsing cyan `OVERDRIVE 6.8s` countdown at the top of the HUD,
  stronger vignette. You can now see the push running from any screenshot.
- **Wet patch**: the bright rim is now a glint (rim 0.55 -> 0.20 of alpha), body is the read.
- **Sun**: disc 1.12 -> 0.92, halo 0.34/0.26 -> 0.22/0.18 — no more white blob at the edge.
- **Mission select fits 720p**: tighter cards (144 px, 6 px gaps), smaller h2/sub; the title,
  all 21 cards AND the full 4-livery bar are on one screen now.
- **Test hooks** added to `window.__firehawk` (`od/odGo/win/lose/drone/jetParts`) so a headless
  driver can force the states it could not reach before.

### Verified this round (screenshots, not guesses)
Title -> select -> mission 1 -> hover -> spray -> FIRE OUT (+150 popup) -> overdrive banner ->
CITY SAVED panel (3 stars, A rank, bonus rows) -> RETRY restarts a fresh mission; the time-out
MISSION FAILED panel with RETRY/MENU; mission 5 (blue hour), 12 (ember storm), 16/17 (night,
drones) all load clean. **Zero console errors on every run. 60 fps measured in mission 12.**

### Still weak (start the next round here)
- **The city is still a cardboard maquette.** Big flat tan rooftop planes, one shared window
  grid stretched over every facade, and huge empty ground between blocks. This is now the
  single biggest gap between this and a polished game: rooftops need parapets + instanced
  clutter (AC units, tanks, vents) and the ground needs street detail near the play area.
- **The drone is still the weakest enemy read.** It is a small dark shape that overlaps the
  heli at 28 m; the promised edge ARROW was never built and the body is still dark metal.
- **The chem plant is STILL a 2.7 m prop** — fourth round in a row.
- **The burning tower shell can still look like an orange box** on a short building.
- **Missions 2-20 have never been flown by a human**; only hooks and the autopilot clear maps.
- No music, no heat shimmer, liveries are colour swaps, the lose screen hides the city.
- The water jet is better but still a cone at long range; it wants a proper ballistic arc.
