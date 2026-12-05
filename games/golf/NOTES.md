# golf — NOTES

## Iteration 20 (R17 — ART DIRECTION: THE SKY, THE GROUND AND THE PALETTE)

This round was one question asked of every frame: **what is the biggest thing in it, and should it
be?** The answer for sixteen rounds was "the grey ground", and behind it "a dark blob in the
corner". Both are fixed. The Earth was being lit from behind and had been since R12.

### The 10 worst problems at the start of this round
1. **The Earth was lit from the wrong side.** `_eSun` used `+_eF2` — the camera's FORWARD vector —
   so the sun was always *away* from the player. Every frame showed the night hemisphere with a
   lit rim: the brief's "big pastel Earth" had been rendering as a dark disc since R12.
2. **The Earth was also mis-placed.** `unproject()` reads `camera.matrixWorld`, which only refreshes
   inside `render()`, so the planet was aimed from LAST frame's camera and landed half off the top
   of the screen and half behind the top-left HUD panel.
3. **The regolith was smoke, not rock.** Every layer was built from big soft radial gradients; at
   frame scale they average into grey cloud, and the mid-distance ones had bright outer stops that
   turned the far plain into water ripples.
4. **The boulders were black paper scraps.** `0x4a4754` with `envMapIntensity 0.12` on a bright
   plain, flattened to 0.62 in y, scattered from 58 m — i.e. inside the play area.
5. **Every cast shadow was a black hole.** A 3.9 sun against 0.30 of sky fill made prop shadows
   near-black; on the mint fairway a floating dome's shadow read as a hole punched in the green.
6. **The turf was a saturated golf-simulator green** — the one surface in the frame that was not
   pastel, and it fought the cream ball and the gold shards for attention.
7. **The power dial was the second brightest object on screen**: a 2.4 m additive gold fan of ticks
   under the ball, competing with the aim line for the one thing the player is looking at.
8. **The dial/aim/flag all read at the same value**, so the frame had no hierarchy while aiming.
9. **The horizon band was veiled** by a 46 m-tall haze cylinder, which cut the planet in half and
   washed the sky/ground seam.
10. **No object in the sky competed with the course** — no depth cue behind the lane at all.

### What changed
- **EARTH: lit, placed and framed properly.**
  - sun now `-1.0*forward - 0.30*right + 0.17*up`: a fat gibbous lit over the player's shoulder,
    one soft dark limb for shape. Night limb gets an earthshine floor (`+vec3(.09,.14,.26)`), so
    the planet is a pastel marble from every angle, never a black disc.
  - `anchorEarthSky` rebuilt on the camera's own basis (`getWorldDirection` refreshes the matrix) —
    the NDC aim is now exact instead of one frame stale.
  - placed at NDC (-0.27, 0.75): fully above the lunar horizon, clear of the HUD panel, the
    SCORECARD chip and the RUSH clock. Atmosphere limb brightened, halo 3x.
- **REGOLITH REBUILT AS GRAIN.** New crater map: every crater drawn with tight gradient stops (a
  rim STEP, not a fade), 5200 hard little pits, 42 k dust speckle, tonal patches cut to 0.055.
  A THIRD texture sample at 14x the base scale, rotated, faded in only within 48 m, keeps the near
  ground gritty instead of marble. Falloff tightened (full dark by 62 m, violet by 120 m) so the
  sides of the frame are depth, not wallpaper. `crater2` lost its bright rims and dropped to 0.26;
  maria to 0.30; normalScale up to 0.55 with a finer bump repeat.
- **BOULDERS ARE ROCKS AGAIN**: taller silhouettes (y 0.95 not 0.62), lit material, moved out to
  86-206 m so they sit on the skyline instead of littering the play area.
- **SHADOWS HALVED** (`key.shadow.intensity = 0.55`) plus sky fill 0.30 -> 0.46 and a warmer/
  cooler split: form and direction survive, the black ellipses on the green are gone.
- **TURF IS PASTEL**: `#6ed2a5` -> `#81d4ae`, mow bands from 0.16 to 0.11 alpha, clover speckle
  added. The course is now the quiet field the props sit on.
- **POWER DIAL IS A GAUGE**: 2.4 m -> 1.42 m, thinner band, alpha cut ~45 %. The aim line is now
  unambiguously the brightest thing while you are lining up a shot.

