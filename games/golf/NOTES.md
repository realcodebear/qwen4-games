# golf — NOTES

## Iteration 25 (R22 — ART DIRECTION: THE WORLD STOPPED BEING ONE PURPLE HAZE)

Brief for this round: visual quality and art direction only. 9 screenshots across the menu, the
first seconds of play, a real mouse putt, a shard pickup and the re-shoot after every edit.
Zero console errors in every state. The one thing I did NOT touch is gameplay.

### The 10 problems I could see at the start of this round
1. **The whole frame was one hue.** Regolith, haze, sky, distant ridges and the hemisphere fill
   were all the same violet, so nothing separated: the brief asks for a GREY cratered moon under a
   pastel course, and instead everything was lavender-on-lavender at one value.
2. **The mid-ground was empty (open since R17, four rounds running).** Every prop went through
   `sceneryGround()`, which clamps ground distance to 18-120 m, so the 12-45 m annulus — the band
   that should sit between the course and the horizon — was bare regolith in every single frame.
3. **Every flood pylon threw a hard-edged triangle of light** onto the fairway. The cone texture
   was a vertical gradient only, so the tube's silhouette was crisp: four translucent traffic
   cones per hole, the ugliest repeating thing in the game.
4. **The tee gate and the pylons stood on near-black metal discs.** Two black holes punched in the
   mint turf in the first thing the eye lands on (R17 already identified prop shadows as holes).
5. **The sky was a flat magenta wash.** Five purple/magenta nebula blobs at 0.30-0.55 alpha over a
   `#5b5390` horizon meant the top of every frame was the same brightness as the ground.
6. **The ground had no depth cue.** One distance falloff from 14-74 m plus a big soft-ring layer at
   0.26 opacity: the plain read as polished concrete with concentric ripples, not regolith.
