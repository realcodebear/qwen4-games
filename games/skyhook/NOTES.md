# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse button to fire a grapple at a gold ring, release to fly. Chain swings across a
gauntlet of floating islands to the golden beacon before the countdown dies; grab orbs and beat
par for 3 stars. WASD/Space to move and jump, WASD also *pumps* the swing while roped.

- Hook in 10 s: one click-and-hold lifts you off the ground and slings you 25 m across a gap.
- Core loop: pick a sky -> 60-120 s traversal run -> stars -> next sky adds a new twist.
- Different from every game in the roster: no grappling/swing/physics-traversal game exists.
  Closest relatives: dive (hold-click) and lakefish (hold-release) on controls, chase cams — but
  genre (pendulum traversal), art (dusk painterly isles) and the swing-arc camera that lerps
  toward the anchor framing are all new. Overlap with any single existing game <= 1 category.
- Earlier mistakes avoided: soft radial particle sprite (aColor/aSize/aAlpha, clamped
  gl_PointSize); one data source per fact (S.* only, HUD reads it); every state transition in
  setMode; hazards telegraphed (rusty orange crumble platforms, translucent wind boxes with
  streaks); pooled particles/float-text, zero per-frame allocation; camera fits the action and
  pulls back with speed; fall has a visible -8s penalty text + respawn at last flag.

## What is built
- 6 levels, difficulty curve: straight swings -> climbing -> descent with DRIFTING rings ->
  wind zones -> collapsing platforms -> full gauntlet (all mixed). Checkpoint flags on later
  levels, moving rings on 3/5/6, wind on 4/6, crumble on 5/6.
- 1-3 stars (win / all orbs / under par), best times in localStorage, level select with
  locks/stars/bests, `#all` unlock, instant R restart, win+lose panels with Retry/Next/Menu.
- Pendulum physics: position-based rope constraint (2 substeps), reel-in, 0.55x rope gravity,
  +2.5 vy release lift, auto-hop when hooking from the ground, WASD pump while roped,
  NDC auto-aim reticle (0.16 threshold, 62 m range) with hot state.
- Swing-arc camera: follows behind, lerps 0.42 toward anchor-centered framing while roped,
  speed-based FOV 68-85, shake, sun/shadow follow the player.
- VFX: hook sparks + ring flash, sagging catenary rope, landing dust + squash, speed trail
  above 16 m/s, orb bursts + float text, checkpoint green burst, wind streak particles,
  crumble shake->fall with rotation, beacon confetti burst on win, Web Audio SFX + speed wind
  loop (bandpass noise gain tracks velocity).
- DBG hooks used heavily: start/win/lose/tp/hooknow/hooked/aim/ringScr/orb/pos/mode.

## Verified by shots (20+ runs, zero console errors)
Start/select/win/lose panels; hook fires from a real mousedown; reel pulls the player; scripted
chain landed on island 2 then island 3 with 2/3 orbs; fall -> -8s -> respawn; orb pickup;
crumble collapse + fall; wind push; reticle render; #all unlock + card click.

## Still weak
- No human has played it: ring heights, par times and the pump strength are tuned by scripted
  shot chains only. Levels 5-6 may be brutal.
- Scripted blind holds cannot feel the release apex — real players may find swinging easier or
  harder than my scripts suggest.
- Wind streaks are sparse from a distance; the beacon beam is a simple cylinder, not a shader.
- No pause, no touch controls, no music (SFX only, headless-untested by ear).