### Verified
Zero console errors on the menu, `?hole1/4/9`, `?aim` drag-putt, `?sink`, `?rush`, `?levels`,
`?win`. Camera basis, crater shader and dial changes all render clean at 1280x720.

### Still weak (honest — the next round starts here)
1. **The menu Earth still reads dimmer than the in-play one.** The sun vector is provably identical
   (`__dbg().esun`), so this is size/limb-phase, not lighting — but it is the first thing a player
   sees and it should be as good as the in-play planet. Try a dedicated menu sun + slightly larger
   scale on the title shot.
2. **Composition is still fixed, not authored.** ~40 % of every frame is dark plain on both sides
   of the lane. A per-hole authored camera yaw/pitch (or a fit that includes the course bounds) is
   the only real fix; the vignette hides it, it does not use it.
3. **The haze cylinder is still 46 m tall** and still veils the bottom of the planet. Shortening
   it to hug the true horizon would let the Earth sit a little lower and read bigger.
4. **The fairway props (planet-domes, gold shards, bunker) all sit at similar values**, so hole 1
   still needs a second to parse. One accent colour per gameplay element is wanted.
5. **Off-course scenery is still disconnected** — the antenna mast and the pod-on-a-disc float with
   no relationship to the platform.
6. **No mini-map / hole overview** beyond the 0.85 s pull; a two-platform hole takes a stroke to
   understand.
7. **`MOON PTS 0` is dead weight** during a hole; it should tick off the projected score live.
8. **The gear-unlock modal still dims the sink celebration** almost to black.
9. **Floating text is still DOM**, so it can land over HUD panels on a deep camera.
10. **Difficulty is still unmeasured.** Pars and the difficulty bars have never been validated by a
    full playthrough of all 15 holes.

## Iteration 19 (R16 — BUGS, CAMERA AND THE FIRST TEN SECONDS)
Camera rewritten around one rule: the focus never leaves the course (`clampFocus()` in every
branch, `falling` parks on `lastShot`, `rolling` reuses the aim framing). Losing the ball became an
event (flash + shake + hit-stop, then a 0.5 s recovery beam). The ball's additive bubble became a
hard dark contour. The regolith stopped tiling (second rotated sample) and got a radial light pool.
The onboarding caption flips above/below the ball. The preview names its own ending.

## Iteration 18 (R15 — FULL PLAYTHROUGH POLISH)
Camera rewritten: `framingDist` became an analytic fit of ball + flag (+ tall centrepiece) with two
margins, cap 8 -> 16 m; `laneYaw` multiplier 1.55 -> ~1.10; power readout docked bottom-left; gear
toast moved off the result cards; level select 5 x 3 with difficulty bars; regolith calmed.

## Iteration 17 (R14 — MOON POINTS, HOT STREAK, RANKS)
Points per finished hole + shard bonus + clean-hole bonus, HOT STREAK multiplier, 5 ranks in
localStorage, reactive sound, modals as title + scrolling body + sticky footer, lathe-cut gems,
tapered ribbon trail, LAST-PUTT warning.

## History (earlier rounds, summarised)
- **R12** — art direction / lighting pass: exposure down, bloom highlight-only, grade deepened, two
  procedural mountain rings, power-law craters, Earth 1.7x, arc-length aim beads, frosted-glass HUD.
- **R11** — camera around the ball, pin chevron, world relit from night to daylight.
- **R10** — full playthrough polish: ghost comet, aim contrast, end-card loop closed, scorecard.
- **R09** — camera, hazard legibility, rush depth: authored pitch, lane angle, real rift geometry.
- **R08** — new content: SHARD RUSH, jet vent, rogue pod drifter, rifts, holes 10-12.
- **R07** — art direction: grade pass, faceted crystals, light masts, crater relief, mow bands.
- **R06** — controls and the first ten seconds: honest REACHES readout, camera ceilings.
- **R05** — compact HUD, bloom retune, contact disc, shards as a -1 mulligan, gear perks.
- **R04** — collectible goal, unlocks, six ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio,
  particles, lighting rig + bloom, hit-stop / fov punch / squash, IBL, recessed cup, confetti.
