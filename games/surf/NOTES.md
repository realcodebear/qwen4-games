# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden RINGS,
thread RIBBON GATES, ride DOLPHINS out of the trough, skim hazards for CLOSE CALLS that fill
FEVER, ride SET WAVE windows for x2, fight out of RIP CURRENTS and grab the rare PEARL.
**13 beaches + an endless Score Attack**, 1-3 stars, boards + wetsuits unlock, PRO mode,
localStorage saves. `?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts,
`?auto` autoplays, `?win` opens results, `?bail` forces a wipeout (shot.mjs only passes a
query string — the fragment never arrives).

## Rounds 1-16 (condensed)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead
  Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2-R6** art direction (ripple normals, form shading, low side sun, procedural sand); camera
  re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; CLOSE CALLS + FEVER;
  wave rebuilt so the camera is never inside it; palette + light rebuild; LOW BOARD CAM; night foam.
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
- **R15** wipeout cam re-rig, splash rescale, pop column moved off the rider, aerial cam
  tightened, hazards lightened, HUD hidden behind the verdict, one number format, win titles.
- **R16 THE CAMERA WAS THE GAME.** Flew twelve camera variants before touching the file. New base
  rig `{side 2.6, h 4.6, dist 9.5, ahead 24, lookX -8.5, fov 60}` looks DOWN THE LINE, so the
  wave finally reads as a wall peeling away. Lens height is the face meter; carve banks the
  horizon 0.115 rad; aerial rig sits above the rider; air tightened to ~1.5 s; wipeout arcs the
  body out of the water with a foam ring; mist and droplets rescaled; lipShadow 0.80 -> 0.46;
  chroma 0.004 -> 0.0016.

## Round 17 (this round) — ART DIRECTION: NOTHING MAY LOOK FLAT
Focus was purely visual quality. Nine shots taken (menu, first seconds, carve, aerial, wipeout,
beach-visible frames) and read like a reviewer.

### The 10 worst problems at the start of the round
1. **The wave face was matte teal plastic.** A 240-exponent specular spike is invisible at this
   scale, so the biggest surface on screen had no highlight, no glitter and no liquid read.
2. **The bottom-left third was dead navy.** The channel/open water was deliberately mixed toward
   `uDeep*0.55`, so a third of every frame was flat dark blue with faint scratches.
3. **Chromatic aberration painted magenta+yellow confetti** over every sun speck on the water.
4. **The collectibles were popcorn.** The scallop fan had vertex colours built into it that the
   material threw away (no `vertexColors`), so it rendered as a pale yellow blob; from the chase
   cam you only ever saw its back.
5. **The surfer had no visible arms** — 5.5 cm of skin capsule against a red torso — and a black
   ball for a head because the hair cap covered the whole sphere.
6. **Clouds were hard stickers**: opaque lumps with a crisp silhouette on a flat sky.
7. **Rocks were grey concrete** (`0x7d8794` + emissive), and the islets on the horizon were flat
   brown lumps of dirt.
8. **Score pops were grey rounded rectangles** — they read as debug tooltips over the sea.
9. **The trick degree readout was white on white water** — invisible exactly when needed.
10. **The menu was an opaque cream slab** covering the only thing that sells the game.

### What I changed
- **OCEAN, RE-LIT.** Ripple-normal strength up (2.6/1.6 -> 4.2/3.2), and a three-lobe specular
  (300/44/8 exponent) gives the face a broad **sun road** plus two octaves of animated sparkle.
  Sub-surface band through the lip strengthened. The face is liquid now, not vinyl.
- **OFFSHORE SWELL rebuilt.** The old thin `sin` scratch lines are gone. Two long swell bands now
  lift and crest with a value shift, whitecaps sit on the crest line, and the deep-water darkening
  was halved (`uDeep*0.55 -> 0.80`, near-field `0.50 -> 0.74`). The dead half of the frame has
  moving water in it.
- **SHALLOW CHANNEL.** The water between wave and beach is now a lit lagoon over pale sand with
  rolling whitewater lines, and the shore break is a wider double foam line.
- **CHROMA SET TO ZERO** for good — no split is worth confetti on every glitter speck.
- **COLLECTIBLES ARE GOLD RINGS** (torus + bright inlay + four pearls, `vertexColors`, emissive
  gold, metalness 0.55) that spin on Z. They bloom, they read at 4 px, they say "pick me up".
- **RIDER.** Arms 30 % thicker with rash-guard sleeves and bigger hands so the balance pose reads
  from behind; hair is now a swept cap with a tail (skin visible); warmer skin tone.
- **CLOUDS** get a fresnel that melts the silhouette into the sky, a warm sun-side rim and surface
  noise — no more stickers.
- **ROCKS** are wet dark basalt, vertex-coloured (near-black at the waterline, bleached on top),
  no emissive; islets and shore rocks are dark rock with a green crown.
- **POPS** are gold with a hard dark stroke and a warm glow (no boxes); the wipeout pop is red.
- **TRICK READOUT** carries the same stroke, so the degree count survives a white crest.
- **MENU** is narrower and translucent — the beach and the swell are visible behind it.

### Verified with shot.mjs (zero console errors on every run)
Menu, first seconds, pump + carve, aerial, a beach-visible frame, the `?bail` wipeout path.

### Still weak — start the next round here (be honest)
- **The lip curl is still soft.** The crest is a white smear; there is no hard overhanging
  silhouette against the sky, which is what a breaking wave actually looks like. Vertex curl
  amount and the `crestBand`/`lipEdge` foam widths are the knobs.
- **The right half of the frame is a large smooth cyan gradient** whenever you ride mid-face. The
  near-field detail (`det2`) dies past 80 m; the mid-field needs one more structure band.
- **The channel lagoon edit is aimed at x -12..-40**, which the camera only sees on the big-beach
  frames. It is correct but rarely on screen — the offshore half is what actually needed work.
- **No sun in frame and no lens glare.** SUN_DIR is up and behind-left, so the glitter path has no
  source the eye can see. Moving the sun into the frame (backlit lip) is the biggest remaining
  look win and the riskiest (it can wash the face out).
- **The beach is still a fairly flat yellow band** at distance; the wet-sand gradient only reads
  up close and there is no vegetation line where the sand stops.
- **The arms read as T-pose stubs** at chase-cam distance — they need an elbow and a pose that
  changes with the carve, not just thickness.
- **60 fps is still assumed, not measured.** The ocean fragment shader grew this round (two extra
  noise octaves, a broader specular); profile it before adding anything else to it.
- **The score is still too easy to inflate** (x3-x5 combo inside 4 s); targets have never been
  re-tuned against the real flow rate.
- **No daily / streak mode**; PRO mode is still only a multiplier + a star.
