# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the top of the swing to sail on.
Chain swings across floating islands to the golden beacon before the countdown dies; grab orbs
and beat par for 3 stars. WASD is camera-relative (move/pump), SPACE jump, Q/E turn the camera.

## Round history
- **R0 (original)**: 6 levels, pendulum rope, star saves, level select, dusk-isle art, pooled VFX.
- **R1**: full feel/control pass — hook became a visible projectile with a real slingshot, timing
  mechanic (PERFECT/CHAIN), aim assist + ring markers, camera rewrite, cloud sea, landing shadow,
  HUD prompts. Details in the R1 section of git history.
- **R2 (this round)**: complete art-direction pass. See below.

## R2 — the 10 worst things I saw (playing + reading the code)
1. **Everything was backlit black.** The key light sat *ahead* of the player (same direction as
   the visible sun), so every camera-facing side of an isle was in shadow: islands rendered as
   flat dark-maroon slabs and the whole course had no form.
2. **The world was a washed pink smear.** Fog was `0xf2a58c` at 90–340 m, so anything more than
   ~40 m away dissolved into peach. No contrast, no depth, no "dusk" — just milky magenta.
3. **Islands were party hats.** A flat olive `CylinderGeometry` disc on top of a single-colour
   brown cone. No strata, no texture, no variation, no props that read.
4. **Zero post-processing / no bloom.** Emissive gold rings, cyan orbs and the beacon beam did not
   glow at all; the image looked like a flat clay render.
5. **The sky was a 4-stop gradient with nothing in it.** No sun, no stars, no horizon glow, no
   parallax layers. The upper 60 % of every frame was empty flat colour.
6. **Composition was a thin column.** Camera sat exactly behind the player on a course that runs
   straight down −Z, so the whole level stacked into a 60 px-wide strip in the middle of a huge
   empty sky; the player was a speck.
7. **Props were broken.** `tree()` never added its foliage cones to the group (`g.children` was
   read before the cones were pushed), so every tree was a bare stick. Grass tufts were 4 m tall
   spikes and boulders were 1.5 m purple crystals.
8. **Distant scenery looked like glitches.** 20 huge near-black island cones at 150 m–370 m to
   the side of the course: fully fogged to pale pink, unlit, and big enough to read as debris.
9. **HUD collided and was generic.** `BEACON 117 m` printed straight through the time bar; ring
   distance pills overlapped each other; the reticle was a plain circle; panels were dark boxes
   with white text and no structure.
10. **The rope was a 1-px line** (invisible against the sky) and the beacon beam was a hard-edged
    white cylinder that looked like a debug gizmo.

## R2 — what I changed
- **Lighting rebuilt.** Key `DirectionalLight` moved to behind-left-above so camera-facing faces
  are lit; visible sun sprite stays ahead for the sunset. Warmer key (`0xffcf9e`, 2.6) + cool blue
  fill + pink rim + dimmer hemisphere → real form and colour separation. Shadow normalBias added.
- **Post-processing**: `EffectComposer` + `UnrealBloomPass` (0.5, radius .62, thresh .72) +
  `OutputPass`, LDR target (halves overflow bloom → black frame). Bloom strength now rises with
  speed and on win. ACES exposure 1.18.
- **Sky rewritten**: 9-stop dusk gradient (indigo → magenta → amber), 520 stars, a low sun core +
  wide halo + horizon haze that live in a `skyGroup` following the camera, 26 parallax cloud
  sprites, fog pushed to `0x86456a` 150–760 m so mid-distance keeps its colour.
- **Islands rebuilt** (`makeIsland`): spherical-cap grass dome with per-vertex colour noise and a
  darker rim, jittered craggy body with **6-band rock strata** that darken toward the tip, tapering
  spike, orbiting debris chunks (slow spin), boulders, grass tufts, glowing spores. Vertex colours
  + `flatShading` + one shared `MeshStandardMaterial`. Crumble isles are rust with an emissive rim.
- **Props fixed**: `tree()` now actually adds 3 foliage cones (+ per-tree hue), boulders shrunk and
  greyed, tufts made small.
- **Beacon island is now a shrine**: stone pedestal, 4 pillars with gold finials, tapered obelisk,
  rotating gem + cage, and a **fresnel volumetric beam shader** (view-angle falloff + scrolling
  pulse) instead of the flat cylinder.
- **Rings** got a rotating canvas "swirl" sprite, 4 orbiting runes, tighter glow, and a stronger
  emissive pulse when aimed. **Orbs** got a counter-rotating cage and a much smaller halo.
- **Wind zones**: faint white boxes replaced with an additive streak shader (thin scrolling bands,
  direction sign from the wind vector, edge-faded). First attempt at alpha 0.30 was a giant white
  striped box that looked like a debug gizmo — dialed back to 0.085 and the extra shell mesh removed.
- **Player rebuilt**: legs/boots, torso + gold chest plate + belt, shoulders, hood + goggles,
  jetpack with a flickering thruster vent, a gold hook on the left hand and a **segmented cape
  that waves with speed**.
- **Rope** is now 14 instanced cylinders (a real cable, follows the sag) with a glowing hook head
  sprite at the tip.
- **Camera**: constant 3/4 side offset (3.4 m) so the isle chain reads diagonally, closer and
  lower (back 9.0 / height 2.9), base FOV 63 (was 70–90) with a gentler speed ramp; `snapCam()`
  shared by start/respawn.
- **Ambience**: 260 additive sun motes drifting around the player; distant isle silhouettes moved
  far out (420–940 m, below the horizon), smaller, unfogged so they read as scenery not artifacts.
- **HUD/UI**: glass chips with gold hairlines, uppercase labels, tabular timer, glowing bars,
  pill-shaped hint, reticle with a rotating dashed ring, ring markers in pills with an overlap
  cull, speed vignette overlay, float text with a pop animation and a dark stroke, start/win panels
  in a proper glass card, gold stars, reframed menu camera.
- **Particles**: point size factor 110→68, clamp 58→30 px — bursts no longer white-out the frame.

## Verified by shots (zero console errors in every run)
Start card, level select, level 1 standing/hooked/flying, level 5 crumble mid-collapse, win panel,
lose panel. Hook fires, latches, gives PERFECT + chain, and the camera keeps the player framed.

## Still weak (honest — next round starts here)
- **Levels are still untested for completability.** I have only ever scripted single hooks. Ring
  heights, gaps and par times have never been walked by a real player; level 1's first ring at
  21 m may still be too far for a standing start. There are no checkpoints on levels 1–2.
- **The palette is still very magenta/pink.** The sunset reads better in stills than in motion;
  the mid-ground cloud band is a big soft pink smear that flattens depth. A cooler shadow tone and
  a darker mid-ground would help more contrast.
- **Camera occlusion**: an isle or a ring can still sit between you and the player at speed; no
  fade/cut-out. The side offset helps but does not solve it.
- **Float text still spawns at the release point and drifts** instead of tracking the player, so
  `PERFECT!` can appear well below the character a moment later.
- **No audio changes this round.** No music, no pause, no touch controls.
- **Feel**: no coyote time, no jump buffer, no input buffering between hook and release, no
  auto-release-at-apex assist. Releasing one frame early still feels bad.
- **The near start island is very large in frame** (r=7) and hides its own silhouette; smaller
  start islands would open the composition up.
- Stars are awarded from orbs + par time only; the CHAIN counter is display-only, not scored.
