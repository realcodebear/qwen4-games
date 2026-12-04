# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 6 floors, combos up to x5, 3 hearts, 1-3 stars per floor, best score saved.

## Round 0 (original build)
WASD + drag-look + click-snap, 6 seeded floors, chandeliers, portraits, particle pool, Web Audio,
level select with stars/locks, `#all`.

## Round 1 — bugs, controls, camera and game feel
Fixed inverted W/S, black room (new lighting + brighter textures), egg-shaped wisps (lathe spectre +
additive fresnel shader), aim feedback (lock-on brackets, ring + distance, hit marker, MISS), pointer
lock + sensitivity + sprint + spirit sense + pause, tighter snap cone, spread spawns, damage
telegraph/knockback, smoother camera (bob, bank, noise shake, hit-stop), start grace period,
sprinter dash bug (NaN timer), per-level disposal, `window.__dbg()` / `__aim()` hooks.

## Round 2 — art direction pass (this round)
Shot the game 18 times (menu, floor starts, mid-game, spirit sense, capture, HUD, close-ups).
The 10 worst problems and what I did:

1. **The ghost was a pale egg with two dots for eyes.** Rebuilt from scratch: a new lathe profile
   (pointed hood, shoulders, tapering tail), a dark hood shell + a hollow black face cavity, narrow
   glowing eye slits inside the cavity, and a rewritten shader — drifting vapour bands, vertical
   strand modulation, a rim that is brightest at the silhouette, and a hem that dissolves into deep
   tattered rips. A second, larger, fainter shell renders as a vapour halo. They now read as hoods.
2. **The whole image was crushed to black by my own grade pass** (found with `window.__T`): the
   composer chain had no `OutputPass`, so the custom pass wrote *linear* values to the screen, and
   `smoothstep(1.35, .10, x)` is undefined in GLSL when edge0 > edge1. Added `OutputPass` before the
   grade pass and rewrote the vignette as `1.0 - smoothstep(...)`. Lesson for later rounds: never
   put a custom pass last without an OutputPass, and never reverse smoothstep edges.
3. **No post pipeline at all, only bloom.** Added a film grade ShaderPass: cool shadows / warm
   highlights, a soft S-curve, chromatic aberration at the edges, animated grain and a vignette.
   Rebalanced exposure (1.15), bloom (.55 / threshold .80) and the ambient/hemisphere fill so the
   flashlight actually carves the room instead of washing it out.
4. **The flashlight had no beam.** Built a real volumetric shaft: an open cone parented to the
   camera rendered with `side: BackSide` (the camera sits inside it, so you see the far inner wall),
   additive, alpha = facing * distance-fade * swirl noise. The dust motes are now strictly inside the
   cone (radius test in the vertex shader), smaller, warmer and dimmer — they no longer look like a
   starfield covering the whole screen.
5. **The room was an empty brown box.** Added: parquet plank texture with grain and plank ends,
   worn rugs (3), fluted stone pillars with capitals and gold trim, wainscot + skirting + crown
   moulding on every wall, a long candle-lit table, bookcases with individual books, a fireplace
   with flame lights, scattered chairs, crates and cobwebs in the corners. Portraits keep their gold
   frames but the palette changed.
6. **No cool light, so everything was muddy orange-purple.** New palette: deep teal-green damask
   wallpaper, dark walnut floor, cool slate stone, warm amber candles, cold moonlight. Added three
   tall moonlit windows per floor (mullioned sky texture, additive light shaft, a cool pool on the
   floorboards and a slow-flickering blue point light). Warm/cool contrast is now the whole look.
7. **Chandeliers were floating orange rings (UFOs).** Rebuilt: two gold rings, a bowl, six curved
   arms, wax candles with flames, hanging crystal drops, a bigger additive glow and a stronger
   point light. They read as chandeliers now and bloom nicely.
8. **The HUD was flat, debug-like and generic.** Re-themed it as a camera viewfinder: corner brackets
   and a "GHOSTHUNT · VIEWFINDER" label frame the screen, panels get a double gold hairline, hearts
   are labelled "SOULS INTACT", the spirit-sense pips are proper almond eyes with pupils.
9. **Capturing a wisp gave no keepsake.** Added a filmstrip: every capture drops a small canvas-drawn
   polaroid (wisp silhouette, glowing eyes, violet for sprinters) into the bottom-left "CAPTURED"
   strip with a snap-in animation. The strip resets each floor.
10. **The sprinter's wind-up was invisible at a distance.** A red scorch ring now blooms and pulses
    on the floorboards under a charging wisp (driven by the same `uCharge` value), on top of the
    squash, the red body tint and the hiss.

Also: `window.__T` exposes renderer/grade/bloom/beam/flash for debugging (this is what found #2).

## Still weak (start the next round here)
- **Wisps are still a bit "shrimp-like" at 10-20 m.** The hood reads, but the body is a smooth
  cone. More shoulder width, arms/sleeves or a torn cloak would help; they also need a touch more
  rim brightness so they pop against dark walls without the spirit sense.
- **The room is very dark in the corners now** (round 2 traded brightness for mood). Some floors may
  need a slightly higher fill or one more light source; check floors 4-6, which are bigger and darker.
- **The volumetric beam is subtle.** It works (BackSide cone) but at .55 alpha it is easy to miss.
  Worth testing a screen-space radial godray pass or a second, wider, fainter outer cone.
- **The menu has a decorative wisp that can drift right behind the buttons.** Frame the menu camera
  or keep the decorative wisps to the sides.
- **The floorboard texture repeats visibly** on big floors and the rugs are flat decals with no
  edge/fringe.
- **No music**, only a drone; the win/lose stingers are fine.
- Level pars are still guesses; no full 6-floor run has been played at speed.
- Floors 5-6 are still just more/faster wisps — a new mechanic per floor (splitting, mirrors, a
  hunter wisp) would add variety.
