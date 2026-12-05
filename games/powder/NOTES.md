# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, **grind the steel rails**, thread the
slalom gates and hit the star target before the timer dies. **12 mountains**, one new idea each,
plus 3 bonus objectives per run.

- Hook in 10 s: one click and you are already at 120 km/h with snow spraying off the board.
- Loop: gate (+250) + ring (+200/+350) + **rail grind (280 pts/s, centred = 1.5x, RAIL OUT bonus)**
  + boost (+120) + powder (+150) + trick score vs countdown; bail = tumble + −4 s; 3 bonus
  objectives (+500…+900, NO BAILS resolved at the flag); 1–3 stars, CLEAN RUN badge, best per
  mountain; `#all`, `#lvlN`, `DBG.start(i)`, `window.tp(z)`, `DBG.grindTest(i)`, `DBG.auto`.
- Controls: ←/→ carve, ↑ tuck, SPACE hold=ollie, air ←/→ spin, ↑/↓ flip, SHIFT grab, R restart,
  Esc/P pause.

## Round history (condensed)
- **R0** first build. **R1** feel rewrite (carve model, chase cam, landing grades, chain, audio).
- **R2** art direction — per-mountain light rig, sky, procedural snow, rebuilt rider, glass HUD.
- **R3** content — 9 mountains, logs, blue ice, air rings, boost strips, avalanche chaser.
- **R4** contrast + depth — hard sun rig, baked snow shading, avalanche mirror, 3 bonus objectives,
  chain pill, procedural music.
- **R5** playthrough polish — framing, gate lines on the terrain, NO BAILS at endRun(), thumbnails.
- **R6** bugs/camera/feel — the shadow camera was never `updateProjectionMatrix()`d (the game had
  almost no shadows); camera rebuilt; air retuned; real pause; end card fixed.
- **R7** art direction — sky repainted, bloom threshold 1.85→5.2, split-tone grade, trees rebuilt,
  chairlift added, fog and far massifs pulled back.
- **R8** new content — the 34 m orange log-pipe rotation bug, the never-visible gate line, 40 px
  snowfall bokeh, gates filling the frame, crash cam inside the obstacle, magenta hurt flash;
  **RAILS** mechanic + 3 new mountains (12 total).
- **R9** — rail balance mini-game (the grind became a skill), piste-map markers for rails/logs/
  snowcats, snowcat hazard, gate juice, comet trail on a chain.
- **R10** — three extra terrain octaves, tighter chase cam, cliff bands, boundary ribbon, level
  lengths ×1.55 with a real clock.
- **R11** — `terrN()` slope-aligned props (killed the giant floating plates), quadratic-drag speed
  model (tuck/carve now matter), one-click RIDE, banner placement, gate fade at 17 m, title typo.

## R12 (this round) — ART DIRECTION + THE MOUNTAIN-2 FREEZE

### The 10 worst problems, from 16 screenshots
1. **MOUNTAIN 2 (Pine Alley) HARD-FROZE THE TAB.** Reproduced: `#lvl2` never fires `load`, and
   `DBG.start(1)` never returns (5 min protocol timeout). Mountains 1, 3, 4, 5, 6, 7 and 8 were
   all fine, and so was a rebuild of mountain 1 — so it was level-2 specific.
2. **A field of pale cream lozenges hovered over both banks in almost every frame.** Not one
   object: the R10 cliff ribs. A 7 m wide dodecahedron plate tangent to a 36° hillside is 2 m
   clear of the snow at both ends, so every rib read as a floating pill. R11 "fixed" it by
   aligning to the slope normal, which fixes the *tilt* but not the *width*.
3. **Row of white paper party hats standing exactly at the vanishing point.** The horizon rule was
   "not within 1.15·d of the fall line", but a 62° vertical lens on 16:9 has a **48° half-field**,
   so a ridge at 49° landed dead centre of the frame.
4. **Every backlit tree was a black paper cut-out.** Needles at HSL lightness .085 under a hot
   exposure; the near tree on the left bank was pure #000.
5. **The whole hillside was one flat blue-grey.** Lit snow (0xf7fbff) and shaded snow (0x84a7db)
   had almost no hue separation, so once the grade ran the mountain had no form at all.
6. **The banks were a smooth wedge with nothing on them.** Eleven rounds of "put a rock on it"
   produced floaters; the terrain itself had no geology.
7. **The camera was too tight and too low.** The rider's helmet covered the landing on every
   kicker and the bottom 40 % of the frame was blank snow.
