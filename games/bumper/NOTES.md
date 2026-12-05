# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 22 — ART DIRECTION PASS (lighting, colour, the sea, the mat)

Briefed as: **nothing may look placeholder, flat or debug-like.** I shot the
menu, twelve opening runs, a `#all` run and the pause screen and read every PNG
like a harsh reviewer.

### The 10 worst problems I saw going in

1. **A pale grey ring floated in the sea around the island in almost every
   frame.** The platform's underside (`under`, `underSkirt`, and the new collar)
   was scaled to `R0 = 13`, the biggest radius any cup uses, while the play
   floor is 9–10.4. On every cup but the largest the base stuck out ~2.6 units
   past the platform as a dead halo. This was the single most
   screenshot-damaging artefact in the game and nobody had caught it.
2. **A second, bigger grey band across the corners of the frame.** Every
   distance term in the sea shader was measured from the world origin and the
   wave detail switched off at `d = 62` — while the camera can see water out to
   ~140 units. The result was a hard circular tonal step painted over the
   corners.
3. **The picture was flat.** Key + hemisphere + rim + kick together filled the
   shadow side of every toy back up to full brightness, so no car ever threw a
   shadow you could see and the whole frame sat in one narrow value band.
4. **All four cars read as white blobs.** The body shell was ivory, the ring
   trim cream, the torso cream and the brim cream — from a camera that looks
   almost straight down that was ~80% of every silhouette, so the team colour
   only survived as a thin rim.
5. **The playmat was the dullest thing in the picture.** Four pastels blended
   at 45% alpha over a white gradient, under a floor material with
   roughness 0.55 + envMapIntensity 0.35, which laid a white sheen over the
   print. It read as a mint haze with a road marking on it.
6. **The sea was one flat cyan fill** with no edges: the foam collar and the
   two outer rings were smooth gradients, and a smooth light band over water
   reads as lens haze, not surf.
7. **The clouds were grey smears.** When the ambient came down they went with
   it, and the low deck at r = 170–340 sat inside the view cone as blurry white
   blobs in the corners.
8. **The attract shot was cropped.** The menu solver measured its probe camera
   at `px + sin(orb)*d` while the attract camera is placed at
   `sin(orb)*cos(pitch)*d`, so the solve was done from a different camera than
   the one that renders — the island hung off the right edge every frame.
9. **The island was cropped through its own wall.** The camera fit only ever
   measured the mat, so the platform's skirt ran off the bottom of the frame
   and the arena read as "bigger than the screen" instead of "a floating toy
   island". The base was also a 4.6-unit cone, which made it worse.
10. **Blown-out specular.** With the key light up, the glossy circus skirt and
    the new collar caught the sun as one white blob across the front of the
    platform — the brightest thing in the frame by a distance.

### What I changed

1. **The underside now follows the crumbling radius.** `updateArena()` scales
   `under`, `underSkirt`, `collar` and `knob` to the live `r`. The halo is gone.
2. **The sea's distance falloffs are pushed far past the visible range**
   (detail 90–460, swell 60–260, horizon fade 180–780) and the deep-water mix
   starts at 120. No circular step anywhere in frame.
3. **Real lighting contrast.** Key 2.30 → 2.55 with a warmer colour,
   hemisphere 0.62 → 0.42, rim 1.15 → 0.72, kick 0.42 → 0.34,
   environmentIntensity 0.44 → 0.34, shadow radius 2.0 → 1.4 and normalBias
   0.028 → 0.018, exposure 0.84 → 0.88. Cars have a lit side and a shaded side
   now and the shadows read.
4. **The car body shell is the team colour** (team colour lerped 34% to white);
   cream survives only on the small trim pieces. Red, yellow, blue and green
   now read at a glance from 40 m up.
5. **The playmat is repainted as a printed vinyl mat.** Warm sand / ivory
   wedges at full opacity (the four toys own the saturated hues, so the floor
   stays neutral and the colour lives in the graphics), a deep-teal double
   pinstripe, a saturated aqua swim lane with inked edges, printed wavelets and
   a dashed centre line, a bigger candy centre medallion with a gold star, four
   printed quadrant stars, scattered doodles, and printed grain. The floor
   material went to roughness 0.82 / envMapIntensity 0.12 so the ink reads.
6. **The sea is art directed**: deep bottle blue far, turquoise shelf under the
   island, a froth collar with two break-up frequencies hugging the wall, one
   wide wobbled outer swell ring, and the old thin near-circle removed (it read
   as a scratch on the lens).
