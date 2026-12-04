# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread 16-28 spinning
rings for combo multipliers, dodge crows / storm clouds / wind gusts, pop the chute under the
last ring and steer onto the beacon pad. 8 drops, 1-3 stars by ring %, best % + best score
saved, `#all` unlocks everything.

Why different: no other game in the registry has a falling-player world — camera, world and
goal all move vertically. Controls (mouse-relative steering + hold boost + flare), camera
(chase behind a falling avatar looking down the fall line) and art (bright toon sky-circus)
overlap at most one axis with anything else here.

## Round 2 — art direction pass (this round)

The 10 worst things I could see when I started (screenshots of menu / drop / mid-game / landing):

1. **The world was a flat map.** A bright pastel plane under a washed sky: no horizon, no
   distance, no depth cue at all. It read "zoomed-out strategy map", not "800 m of sky".
2. **Clouds were flat white popcorn** (Lambert spheres, uniformly lit) and the near ones sat
   40 m off the ring line, so they swallowed the camera and hid the track.
3. **Rings were plain orange torus doughnuts** — the single most important object in the game
   had no identity, no glow, and no way to tell the *next* one from the rest at 300 m.
4. **The player was a 30 px grey-and-coral dot.** No silhouette, no motion, no trail.
5. **Speed lines looked like scratches/dirt on the lens** — random white dashes scattered over
   the frame, brightest right where you need to see.
6. **HUD was placeholder**: hairline white chips, a mystery yellow stripe on the right edge,
   a bare "JET PACK" word, combo text floating over the altitude bar.
7. **The ground texture was 512 px of random rectangles** that repeated visibly, with fat
   plastic-blue lake blobs.
8. **Lighting was flat** — the sun followed the player, so nothing in the village ever cast a
   shadow on the ground and the landing pad floated on a plain.
9. **Menu / level-select backdrop was a blurry green smear** with the camera staring at grass.
10. **No post/grade at all**: everything sat at the same brightness, no bloom on the glowing
    things, no framing vignette.

What I changed (whole systems, not tweaks):

- **Sky + atmosphere rewrite.** Layered zenith→azure→warm-horizon gradient shader with a sun
  disc, halo and dither (no banding). Fog pulled to 290/1420 so the ground dissolves into haze
  as you climb. Three **distant hill silhouette rings** (unlit, hand-tinted for aerial
  perspective) give a real horizon line at every altitude.
- **Clouds rebuilt**: lobes merged into one geometry per cluster and lit by a custom fog-aware
  shader (sun side white, shadow side pale blue, warm top rim, silhouette lift) — they finally
  read as volume. Decks at 6 altitudes are pushed out to r>340 and the per-level parallax puffs
  to 105-190 m off the line, so nothing blocks the track any more.
- **Ground re-authored** as a 1024 px aerial farmland: 88 wrapped fields with crop rows and
  hedgerows, a river, ponds, wheat. Village is now conifers + broadleaves + barns + hay bales
  (5 InstancedMeshes, all shadow-casting).
- **Shadows fixed**: the sun rig tracks the ground under the player (clamped to 260 m) instead
  of the player, so the village and the pad get long shadows near the landing.
- **Rings are now gates**: hoop + additive membrane + 4 gold nubs + a halo sprite. Collected =
  teal, missed = grey, and **the next gate pulses** (bigger halo, brighter emissive) so the line
  reads instantly. Bloom (UnrealBloomPass, strength .52 / threshold .86) makes them actually glow.
- **Player**: 1.42 → 1.72 scale, white helmet with a teal stripe, glossy visor, chest ring,
  two-layer additive jet flame + glow sprite + point light, and a **streaming scarf** (a
  kinematic 6-point ribbon along the relative wind — a lag chain collapses at 20 m/s, learned
  that the hard way).
- **Speed streaks** respawn in an annulus around the view axis (centre of frame stays clean),
  fade in with speed, and are pale blue instead of white.
- **HUD redesigned** around one style: ink-bordered cream panels with hard shadows, small-caps
  labels, "GATES THREADED 13/16" with 2★/3★ ticks on the bar, score chip, centre combo badge,
  chunky jet meter, and an altitude tower whose **metre readout rides the marker**. The hint bar
  now fades out after a few seconds. Menu/select/end cards and level tiles use the same language.

## Round 1 — camera, controls, game feel

The 10 worst things I could see when I started (all from screenshots + a scripted playthrough):

1. **Camera framing was broken.** Looked nearly horizontally while every ring is *below* you:
   at the drop you saw empty sky, and the next ring only appeared at the very bottom edge.