8. **The title screen was a muddy purple blur.** Menu used the gameplay exposure (dark,
   contrasty) behind a blurred overlay; the fly-through sat low enough that the near bank filled
   two thirds of the frame.
9. **The HUD read as debug output.** Three unlabelled grey pills top-left, a wide flat grey
   capsule across the bottom, and a plain grey piste map.
10. **The end-card buttons and the avalanche mirror were placeholder-grade.** MENU/RETRY were the
    disabled `gray` style, and the mirror was a bare grey rectangle with a hard top edge.

### What I changed
- **THE FREEZE IS FIXED.** Cause found by bisecting live level params through `DBG.LEVELS`: the
  air-ring placement loop. `rn` only advanced on SUCCESS, so every failed attempt re-rolled the
  *same* z band. On Pine Alley that band (147–162 m) sits inside gate 2's 13 m exclusion, and
  gate 2 is dead centre at x=0, so `|x-g.x|<16` blocked the entire ±11 m search width ~77 % of
  the time; with an unlucky seed it simply never terminated. Every failed attempt now steps to
  the next band and the loop has a hard 400-iteration guard. `#lvl2` loads in 6 s.
- **The floating lozenges are gone.** The cliff ribs are now small (1.6–3 m), dark granite and
  sunk 1.5 radii so only a shoulder breaks the surface, with the pale cornice cap deleted
  entirely. The drifts are the same warm white as the snow, flatter, wider and sunk deeper, and
  there are a third fewer of them.
- **Granite is now BAKED INTO THE TERRAIN VERTEX COLOURS.** A slow z-band plus a slope threshold
  decides where the snow slips off the banks; the rock is lit by the same `lit` term as the snow,
  so it follows the hillside exactly, can never float, and costs nothing. This is the first time
  in twelve rounds the banks have had geology.
- **Warm/cool snow.** Lit snow 0xfffdf3 (warm white), shade 0x7a9ed6, hollows 0x27427f, and the
  sky fill dropped .30→.23 while the key went 5.4→6.4 with a 2.6 shadow radius. The mountain now
  has a lit side and a shadow side.
- **Horizon rule rewritten** to `|px| < pz·1.45/1.5` (≈55–56°), which is genuinely outside the
  48° half-field. The vanishing point is open valley now.
- **Trees** lifted out of black into dark blue-green spruce (HSL .425/.44/.15).
- **Camera** pulled back and up (dist 3.35→4.5, h 2.15→2.62). The rider, the line and the
  landing are all in frame at once.
- **Title screen** gets a brighter, more saturated exposure (×1.3 / ×1.18 applied in the loop from
  a stored `LV.expo`/`LV.sat`), a lighter overlay and a real drone establishing pass 30 m up off
  the ridge looking 150 m down the fall line.
- **HUD pass**: bonus stack is a titled glass panel with a gold rule and accent border; the
  control legend is a compact frosted strip with SPACE highlighted in gold; the avalanche mirror
  got scanlines so it reads as a camera feed; MENU/RETRY are now real buttons.

### Still weak (be honest — R13 starts here)
- **The piste surface is still a single material.** The snow texture is 256 px of value noise;
  up close the corduroy tiles visibly and the middle of the piste is a large blank cream sheet.
  The next big art win is a second detail layer (track lines down the fall line, wind scallops,
  a subtle blue shadow gradient toward the banks) and/or a triplanar-ish detail map.
- **The trees are still instanced cones with a snow shelf.** They read fine at 60 m and as
  stacked paper triangles at 15 m. They need a real silhouette (irregular tier offsets, a bent
  top, per-tree hue jitter on the *snow* as well as the needles).
- **The rider is the weakest model in the game** — a red block with a green stripe, no face, no
  poles, no animation beyond a lean. A proper rider (helmet goggle glint, jacket folds, board
  edge visible, carve/squash) is the obvious R13 target.
- **The granite bands are subtle.** They work but at a glance the banks still read as blue
  wedges; the band function needs a second, higher-frequency octave and a snow-lip highlight
  where the rock meets the snow.
- **Only ever verified visually on mountains 1, 2, 5, 7, 8, 9 and 12.** Kicker Park, Blue Ice,
  Log Jam, The Chute, Glade Run and Rail Yard load without errors but their *look* is unreviewed.
- **Difficulty is still untuned against a human** (carried since R11) — the camera change may
  have made landings slightly harder to read; nobody has 3-starred a mountain.
- **No touch/gamepad support, no settings, no fps counter.**
- **The rails are still hard to find at speed** and the avalanche mirror is still not dramatic.
