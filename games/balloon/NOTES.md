# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast. Fly eight paper-cut canyons,
scoop embers, dodge stone, light the beacon. 3 stars per canyon, best times + 4 balloon
skins in localStorage. `#all` unlocks everything, `#lvN` jumps to a canyon,
`#autoN` runs the dev autopilot (it prints WIN/LOSE — use it to re-check solvability).

## Round 1 (this round) — the game was unplayable; it is now a real game

### The 10 worst problems found by playing it
1. **Unwinnable.** Releasing the burner meant instant ground death, the respawn dropped you
   back into the same fall, so a passive player lost all 3 hearts in ~6 s (measured:
   "lost at 7% of the canyon, 8 s"). The whole run was over before the first obstacle.
2. **No control vocabulary.** Hold = rise, forever, for free. Optimal play was "hold SPACE
   and bounce off the cloud deck". No skill, no rhythm, no risk.
3. **Crashes erased progress.** Respawn always went back to the last checkpoint (up to
   95 units / 12 s of flying gone) with no invulnerability window and no assist.
4. **Camera framing.** The horizon sat at 50% of the frame, the bottom half was dead flat
   grass, the balloon was small and drifted to the left edge, and nothing ever reacted
   to the flight (no lead, no roll, no fov punch, distance hard-coded at 36).
5. **Art did not match "paper-cut sunset gouache".** Foreground was a row of giant brown
   potato-spheres, grass was sparse cone spikes, lanterns were lollipops, the cloud ceiling
   was a garland of identical bread-rolls cut off by the top of the frame, and the ground
   was one flat colour.
6. **Menu screens sat on a black void.** The overlay crushed the scene to near-black and
   the menu camera never looked at anything and never animated.
7. **HUD was unreadable / incomplete.** "DISTANCE TO THE BEACON" was white text on white
   clouds, no heat/fuel display, no beacon marker, no checkpoints, no distance, no
   low-altitude warning of any kind.
8. **Juice was weak.** The burner flame hid behind the basket, pickups were three white
   specks, crashes were a particle puff, nothing had a shockwave / shards / hit-stop /
   ring, and per-frame `new THREE.Matrix4()` calls ran twice every frame.
9. **Levels 7 and 8 were unsolvable.** Rocks + arches + drafts + storms were all placed on
   overlapping x-lattices; the autopilot died at 33% and 27%. Par times were also below
   the theoretical minimum (len/speed), so the 3rd star was literally unreachable.
10. **Half-wired progression.** Skins unlock from stars but there was no way to select
    them anywhere. Level cards showed dead placeholder markup.

### What changed
- **Flight model rewritten.** Gravity 12 / thrust 27 / drag .95 / vmax 14, thrust *ramps*
  in over ~90 ms and falls away over ~140 ms so the balloon feels heavy but the input feels
  instant. Hovering costs 44% of the burner, so the new **heat gauge** only bites if you
  spam (6 s of burn, 3.2 s refill, cold = 34% thrust — you sink slowly, you never plummet).
- **Death spiral killed.** 5 s grace at launch, 2.6 s grace + 2.8 s **auto-lift assist**
  after every crash, stone is inert during grace, and respawn now backs up only 13 units
  to a spot proven clear of stone (`clearOf` / `safeAltitude` / `clearSpot`) instead of
  teleporting to the last checkpoint.
- **Camera system rewritten** (`updateCamera`): distance fitted to the corridor for any
  window shape, lookahead from vy, vertical follow that keeps the balloon in the middle
  third, a slight pitch that drops the horizon, roll, shake, and a fov punch while burning.
- **Warning language**: red floor glow + "PULL UP" banner + an escalating beep before the
  ground takes a heart; ghost-flash while invulnerable.
- **Levels 7 & 8 rebuilt on a beat lattice** — exactly one idea every 40-44 units, so two
  hazards can never stack. Downdrafts softened (-13 -> -8, storms -11 -> -7.5). Every
  canyon now opens with a reachable ember inside 3 s. Pars set to ~22% over len/speed.
  **All 8 canyons verified winnable end-to-end with the autopilot.**
- **Art pass**: patchwork valley floor (fields, plough lines, river, orchards), rolling
  terrain (amp 0.55 -> 2.0), broadleaf + conifer trees, paper lanterns with halos, a soft
  cloud deck (puffy lip + a vertically-faded haze band, no hard seam), a camera-locked
  foreground ridge, four parallax layers, cooler stone, sun desaturated 30% so foliage and
  masonry stop rendering salmon, sky dithering to kill banding, a permanent vignette.
- **Juice**: pooled shockwave rings, 22 pooled envelope **shards** on a crash, hit-stop on
  pickups and crashes, screen flash, ember pickup ring + hit-stop + pitch ladder, near-miss
  "CLOSE! +HEAT" bonus that pays the burner back, win sequence (3 rings, 150 sparks,
  NEW BEST), staggered star pop-in with chimes.
- **HUD**: burner heat gauge with a canvas flame icon, flight-path bar with checkpoint
  ticks + a beacon cap + a marker, "N m TO THE BEACON", timer turns red past par, hearts
  animate on loss, hint fades after 9 s.
- **Menus**: live animated attract camera with the balloon idling on the left, overlay
  lightened, **skin selector** added, level cards show the level tip / best time.
- Removed all per-frame allocation in the animation loops; fps holds 60 at 1280x720.

### Still weak (start the next round here)
- **The valley floor is still 40% of the frame** and only decorative. It has never been
  made to matter — no ground-level hazards, no landing pads, nothing you can touch.
- **No mid-air set pieces.** Thermals/drafts are invisible force fields with a texture;
  there is no moving platform, no cave interior, no chase, no collectible chain that
  changes the route. Levels are "dodge the same four things, faster".
- **The heat gauge is barely felt** because the refill is fast. It punishes mashing but a
  careful player never sees it. Consider a per-canyon "cold snap" or ember = +heat.
- **Sound is thin**: burner hiss, pickup blips and a crash. No wind that responds to speed,
  no thermal whoosh, no music bed, no beacon arrival sound.
- **No pause**, and ESC dumps you straight to the menu (losing the run).
- **Touch controls** are only "hold anywhere"; no vent gesture, no on-screen hint on mobile.
- Levels 1-4 are still a little samey once you have the rhythm; the difficulty curve from
  1 to 4 is gentler than from 5 to 8.