2. **Collected rings stayed solid** in front of the camera, filling the screen and hiding the
   rest of the line (the old build's worst offender).
3. **Controls were unintuitive.** Mouse position mapped straight to velocity, so screen-centre
   meant "dead stick" and there was no idea where you were going. No keyboard at all.
4. **Speed feedback was white square blobs** (THREE.Points with a vertical-gradient texture)
   covering the frame like snow.
5. **Invulnerability blinked the player fully invisible** — you lost track of yourself on hit.
6. **The world read as an empty pale void** at altitude: bright fog, grey rock-looking clouds,
   no parallax, white paper-cutout mountains.
7. **No finale.** After the last ring you dropped the last 70 m with zero input agency and the
   pad was invisible until you were on top of it.
8. **No pause, no way out**, no R-to-restart, no cursor state.
9. **Weak feedback on the core action**: a small burst + chime, no pop, no shockwave, no score
   popup at the ring, no hit-stop escalation.
10. **HUD was unclear**: hairline altitude bar with a tiny pip, next-ring arrow colliding with
    the hint bar, no score, no ring progress bar, no star thresholds.

What I changed (most of it was a rewrite of the update loop and the camera):

- **New chase rig**: camera 14 up / 19 back, look-at 22 below the player → ~51° down the fall
  line. You now see ~110 m of track ahead, the player sits in the upper third, and the whole
  ring chain reads as one line. FOV 72 → 83 on boost, gentle roll with lateral velocity,
  1.1 s intro swing-in from wide. Bank angle clamped so the kid never reads as tumbling.
- **Aim is a virtual stick**: the mouse offset from screen-centre maps linearly onto the
  camera's ground-plane basis (up-screen = away, right = right, centre = hover). I first tried
  ray-to-plane absolute targeting — it made screen-centre mean "fly forward" (you drifted 70 m
  past ring 1 without touching the mouse) and it saturates in the top half of the screen.
  WASD/arrows do the same thing; click/Space = boost on a **jet-pack meter**; Shift = flare
  (slow + tighter turn). Esc/P pause, R restart, auto-pause on blur.
- **Rings pop and vanish** (0.26 s, small scale-up, depthWrite off so they never occlude),
  with a shockwave, 38 particles, hit-stop from combo 5, and a `+pts ×combo` popup projected at
  the ring. Missed rings go grey and break the combo.
- **Speed lines are LineSegments** in front of the camera with a distance fade; **invulnerability**
  stutters the player's scale instead of hiding it; hits knock you away from the hazard.
- **Finale**: chute auto-pops under the last ring (86 m), fall drops to 10.5 m/s, the camera pulls
  back and you steer for the pad. Bullseye <3.5 m = +500. Win/lose plays a slow orbit camera
  (a mid-air crash tumbles to the grass first). Stars = ring % (95 / 70), saved with best score.

## Still weak (start the next round here)

- **The ground still owns 70% of the frame.** Haze, hills and cloud decks help, but the camera
  is pitched 53° down so the horizon only appears in the top few pixels. The real fix is a
  *dynamic* pitch: look further down while threading rings, ease up to ~35° between gates and on
  the chute so you can see the sky and the horizon. That would change the whole feel.
- **Bloom is blunt**: threshold .86 in linear space means only pure whites bloom, so the
  membranes and halos barely glow. Either lower the threshold or raise emissive values, and
  consider a slight saturation/contrast grade — the mid-ground is still a little washed.
- **Low rings render dark olive** when seen from above at distance (hemisphere ground colour
  dominates the torus underside). Emissive was raised to .8 but it is not fully solved.
- **Hazard art is still the weakest 3D in the game**: storms are grey blobs with a red rim,
  crows are small dark birds; both are hard to read at 300 m and neither has a designed
  telegraph. Gusts are a ring of cones that reads as confetti.
- **The landing pad is small and plain** relative to the new world; it needs markings, corner
  lights and a stronger beam so the finale lands visually.
- **No hit-stop / impact art upgrade**: the collect burst is fine but a crow hit is still just
  particles + a red flash.

Old round-1 notes still true:
- **Shockwaves are camera-facing rings**, so a big one near the camera still washes the frame
  (they are small now, but any future big burst will hit this again). Consider fading them by
  distance-to-camera instead of by age.
- **Hazard readability at altitude**: crows/storms are placed near the ring line, but at
  500-800 m they wash out in fog before you can plan around them. They need a stronger,
  fog-proof telegraph (bigger halos, or a HUD threat marker).
- **Crow hits are still rare in scripted runs** — the autopilot never got hit once across four
  full drops, so the crow difficulty curve is unverified.
- **Star thresholds are ring-% only.** 69% = 1★ and 70% = 2★ feels arbitrary at the boundary;
  a score-based or time-based grade would be more satisfying.
- **No unlockables beyond levels** (skins, trail colours) and no per-level "new mechanic"
  shown on the level-select card.
- Touch steering is wired but still untested on a real device.
- `window.__dbg()` is still in the file — shot.mjs's `follow:` autopilot drives off it
  (`nscr`, `chute`, `pad`, `py`). Keep it if you want to re-run the playthrough tests.
