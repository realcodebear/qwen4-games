# golf — NOTES

## Iteration 14 (R10 — FULL PLAYTHROUGH POLISH)

Focus this round: start screen -> play -> win/lose -> restart, zero console errors, 60 fps,
every rough edge fixed.

### The 10 worst problems when I started this round
1. **The onboarding ghost dot rendered as a small BLACK HOLE on the fairway.** A 22 px white dot
   with `box-shadow: 0 0 0 3px rgba(6,8,26,.85)` over pale mint turf. The single most
   bug-looking thing in the game, and it also sat exactly on the ball for a third of every cycle.
2. **The regolith was near-black purple.** Two thirds of every frame was dark mush; the brief asks
   for "soft pastel sci-fi ... cratered grey moon surface" and the game read as a night scene.
3. **The Earth — the signature landmark — was a dull dark disc** (near-black on the title screen).
   The sun direction was baked once at `loadHole` in world space, so orbiting rotated the planet
   into night.
4. **The dotted aim line was invisible.** Soft white radial-gradient beads on pale mint turf:
   a faint smear. The brief explicitly asks for a dotted aim line.
5. **The shot preview's landing marker was a white cloud.** Two white rings at 0.95/0.6 opacity
   plus bloom = fuzzy fog sitting on the green.
6. **The round-complete card only offered PLAY AGAIN.** No way back to the menu or level select
   without a page reload; SELECT HOLE was hidden in rush mode too.
7. **The scorecard TOTAL row summed the par of played holes only** — "TOTAL PAR 2" on a fresh
   round (carried over unfixed from R09), and it contradicted the end-card subtitle.
8. **Hole 12's rift was a fuzzy pink blob.** Four additive pink planes (glow, mist, vapour x8)
   stacked over a 1.5 m gap; the black throat that is the entire point never read.
9. **The level-select modal was translucent** — "MOON MINI GOLF" ghosted through every hole tile —
   and locked tiles at `opacity:.42 + grayscale(.6)` were unreadable, so the screen that sells
   "12 holes of game" showed eleven empty boxes.
10. **The camera sat at an 11.2 m cap** so the hole filled only ~40% of the frame width and the
    ball was ~15 px: the thing you have to line up was too small to line up.

### What changed
- **GHOST REBUILT.** The dot is now a cyan comet (bright core, light halo, trailing streak,
  arrowhead) that travels from 34 px behind the ball out to 132 px and fades at both ends — it
  never covers the ball again. The label is a light pill with dark text and a longer leader.
- **REGOLITH LIT LIKE DAYLIGHT.** Base texture `#4c4959 -> #6a6779`, material color
  `0x6b6880 -> 0xa8a4bb`, `envMapIntensity 0.10 -> 0.42`. Craters now read, the void still reads
  as space, and the whole frame is a pastel lunar landscape instead of a dark room. This is the
  single biggest visual change of the round.
- **EARTH ALWAYS LIT.** `anchorEarthSky()` now re-solves the sun uniform from the LIVE camera
  basis every frame (fat gibbous, lit upper-left), and the ocean/continent albedo was raised.
  It can no longer go dark no matter where you look.
- **AIM LINE READS.** Bead texture is now a hard core + thin dark ring + soft glow (contrast on
  light turf AND on black regolith), 0.62 -> 0.72 m, arc-length step 0.72 -> 0.52 m, colour stays
  saturated instead of lerping to white.
- **LANDING MARKER** is two thin rings in the power colour (0.8/0.45 opacity) with a dark outline
  ring under them — under the bloom threshold, no more fog.
- **END CARD LOOP CLOSED.** Added MAIN MENU; SELECT HOLE now shows in rush mode; round-complete
  says REPLAY ROUND / PLAY AGAIN depending on how many holes were played; the subtitle reads
  "VS PAR n" so it cannot be confused with the course par in the table.
- **SCORECARD PAR FIXED.** The par column is the course par (43), labelled "TOTAL 12 HOLES"; the
  score cell shows an em dash until something is actually scored.
- **RIFT READS.** Added a dead-black mouth quad above the pit, cut the additive pink stack to a
  third, and cooled the shaft walls. The crevasse is now a black gap with a pink lip.
