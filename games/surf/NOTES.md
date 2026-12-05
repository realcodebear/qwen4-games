# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
thread RIBBON GATES, ride DOLPHINS out of the trough, skim hazards for CLOSE CALLS that fill
FEVER, ride SET WAVE windows for x2, fight out of RIP CURRENTS and grab the rare PEARL.
**13 beaches + an endless Score Attack**, 1-3 stars, boards + wetsuits unlock, PRO mode,
localStorage saves. `?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts,
`?auto` autoplays, `?win` opens the results panel, `?bail` forces a wipeout (shot.mjs can only
pass a query string — the fragment never arrives).

## Rounds 1-15 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead Space
  launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2-R6** art direction (ripple normals, form shading, low side sun, procedural sand); camera
  re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; CLOSE CALLS + FEVER; wave
  rebuilt so the camera is never inside it; palette + light rebuild; LOW BOARD CAM; night foam.
- **R7-R10** ocean palette, streaming foam trail, instanced clouds, radial blur; RIBBON GATES,
  DOLPHINS, KELP, TRICK CHAIN; RUN SECTIONS (own multiplier + objective + banner), PRO mode,
  live HUD, content density, results stats.
- **R11-R12** THREE-QUARTER SURF CAM, faceFpAt() camera-height fix, the lip always throws, board
  and rider proportions, spray doubled, wipeout rig; face palette, fog, scallop shells, churn
  foam, wake ribbon, four horizon landmasses, sea-glass HUD.
- **R13** RIP CURRENT + PEARL/PEARL RUSH, THE CHANNEL, beaches 12-13, menu fit to 720 px,
  `?all/?lvl/?play/?auto` debug switches.
- **R14** pop column (reverse-flow stack, 3 tiers), combo fuse bar, JUDGE GRADE S/A/B/C/D +
  coaching line + unlock callout, fail panel that names the gap, rated level grid, rip churn
  rebuilt as camera-facing puffs, rip re-balanced, sound on every structural beat.
- **R15** wipeout cam re-rig (aimed at the rider by name), splash rescaled, pop column moved off
  the rider, aerial cam tightened, hazards lightened, HUD hidden behind the verdict, one number
  format, win titles.

## Round 16 (this round) — THE CAMERA WAS THE GAME
I flew the page with `window.__surf.cam(side,h,dist,ahead,lookX,lookY,fov)` and shot twelve
variants before touching the file. The answer was unambiguous.

### The 10 worst problems in the frames at the start of the round
1. **The wave did not look like a wave.** The rig was yawed HARD across the swell
   (`lookX -14.5`, lens 5.3 m outboard), so a wave that runs parallel to travel was always seen
   edge on: a flat teal sheet over two thirds of the frame with a thin white line for a lip.
   No silhouette, no curl, no speed. Ten rounds of "I can't tell I'm surfing" were this.
2. **The rider was small and lost** — ~70 px in the lower-right quadrant with the beach nowhere.
3. **Carving did not read.** Pressing D changed almost nothing on screen; the horizon never moved.
4. **The aerial put the rider in the top third** against blank sky with the wave out of shot.
5. **Lip mist was a curtain of 40 px white soap bubbles** across the frame whenever you rode high.
6. **Shells were 6 px yellow blobs** in a perfectly straight ramp up the face — a queue of lemons.
7. **Chromatic aberration at 0.004** put a magenta fringe on every small bright object at the
   frame edge; the shells on the right looked outlined in pink.
8. **The upper face was a hole.** `lipShadow` knocked 80 % of the light out of the part of the
   wave nearest the lens: on the big beaches the right half of the frame was near-black teal.
9. **"SECTION CLEAR +1,100" printed twice at once** — banner at the top and pop in the column.
10. **The hazard ticker lived on screen from 90 m out**, so "ROCK 83 M" sat at the bottom of the
    frame for most of the ride and stopped meaning anything. The first frame of a run also flew
    in from wherever the menu camera had been.

### What I changed
- **CAMERA REBUILD — LOOK DOWN THE LINE.** Base rig is now `{side 2.6, h 4.6, dist 9.5,
  ahead 24, lookX -8.5, fov 60}`: behind the board, 2.6 m outboard, looking 24 m up the line.
  The wave now reads as a long wall peeling away to the right with the curl at the top, the
  trough and open ocean on the left and sky above the crest. This is the single biggest change
  to the game in fifteen rounds.
- **THE LENS HEIGHT IS THE FACE METER.** Riding high climbs the rig (+2.3 m) and opens the view
  over the lip onto the beach; dropping into the trough sinks it (-1.7 m) and looks up the face.
  You can now read your line from the framing alone.
- **CARVE BANK.** Camera roll 0.045 -> 0.115 rad and the rig swings 1.1 m outboard / 1.6 m of
  look on a carve: turning now tips the whole horizon.
- **AERIAL RE-RIG.** The lens sits just ABOVE the rider (`py + h*0.55`, was `py - 0.9`) and looks
  slightly down: the trick is centred and the water you are falling back to fills the bottom.
  Air physics also tightened — impulse 19 -> ~14 m/s, gravity 16.2 -> 21.0, so the air is ~1.5 s
  instead of a floaty 2.4 s and the landing actually lands.
- **WIPEOUT BEAT.** The body now ARCS 2.3 m up out of the water once over the first second
  (`G.wipeHop`) and a ring of 26 foam particles explodes outward on the surface. The wipeout is
  the most readable it has ever been: body, flying board, foam ring and the red pop all visible.
- **MIST AND DROPLETS RESCALED.** lipMist 2 x 0.6 m discs -> 4 x 0.11-0.24 m blue-grey haze;
  particle alpha 0.62 -> 0.52. No more soap bubbles on the lens.
- **SHELLS.** 40 % bigger, paler/less metallic, and spawned SCATTERED (a wandering sine through
  the face, jittered z gaps) instead of on a ramp — a drift of shells, not a queue.
- **OCEAN.** lipShadow 0.80 -> 0.46 plus a translucent-jade band on the upper face, and the
  whitewater shed down the face widened and strengthened (0.26 -> 0.40). The near wall now reads
  as moving water instead of a dark hole.
- **HUD NOISE CUT.** Section clear prints once (banner only); hazard telegraph now starts at
  46 m instead of 90 m, so the chip is an instruction rather than a ticker; `startRun` hard-cuts
  the camera into the new rig so frame one of a ride is already framed.
- **Chroma 0.004 -> 0.0016** (magenta fringes gone).

### Verified with shot.mjs (zero console errors on every run)
Menu, the first 3 s of a ride, pump + carve both ways, three camera candidates + high/low face
positions, an aerial and its landing, a wipeout at 0.3 / 1.0 / 1.9 s, beach 5 and beach 11 looks,
the results panel.

### Still weak — start the next round here (be honest)
- **The open half of the frame is still dead.** The left third is flat dark water on every beach
  except the ones with a big lull. Off-peak swell lines, foam patches or birds in that water is
  still the biggest look win left.
- **Rocks still read as grey concrete blocks** with a white ring under them, and one that spawns
  close to the lens pokes into the bottom corner as a big grey slab.
- **The beach is a flat yellow plane** — no wet-sand gradient, no shoreline foam where the wave
  meets it, and the props are evenly scattered. It only became visible because the camera finally
  shows it, so it now matters more.
- **No daily / streak mode**, and PRO mode is still only a multiplier + a star.
- **60 fps is assumed, not measured.** Nothing has profiled the frame; the rip puffs and the
  particle pool are the two things to watch first.
- **The score is still too easy to inflate**: combo x6 by 5 s and 2,000+ points before the first
  trick. Targets and star thresholds have never been re-tuned against the new flow rate.