7. **The clouds are almost pure emissive** now so the new key light cannot
   dirty them, the low deck moved to r = 120–270 at a readable size, and the
   horizon bank sits higher and further out.
8. **The menu solve uses the camera it actually renders from**
   (`frameDirX = sin(orb)*cos(pitch)`) plus a 1.06 safety factor.
9. **The base is a short sculpted island** (2.4-unit bevelled cone, cream
   collar, gold foot knob) and its silhouette ring is part of the camera fit,
   so the whole floating island is in shot with the safe-rect bottom margin at
   42 px.
10. **The skirt, curb and collar are printed plastic, not chrome**
    (roughness 0.62 / 0.40 / 0.42, clearcoat cut, envMapIntensity down), and
    the danger stripe went 3.0 → 2.2 units so the boldest graphic on the mat is
    no longer the one thing the player cannot stand on.
11. **HUD**: roster faces 38 → 46 px with a fatter ink rim and drop shadow, and
    the trophy counter is a gold-foil sticker instead of a plain cream pill.

### Verified

Zero console errors on every run: the menu and `#all`, thirteen opening runs on
PLAYSET round 1, a `#all` run with the full hazard set, and the pause screen.

### Still weak (honest list for round 23)

- **Decals wash the plate out late in a round.** After ~10 s of fighting the
  inner field goes a soft yellow-orange and the printed graphics disappear
  under the accumulated stamps. The fade needs to be faster and the stamps
  smaller/lower alpha, or capped by count.
- **Pop-ups still collide during a scrum.** Two words in a pile-up land within
  a few px of each other; the separation pass runs once and is then clamped.
- **The hazard hierarchy is still flat** (round 21's note, still true). Bar,
  posts, pads, ball, oil, fans and planks all sit at the same visual weight.
- **No lip assist** (round 21's biggest note, untouched this round).
- **The composition is still solver-led, not art-directed**: when the fight sits
  in one quadrant the plate slides off-centre and half the frame is empty sea.
- **The sky is never visible in play** — the camera is always looking down, so
  the frame is 100% water. A lower pitch (or a horizon band) would give the
  picture a top and a bottom.
- **The AI still deletes each other** in an unattended run and there is still no
  comeback once you are out (round 19).
- **Round rewards are printed but not shown** — no between-round receipt card
  (round 19).
- **The music is a loop, not a score** (round 19).
- **No touch / gamepad support.** Skins still only recolour.

### Older rounds (summary)

- **Round 21** — responsive first 10 s: honest converging camera fit, instant
  zoom-out, spawn ring 0.66 R → 0.50 R, the GO! charge, opening protection,
  the bomb moved off the driver's head, pop-ups thrown clear, one message at
  the bottom.
- **Round 20/19** — difficulty settings, opening grace, surf lane paint, hazard
  legend, procedural music, itemised round rewards, hot potato passes, banner
  clamps, camera framing.
- **Round 18** — HOT POTATO, SURF SURGE, cup 7 TSUNAMI TOYBOX, menu refit.
- **Round 17/16** — floor repaint, GO! colour, hazard trim; hit ramp retune,
  star-burst VFX, countdown rebuilt, safe rect, HUD shrunk.
- **Round 15/14** — safe-rect camera framing, fit-the-fight box, SPLASH!
  stamps, crown pin; the BOUNTY, 5 paints, BOOST-KO / REVENGE bonuses.
- **Round 12/11** — floor print + dust/bloom/grade art direction; box-fit
  camera, off-screen chevrons, 3·2·1·GO!, climb-back bar, candy batter.
- **Round 10/9** — fit-solver honesty, toy parcels, oil slick, panels; box-fit
  camera rewrite, AI safety ring, teeter window, aggression ramp.
- **Round 8/7** — fifth toy (MOJO + herder), gust fans, weak planks, SLAM crate,
  cup 6; two-value cars, printed playmat, decals, ink.
- **Round 6/5** — fit-everything camera solver, bigger cars, teeter + slow-mo;
  speed retune, YOU pennant, danger vignette, idle stations, KO scoring.
- **Round 4/3** — climbable teeter lip, SCORE ATTACK, combo/KO points; beach
  ball, launch pads, ballistic Y, SHIELD/NITRO/GOO, sudden death.
- **Round 2/1 + original** — sky/sea/clouds, ink, googly eyes, sticker HUD;
  camera fitted to the action, drift, pause, cups + stars; arcade physics, AI
  personalities, power-ups, hazards, crumbling arena, BONK pop-ups, Web Audio.