7. **No speed feedback while the ball travels** (open since R21 #3/#9) — nothing sells 8 m/s.
8. **Floating messages sat dead centre at `top:136px`** (open since R20 #8, R21 #4): over the pin
   and the Earth at the exact moment of the celebration.
9. **The horizon ridges were the same violet as the plain**, so the skyline had no separation.
10. **HUD duplication and the inert 18-pip row** (open since R21 #7) — untouched this round.

### What changed
- **THE MID-GROUND BAND EXISTS.** New `midGroup` + `buildMidGround(c, size, camPos)`, seeded per
  hole and rebuilt on every `loadHole`: 52 instanced boulders in three shared faceted shapes
  (angular slab / half-buried lump / spire), a 260-instance pebble field for near-ground grit,
  5-7 lathe-cut impact rims with slabs thrown out of them, 3 lit survey masts as vertical accents
  and bloom points, and one landmark (lander / dish / dome / tower / solar) on a floodlit apron.
  Everything is rejected out of a wedge 16 m around the camera, so scenery can never block the
  play view. This is the biggest change to the game's *composition* since R17.
- **THE PURPLE HAZE IS GONE.** Fog `0x241f4a → 0x1c1a34`, regolith albedo `0xbdb6d4 → 0xb4b2c0`
  with the distance tint pulled to a cold `0.125,0.125,0.215`, hemisphere ground bounce purple →
  neutral, horizon haze violet → blue-grey, both skyline ridges re-tinted blue-grey. The plain now
  reads as cold grey lunar dust and the pastel course wins on colour instead of on brightness.
- **THE SKY IS SPACE AGAIN.** Deeper gradient, nebula blobs cut to 0.22-0.42 and shifted off
  magenta toward indigo/teal, plus a cold earthshine pool low on the horizon so the sky has a
  light source that matches the key.
- **THE PYLONS ARE LAMPS NOW.** The beam texture is rebuilt as alpha = vertical falloff ×
  `sin(pi·u)`, so it has no silhouette at all; the lens gets a small halo and the base a soft pool
  of light. Feet become ceramic pads with a neon collar and a light pool (pylon + tee gate), and
  both stop casting shadows on the fairway.
- **THE REGOLITH HAS A MID-BAND.** Falloff tightened to 11-58 m at 0.50 floor (the band around the
  course is darker than the course, which is what makes the subject pop) and the big ripple layer
  dropped 0.26 → 0.17, so the concentric-ring read is gone.
- **Messages docked left** under the hole card, over empty regolith, clear of the pin, the Earth,
  the hole map and the scorecard chip.

### Still weak (honest — the next round starts here)
1. **The boulders are still flat-shaded paper.** Darker and grounded with contact decals now, but
   they have no sun/shadow split of their own (the key only frames the course) and no texture, so
   up close they read as folded card. Needs either a rock normal/albedo texture or a per-rock
   vertex-colour bake of the key direction.
2. **The right-hand third is still emptier than the left** — the landmark placement is random per
   hole, so some holes get a strong anchor and some get none. It should be placed by screen space
   (the same solve `sceneryGround` uses) rather than by world angle.
3. **No travel-speed feedback** (#7). Speed streaks / roll pitch / a small exposure lift are still
   the cheapest remaining "satisfying" win, and it is now the only feedback gap left.
4. **The turf is still the flattest surface in the game.** No wear, no edge darkening where the
   walls meet it, no light pooling under the masts (the pool decal is on the pylon, not on the
   turf). One turf pass would lift the whole picture again.
5. **HUD duplication and the inert 18-pip row** (#10) — untouched, still the worst HUD element.
6. **Gust fan pods still have no colliders** (open since R18) and **holes 16-18 are still untested
   end to end** (open since R20).
7. **The menu Earth is still dimmer than the in-play Earth** (open since R18).
8. **The end-card RANK box is still a third of the panel** (open since R20).
9. **No daily seed / adaptive difficulty** — "one more try" is still carried only by localStorage.
10. **The mid-ground band is rebuilt on every hole** (~70 objects, one instanced draw each) — it is
    cheap, but the landmark and masts allocate geometry per hole; worth pooling before adding more.

## History (earlier rounds, summarised)
- **R21** — bugs/controls/feel: the ball got a pink+cyan livery, the "your turn" ring never stops
  breathing, the cup beacon became a distance-faded plume, menu footer rewritten.
- **R20** — playthrough polish: the regolith stopped being a void (falloff floor 0.13 → 0.44), the
  sink celebration became visible, one modal at a time, crumble cracks, hole-map legend.
- **R19** — readability + rewards: live hole map, hazard briefing on the power gauge, gust lanes
  made visible, scorecard/level-select fit, personal-best event.
- **R18** — crumble bridges, gust lanes, holes 16-18; the shard sigils stopped blinding the course.
- **R17** — art direction: Earth relit and re-placed, regolith rebuilt as grain, boulders moved
  to the skyline, shadows halved, turf desaturated, power dial shrunk to a gauge.
- **R16** — bugs, camera and the first ten seconds: `clampFocus()` everywhere, losing the ball
  became an event, onboarding caption, honest REACHES.
- **R15** — full playthrough polish: analytic `framingDist`, lane yaw, docked power readout,
  level select with difficulty bars.
- **R14** — moon points, hot streak, 5 ranks, reactive sound, lathe-cut gems.
- **R12** — lighting/art pass: exposure, bloom, mountain rings, power-law craters, frosted HUD.
- **R11** — camera around the ball, pin chevron, world relit to daylight.
- **R10** — playthrough polish: ghost comet, aim contrast, end-card loop, scorecard.
- **R09** — camera, hazard legibility, rush depth, real rift geometry.
- **R08** — new content: SHARD RUSH mode, jet vent, rogue pod drifter, rifts, holes 10-12.
- **R07** — art direction: grade pass, faceted crystals, light masts, crater relief.
- **R06** — controls and the first ten seconds: honest readout, camera ceilings.
- **R05** — compact HUD, bloom retune, contact disc, shards as a -1 mulligan, gear perks.
- **R04** — collectible goal, unlocks, six ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio,
  particles, lighting rig + bloom, hit-stop / fov punch / squash, IBL, recessed cup, confetti.
