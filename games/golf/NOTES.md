# golf — NOTES

## Iteration 11 (R07 — ART DIRECTION: LIGHTING, MATERIALS, COMPOSITION, EFFECTS, HUD)

Focus this round: nothing may look placeholder, flat or debug-like.

### The 10 worst problems seen this round (16 screenshots: menu, tee, aim, mid-roll,
### shard pickup, scorecard, level select, two holes)
1. **No single lens.** Every material was lit and tonemapped independently, so the pastel
   course and the black sky lived in two different pictures. Blacks were dead grey, highlights
   clipped, and the frame had no filmic unity.
2. **The shards read as glowing lamps** — the single weakness carried over from R06. A rounded
   emissive core inside a halo sprite *is* a light fixture; three of them on a fairway looked
   like street furniture, not the goal of the hole.
3. **The aim preview was a white plume.** Bead placement used a fixed stride over a
   time-sampled polyline, so a 1.4 m preview was 31 beads stacked on top of each other and a
   hard drive was a sparse dotted line. The one thing the player aims with looked like a bug.
4. **The regolith had a blue "survey grid" tiled across it.** At any opacity, thin blue squares
   over the plain read as a debug overlay, not as a moon.
5. **The regolith was the wrong grey** — R06 overcorrected to near-black basalt (the brief says
   *grey*), and R07's first pass overcorrected to a bright lavender field that erased the
   "floating in space" read. Both ends of the range were wrong at once.
6. **The plain had no relief.** A flat normal map at 0.55 with a 26x repeat made the whole
   lower half of the frame a featureless grey sheet.
7. **The light pylons were balls on sticks** — literal lamps, and the brightest thing on most
   holes, pulling the eye off the ball.
8. **The message chip sat on top of the Earth.** `top:78px` and the planet's disc both live in
   the top-centre band; "HOLE 1 · FIRST TOUCH" and "TWO MORE" landed across the hero landmark.
9. **The onboarding ghost covered the tee.** A 78%-opaque chip 26 px right of the ball, over
   the fairway, on the exact pixels the first drag has to travel through.
10. **The turf was a barcode.** Strong alternating mow bands at 0.20 alpha plus a desaturated
    base made the green read as pale sage stripes rather than pastel hydroponic mint.

### What changed
- **A grade pass is now the last pass in the composer.** Custom `ShaderPass`: lateral
  chromatic aberration (0 at centre, ~1.2 px at the corners), an S-curve around 0.5 with cool
  starlight-blue lifted shadows and a sun-warm shoulder, +12% saturation, a soft 42% corner
  falloff, and animated film grain so the sky gradients do not band. `screenFlash` now also
  drives a warm in-shader bloom (`uFlash`) so a sink blooms through the same lens as everything
  else instead of pasting a DOM gradient over the picture.
- **Shards rebuilt as crystals** (the halo sprite is gone, `SHARD_HALO = 0`): a long faceted
  hexagonal bipyramid with a metallic low-roughness core, a **fresnel glass shell** shader,
  three orbiting glint sprites on a lissajous path, a **vertical light shaft** that lands on a
  **hex sigil decal** on the turf which counter-rotates under it. The crystal wobbles instead
  of tumbling, the shaft breathes, and a near miss flares shaft + shell together.
- **Aim beads are arc-length spaced**: the preview polyline is walked and a bead is dropped
  every 0.72 m regardless of shot speed, so the line is an even dotted ribbon at every power.
- **Light masts replace the lamp pylons**: foot plate, tapered post, mid collar, a hooded cone
  shade with a recessed additive lens and a neon ring, plus a soft light cone falling toward
  the course.
- **Regolith**: base `#4c4959` / material `0x6b6880`, normal scale 0.55 → **1.15** at a 38x
  repeat for real crater relief, fog pulled to `0x171433 @ 30–152` so the plain falls into
  black instead of washing out, and the survey grid deleted.