- **LEVEL SELECT FITS AND TEASES.** 4x3 grid (one row shorter than 3x4), tips fill the locked
  tiles, locked opacity .72/grayscale .25, gear row compacted, card scrolls if needed. Everything
  — grid, gear, footer, BACK — now fits 1280x720 with no clipping.
- **CAMERA ZOOMED IN.** Distance cap 11.2 -> 9.9 m: the hole fills ~55% of the frame, the ball is
  ~35% larger, and no hole crops.

### Verified
Zero console errors on `#all`, `#hole1..12`, `?rush`, `?aim`, `?aim&go`, `#levels`, `#win`, and
the normal TEE OFF path. 60 fps reported by `__dbg()` in every run. Sink -> next hole -> pips ->
round total all tick correctly.

### Still weak (honest — the next round starts here)
1. **The camera still crops the near edge of the platform** once the ball is past the middle of
   the hole (worse in the aim view than in travel). It is "correct" per the ball+pin-only fit
   rule, but it looks like the world ends. I widened travel (dolly 1.04 -> 1.16, cap 12.4) which
   helped there; the real fix is to feed the platform bounds into `framingDist` at a low weight
   so the fit is "ball + pin + a kerb of course" instead of two points.
2. **The lower-left third of the frame is still emptier than the rest.** Better than R09 (the
   regolith now has relief and rocks) but the composition is still top-heavy.
3. **Pars for holes 6-12 are still unvalidated guesses.** No automated "can this hole be made in
   par" trace has ever been run; with the closer camera the early holes may now be too generous
   (one putt swept all three shards on hole 1 in testing).
4. **The ghost dot can travel off the platform into the void** when the pin is behind the camera
   direction, leaving a glowing dot hanging in space.
5. **Every hole is still a single-level corridor.** No multi-level or multi-island hole.
6. **Hole 12's rift is legible but not dramatic**: at the play camera it is a ~90x35 px dark
   rectangle. It needs either a bigger gap or a ramp that visibly launches over it.
7. **No impact decals / shock rings on the ground.** Wall hits have sparks + dust + shake +
   hit-stop, but nothing marks the turf.
8. **Sound does not react to the score** (no rising pitch on a shard sweep, no sting on a record).
9. **Rush still cannot be started from a selected hole**, and the level-select grid does not show
   the rush best or rank.
10. **The HUD's pin-distance bar under the chips reads as a generic progress bar** and is full-ish
    at long range; it needs a label or a pin glyph at its right end.

## History (earlier rounds, summarised)

### Iteration 13 (R09) — camera, hazard legibility, rush depth
Camera rebuild (authored pitch honoured, lane angle x1.55), Earth anchored in screen space, the
rift became real geometry, vents became ground wind, rush clock economy + ranks + a top-5 board.

### Iteration 12 (R08) — new content
SHARD RUSH mode; JET VENT, ROGUE POD drifter and RIFT obstacles; holes 10-12 (par 43); moving-solid
collision; two-digit `#holeN`.

### Iteration 11 (R07) — art direction
Grade pass (chromatic aberration, S-curve, grain, vignette); shards as faceted crystals; arc-length
aim beads; light masts; regolith crater relief; mow bands.

### Iteration 10 (R06) — controls and the first ten seconds
Honest REACHES readout, camera distance/pitch ceilings, contrasty aim beads, ball Fresnel rim.

### Iteration 9 (R05) — full playthrough polish
Compact HUD, bloom retune, regolith fog, camera floor, ball contact disc, shards became a -1
stroke mulligan, gear perks, round totals, adaptive quality.

### Iteration 8 (R04) — collectible goal + unlockable gear
Moon shards placed by platform search, pickup FX and persistence, sweep celebration, six ball
skins, basalt horizon rocks, sink beam.

### Iterations 7 and earlier (R01-R03) — first build
Frost, bounce pad, gravity well, sweeper, wormholes; nine holes; level select with stars/locks;
moon theme, windmill/loop/mover, audio and particles; lighting rig + bloom, analytic camera fit,
real shot preview; hit-stop / fov punch / squash; IBL, pastel turf, recessed cup, confetti.
