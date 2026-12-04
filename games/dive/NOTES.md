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

## Round 1 — camera, controls, game feel (this round)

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
- **Speed lines are LineSegments** spawned 14-62 m *in front of the camera* with a distance
  fade — no more full-screen snow, no more lines shooting across the frame.
- **Invulnerability** stutters the player's scale instead of hiding it; hits also knock you
  away from the hazard.
- **World**: patchwork farmland texture (roads deleted — they rendered as bright radial
  "light rays" converging on the horizon), clouds re-lit bright, 20 per-level cloud clusters
  42-97 m off the ring line for parallax, paper-cutout mountains deleted, fog pushed to
  420-1700 so hazards stay readable at altitude.
- **Finale**: chute auto-pops under the last ring (86 m), fall drops to 10.5 m/s, the camera
  pulls back, the beacon brightens, and you steer for the pad. Bullseye <3.5 m = +500.
  Landing/time bonuses feed the score. Win/lose now plays a slow orbit camera around you
  (a mid-air crash tumbles to the grass first).
- **HUD**: ring progress bar with ★★/★★★ tick marks, score chip, combo readout, jet meter,
  altitude track with a tick per ring, next-ring arrow clamped away from the hint bar,
  speed vignette, hit flash. Pause panel lists the controls.

## Still weak (start the next round here)

- **The ground dominates the frame** for most of the drop — it reads "map view" more than
  "sky dive" until the last 150 m. More cloud layers / altitude haze / a darker ground would
  help sell height.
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
