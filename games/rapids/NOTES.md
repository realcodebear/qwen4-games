# RAPIDS — whitewater raft run

## Pitch
**Hook (first 10 s):** you are at the back of a two-person inflatable raft, the current is already
pulling you, and the only way to move fast is to paddle *alternating* left/right in rhythm — every
clean alternate stroke adds boost, the HUD shouts "STROKE x7", foam sprays off the blades and the
FOV punches out. Instantly readable, instantly juicy.
**Core loop:** 8 rivers, 60-120 s each. Thread the slalom gates (+150), grab current boosts (+40),
hop the logs (+60 AIR), dodge rocks/whirlpools/banks (3 hull hearts), reach the finish arch before
the clock dies. 1-3 stars (3 = every gate, zero crashes), best score per river in localStorage,
next river unlocks, `#all` opens everything.
**Why it is different:** no existing game has water, no existing game has a rhythm-input paddle,
and the journey is *downstream* (you cannot stop, only steer) — every mistake is a trade of speed
for safety. Genre (whitewater run), controls (alternating strokes + hop) and art (stylised sunlit
jungle canyon with dawn/night/storm/sunset passes) are new; only the chase camera is shared, with
hayrun/firehawk — one axis, and the world moves the other way (river bends, whirlpools pull you).
**Earlier mistakes it avoids:**
- *Flat / table-top*: a real 3D canyon you travel through — bends, cliffs, tree lines, fog depth.
- *Camera inside geometry / claustrophobic*: chase distance and height grow with speed, the look-at
  point is 13 m ahead so obstacles are always visible; the river is a valley so nothing occludes.
- *Unfair deaths*: rocks push you out on contact, 1.5 s invulnerability, bank scrape costs speed but
  never hull, whirlpools pull (they never instantly kill), every hazard has a foam decal so it is
  visible from 40 m.
- *Invisible hazards*: rocks and logs carry white foam collars; gates are striped banners with flags;
  boost pads are animated cyan chevrons.
- *Points sprites as squares*: one pooled additive Points system with a soft radial canvas sprite,
  clamped `gl_PointSize`, no near-plane bursts.
- *Per-frame allocation*: particles/rings/float-text are pooled; decor is InstancedMesh.
- *Menu that is a static screenshot*: the menu plays a live demo run behind the card.

## What I built
- `games/rapids/index.html` — one file, three r187 via the import map, no other libraries.
- River is a generated ribbon (`ribbon()` builds any profile: water strip + two banks with
  sand/grass/cliff vertex colours); `riverX(z)` is a two-sine centreline, so every level gets a
  different snake. Water is a MeshStandardMaterial with `onBeforeCompile` wave displacement plus a
  procedurally painted canvas texture, foam-brightened near the banks.
- Obstacles: rocks (with foam collars), logs you can hop, rotating whirlpools that suck you in and
  eat your boost, current boosts, slalom gates, start and finish arches.
- Weather per level: dawn / day / night (fireflies, gate lanterns, blue moonlight) / storm (rain
  LineSegments, grey light) / sunset. Fog density is a difficulty knob too.
- Juice: pooled spray/foam/spark particles, expanding splash rings, wake ribbon + wake foam, floating
  score text, screen shake, hit-stop slow-mo, red screen flash, FOV punch on boost, raft bob/lean,
  animated crew paddles, Web Audio (paddle swish, thud, gate chime, current sweep, win arpeggio,
  ticking clock, ambient river noise).
- Structure: start card with a one-line how-to -> level select with stars/locks/best -> play ->
  win/lose panel (Retry / Next / Levels), pause on P, `window.DBG` helpers (`st`, `start`, `near`,
  `g1`, `w1`, `b1`, `big`, `night`, `storm`, `sun`) for scripted testing.

## Still weak
- No human has played it: the stroke rhythm window (0.85 s) and the boost decay are tuned by script.
  Levels 6-8 may be too fast to read the river ahead.
- The river is one open channel per level — no eddies, no waterfalls or drops, so lines are similar
  between levels; only density/speed/weather change.
- Water is a displaced standard material, not a real shader: no refraction, no foam that reacts to
  rocks, and the bank-edge foam is vertex-colour faked (slight banding at close range).
- Whirlpools pull but never capsize you — the "danger" is soft. A flip/recover mini-mechanic would
  add tension but did not fit the time box.
- No touch controls, no music (SFX only), and headless runs cannot verify sound by ear.
- Stars are gate/crash based; there is no time-trial medal separate from the score.
