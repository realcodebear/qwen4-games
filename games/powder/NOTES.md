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

## R11 (this round) — BUGS, CONTROLS, CAMERA AND GAME FEEL

### The 10 worst problems (19 screenshots: menu, select, lvl 1/3/5, carve, air, mid-run)
1. **Giant grey plates hung in the air over both banks in almost every frame.** The R10 "cliff
   ribs" were flat dodecahedron pancakes dropped on `terrH()` with a random tilt and sunk 45 %
   of their own height. On a 45° bank the downhill half of a 14 m slab floats 4 m clear of the
   snow. Three rounds of screenshots had them and nobody named them.
2. **A row of white lozenges floated over the right bank.** Same cause, three props: the
   powder-patch rim mounds (8 m wide, sunk 0.55 m), the wind drifts (7 m wide, sunk 0.95 m) and
   the baked contact-shadow discs (14 m **horizontal** discs offset 5 m down-sun, i.e. half a
   disc in mid-air on a slope).
3. **MOUNTAIN 2 FREEZES THE GAME — permanently, with no error.** `#lvl2` never fires `load`, and
   `DBG.start(1)` never returns (180 s protocol timeout). It is **pre-existing** (reproduced on
   `history/powder_r11`), so a player who unlocks Pine Alley and clicks it gets a dead tab. NOT
   fixed this round — see "still weak", it is the first thing R12 must do.
4. **The title said `POWWDER`.** `<h1>PO<em>W</em>WDER</h1>` — a duplicated W, on the first
   thing anybody sees.
5. **The speedometer read 122 km/h from the first second to the last and never moved again.**
   Drag was a flat fraction of speed under a hard 34 m/s cap, so the terminal speed was ~60 m/s
   and the cap did all the work. TUCK DID NOTHING, charging an ollie was free and carving cost
   nothing. The single biggest game-feel hole in the game.
6. **The start screen was abstract blue shards.** The menu fly-through ran 9 m above the snow
   *inside* the corridor, so every frame was a wall of banked snow with a gate banner punched
   through it, behind a heavy overlay.
7. **RIDE cost three clicks** (RIDE → level select → card) before the first drop, and the card
   grid is the only way in.
8. **The level-idea banner sat on top of the rider** at the bottom of the screen, and it lied:
   "◆ GREEN STRIPS = BOOST" on a mountain with one boost strip.
9. **The gate banner ate a third of the frame** right as you committed to the line. The
   near-lens fade started at 9 m, which is far too late for an 8 m banner under a 60° lens.
10. **Nothing in the first 10 seconds told you what to do** — no banner placement, no speed
    feedback, no reason to press anything except "go".

### What I changed
- **`terrN(x,z)` — a terrain-normal helper — and every non-upright prop is now aligned to it.**
  Cliff ribs are oriented with their up axis on the hillside normal and sunk so exactly
  0.5–1.6 m of granite breaks the surface; the cornice rides the same frame. Powder rim mounds,
  wind drifts and both kinds of contact-shadow disc are aligned and sunk by their own height.
  The floating-geometry problem is gone (verified in 6 fresh shots on mountains 1, 3 and 5).
- **Speed model rewritten (quadratic drag).** `slopeAcc = G·sin(atan(slope))·0.75`, drag
  `= (tuck ? .0038 : .0060)·v²  +  |slide|·v·0.12  (×1.5 while charging, ×.45 on ice)`, cap 42.
  Terminal speed is now real: ~135 km/h tucked and straight, ~112 km/h cruising, ~95 km/h
  through a hard carve, faster on ice, +27 km/h off a boost strip. Every input now has a speed
  consequence you can read on the dash, and the dash bar is scaled 8→42 so it actually moves.
- **Menu camera** is a proper establishing shot: above the piste, 17 m up, looking 72 m down the
  fall line at 58°. You see the valley, the gate line and the forest instead of blue shards.
- **One click to the mountain.** RIDE now drops you straight onto the first mountain you have not
  starred; a second `MOUNTAINS n/12` button opens the level select.
- **Level-idea banner moved** to under the score chips (and to 152 px on avalanche mountains so
  it never collides with the avalanche meter).
- **Gate fade starts at 17 m** (3.5→17 m ramp) so the banner ghosts out before it fills the frame.
- **Title typo fixed.** Zero console errors on mountains 1, 3, 4 and 5.

### Still weak (be honest — R12 starts here)
- **MOUNTAIN 2 (Pine Alley) HARD-FREEZES THE TAB.** Reproduced on the previous round's file, so
  it is old. `#lvl2` never reaches `load`; `DBG.start(1)` never returns. Mountains 1, 3, 4 and 5
  are fine, so it is NOT the snowcats (mountain 5 has them) and not the tree count (mountain 5
  has more). Bisect `buildWorld(1)` — add a `console.time` per section, or comment out half and
  re-run `node shot.mjs "games/powder/index.html#lvl2" 3`. **This is R12's first job.**
- **A few small white shapes still float** on the banks (drifts and rock caps at the far edge of
  the corridor). Much smaller than before but not zero; the fix is to clamp every decorative prop
  to `|x| < halfW + 34` and re-check with a low side-on camera.
- **The camera is still too tight and too centred.** The rider covers the landing zone on a
  kicker; a slight pull-back (dist ~6, h ~2.4) plus a look-at biased down-piste would help.
- **No touch / gamepad support, no settings, no fps counter.** Perf is 60 fps in headless Chrome
  on mountain 1 with ~640 trees + 1400 flakes, but unmeasured on the night/whiteout mountains.
- **Difficulty is still untuned against a human.** The autopilot threads every gate, but nobody
  has finished a 3-star run; the new drag model made runs ~10 % slower, so the per-mountain
  clocks should be re-checked (they were tuned at the old fixed 34 m/s).
- **The rails are still hard to find at speed** and the grind is still mostly a held key.
- **The avalanche mirror is still not dramatic** (carried since R6).
- **No new obstacle type since R8**; the snowcat is the only moving hazard.