- **Lighting/exposure rebalanced** around one target: exposure 1.14, key 4.4, hemi 0.52, cyan
  rim 1.05, pink rim 0.62, regolith bounce 0.68, env 0.62; bloom retuned to 0.28 / 0.68 / 0.90
  (threshold up so the neon trim stops blowing the whole platform into milk).
- **Turf**: base `#a8e9c6`, mow bands cut to 0.13/0.09 alpha, roughness 0.86 and envMap 0.32 so
  it reads as grown turf with a sheen rather than flat paint.
- **Earth** day-side gain 1.42 → 1.95 and cloud alpha up, so it is a landmark again instead of
  a dark sticker.
- **HUD**: message chip moved to `top:136px` (clear of the planet), ghost label moved to
  lower-left with a hairline leader back to the ball (off the fairway), thruster halos and the
  neon trim toned down so the platform edge glows instead of glaring.

### Still weak (honest — the next round starts here)
1. **The regolith is still a big empty field.** It is greyer and has relief now, but the lower
   left third of every frame is 200 m of nothing. It needs *foreground* interest near the
   course: a rover wreck, a lander leg, an antenna farm, a survey beacon within 15 m.
2. **The masts still read slightly like lampshades** from a distance — the cone shade is bright
   lavender and catches the key light. They want a darker housing and a warmer lens.
3. **Shards are better but not gems yet.** They read as amber blades; they still lack internal
   refraction/faceted sparkle (a cheap trick: a second inverted core with a screen-space-ish
   gradient, or a per-face normal jitter).
4. **Composition is still "course in the middle, void everywhere".** The camera fit is fine but
   the framing never uses the foreground; a slight lens offset + a closer default distance on
   short holes would help.
5. **No second mode** (time attack / shard rush / daily). Still the biggest "why keep playing"
   gap, and still untouched since R05.
6. **Difficulty unvalidated** — pars for holes 6-9 are still guesses.
7. **No music**; ambient pad + SFX only.
8. **The scorecard is plain**: a table with dashes. It should show stars, the shard sigils and
   a per-hole par-break colour code.
9. **Hole 1 is still free to sweep** — three shards on one straight line.
10. **The pin progress bar's gold end tick** still reads as a stray artefact (R06 item, again).

## History (earlier rounds, summarised)

### Iteration 10 (R06) — controls, camera and first-10-seconds feel
Honest REACHES readout (furthest point along the shot line, "PAST THE PIN" when you would sail
it); camera distance 11-16 → 7.6-13 with a 0.40 rad pitch ceiling so the sky never leaves the
frame; aim beads/rings made contrasty (NormalBlending, depthTest off, renderOrder 12); power
panel moved off the hint chip; instant grab feedback; regolith darkened; ball Fresnel rim shell;
Earth anchored to the live camera yaw; ghost label enlarged.

### Iteration 9 (R05) — full playthrough polish
Compact HUD message chip; bloom retuned; regolith fogged; camera floor so the hole is never
cropped; ball contact disc + tracking ring; shards became a −1 stroke mulligan (capped at one);
gear perks applied to shot, physics and preview; round-end totals; adaptive quality.

### Iteration 8 (R04) — collectible goal + unlockable gear
MOON SHARDS placed by a platform-tile search, pickup FX + persistence, sweep celebration, six
unlockable ball skins with their own trail hue, basalt horizon rocks, Earth rebuilt, sink beam.

### Iteration 7 (R03) — new content
Frost patch, bounce pad, gravity well, sweeper arm, linked wormholes; four new holes (nine
total, par 30); level select with best/stars/locks; a solo-hole result card.

### Iterations 1-6 — first build to art pass
Moon theme, windmill / loop / mover, audio and particles; lighting rig + bloom, sky/stars/Earth,
analytic camera fit, real shot preview; hit-stop / fov punch / squash; IBL, the Moon as real
ground, pastel turf + plated hulls, cup as a recessed well, confetti, redesigned HUD; stroke
budget, x-ray decor, per-hole framing solved analytically; localStorage best round + stars.
