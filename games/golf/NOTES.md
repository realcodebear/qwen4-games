# golf — NOTES

## Iteration 16 (R12 — ART DIRECTION / LIGHTING PASS)

Focus: visual quality. Nothing may look placeholder, flat or debug-like.

### The 10 worst things I saw at the start of this round (all from screenshots)
1. **Everything was one value.** Pale mint turf + pale cyan walls + pale lilac poles + grey-lilac
   regolith, all lit to near-white. The course did not read as the object of the picture.
2. **Bloom milk.** Every emissive was over threshold, so light masts and wall strips smeared into
   a screen-wide white haze; the right third of the frame was a white smear on most holes.
3. **No shadows / no depth.** hemi 0.52 + bounce 0.68 + env 0.62 filled every shadow in: props
   looked pasted onto the turf, the ball had no grounding.
4. **The regolith read as bubble-wrap concrete** — one narrow size distribution of soft rings,
   repeat 5, no ejecta, uniform albedo.
5. **The horizon was a hard cut-out**: bright plain ending on a circle edge against black sky.
6. **The Earth was a 90 px thumbnail** hidden behind the HUD card, not "a big pastel Earth".
7. **The aim line was a string of oversized cream pills** — 0.72 m planes with a thick opaque
   dark contour: bubbles, not a dotted line (this got worse, not better, in R11).
8. **Shard crystals were flat orange traffic cones**, 30% too big at the R11 camera distance and
   hiding the ball.
9. **HUD panels were opaque near-black slabs** stuck on the picture; the bottom control strip was
   a heavy dark bar; the power bar was a rainbow.
10. **Light-mast cones read as pale grey ghost triangles** hovering over the course.

### What changed
- **LIGHTING REBUILT FOR CONTRAST.** Exposure 1.14 -> 0.98; hemi 0.52 -> 0.30 (cooler sky, darker
  ground); bounce 0.68 -> 0.30; rim lights down ~35%; env intensity 0.62 -> 0.40. The key now
  actually casts a readable shadow and every pastel object has a dark side.
- **BLOOM RE-TUNED as a highlight-only effect**: strength 0.30 -> 0.58 with the threshold
  0.90 -> 1.12, radius 0.68 -> 0.60. Neon and the sun still glow; turf, hull and regolith no
  longer feed the haze. The white smear is gone.
- **GRADE DEEPENED**: lift 0.022 -> 0.009, saturation 1.12 -> 1.24, vignette 1.0 -> 1.15.
- **TURF IS NOW A REAL FAIRWAY**: base `#a8e9c6` -> `#6ed2a5`, mow bands and tonal drift given
  ~2x contrast, fibre speckle deepened. The cream ball and the pastel props pop off it.
- **NEW HORIZON SKYLINE.** Two procedural mountain rings (far pale, near dark, 220/170 segments,
  layered-sine + noise ridges) sit on the horizon at 216 m and 180 m. The plain no longer ends on
  a cut; there is a crater rim to look at. Fog also pulled in (54/232) and darkened.
- **REGOLITH REBUILT**: base `#8e8b9d` -> `#7c7889` with a darker crater floor / brighter rim,
  210 -> 620 craters on a power-law size distribution (many small pits, few basins), radial
  ejecta streaks on the big ones, repeat 5 -> 7. It reads as thrown, not stamped.
- **EARTH 1.7x** (0.125 -> 0.178 of the frustum) — it owns the sky band now and its terminator,
  clouds and atmosphere rim are legible. Still clear of the HUD.
- **AIM LINE REBUILT**: 0.72 m -> 0.40 m beads, spacing 0.44 m, hairline (not thick) dark
  contour with a wide soft glow, and the colour is 62% white with only a whisper of power tint.
  A hot dotted ribbon on turf, hull or regolith.
- **SHARDS**: 32% smaller, emissive 0.85 -> 0.35 with env 1.9 -> 2.6 and a cooler fresnel shell —
  an ice-gold gem instead of an orange cone; shaft opacity 0.8 -> 0.5 and stretched to reach the
  sigil at the new scale.
- **HUD IS FROSTED GLASS**: translucent gradient + `backdrop-filter: blur(14px) saturate(1.25)`,
  inner top highlight and a soft blue under-glow. Power bar rainbow -> mint/gold/coral with an
  inner highlight. Control strip is now a slim pill, not a bar. Light-mast cones 0.2 -> 0.11.

### Verified
Zero console errors on the menu, `#all`, `?rush`, `?aim`, `?sink`, `#hole8`, the scorecard modal,
tee-off, drag-aim and a full shot. Looked at 16 screenshots.

### Still weak (honest — the next round starts here)
1. **The near regolith still tiles.** Repeat 7 over a 460 m plain is better but a determined eye
   finds the ring pattern in the mid-ground. A second, larger-scale detail map (or a shader blend
   of two crater scales) is the real fix.
2. **The sky above the horizon is still empty** — flat navy + dots. The nebula blobs in the sky
   texture are almost never in frame at gameplay pitch. A visible aurora / milky band placed at
   the pitch the camera actually uses would fix it.
3. **The platform rim is a big flat bubblegum-pink slab** on the near side of every hole; it is
   the largest single area of untextured colour in the frame and wants plating/detail.
4. **Shards still read as cones** at distance — the bipyramid silhouette needs a waist or a
   rotated facet so it reads as a crystal in profile.
5. **The camera still crops the far end of long holes** (framingDist 5.2-8.0 m). Fine for play,
   but the establishing pull should briefly show the whole hole.
6. **No contact shadows on props** other than the shadow map; at grazing angles the pylons float.
7. **Hole 1 is still far too easy** (untouched all round) and pars 6-12 are still unvalidated.
8. **The onboarding pill can still land on the green** on tight holes.
9. **VFX are unchanged this round** — the impact/sink effects are fine but nothing new was added
   to reward the new look (e.g. turf dust kicked by the ball now that the turf is darker).
10. **Sound still does not react to the score.**

## Iteration 15 (R11 — CAMERA + WORLD BRIGHTNESS REWRITE)

Camera rewritten around the BALL: `framingDist()` = `5.4 + min(2.4, max(0, pinDist-3.5)*0.20)`
clamped to 5.2-8.0 m (was a 10-12 m analytic ball+pin fit that made the ball a 22 px speck), the
aim view looks up the lane with the ball in the lower third, a gold edge chevron tracks the pin
when it is off frame, the look-ahead falls back to the camera forward when orbiting with Q/E, and
the establishing pull was cut 2.4 s -> 1.7 s. It also relit the world from night to daylight
(fog `0x171433@30-152` -> `0x2c2852@48-250`, regolith base `#6a6779` -> `#8e8b9d`, env 0.42 ->
0.62) and broke the crater tiling up (repeat 9 -> 5). It fixed "the ball is a speck" and "two
thirds of the frame is black" — and over-corrected both, which is what R12 had to undo.

## History (earlier rounds, summarised)

### Iteration 14 (R10) — full playthrough polish
Ghost dot rebuilt as a comet, regolith first brightening, Earth always lit, aim line contrast,
end-card loop closed, scorecard par fixed, rift legibility, level select fits, camera cap 9.9 m.

### Iteration 13 (R09) — camera, hazard legibility, rush depth
Authored pitch honoured, lane angle x1.55, Earth anchored in screen space, the rift became real
geometry, vents became ground wind, rush clock economy + ranks + a top-5 board.

### Iteration 12 (R08) — new content
SHARD RUSH mode; JET VENT, ROGUE POD drifter and RIFT obstacles; holes 10-12 (par 43); moving-solid
collision; two-digit `#holeN`.

### Iteration 11 (R07) — art direction
Grade pass (chromatic aberration, S-curve, grain, vignette); shards as faceted crystals; arc-length
aim beads; light masts; regolith crater relief; mow bands.

### Iteration 10 (R06) — controls and the first ten seconds
Honest REACHES readout, camera distance/pitch ceilings, contrasty aim beads, ball Fresnel rim.

### Iteration 9 (R05) — full playthrough polish
Compact HUD, bloom retune, regolith fog, camera floor, ball contact disc, shards became a -1
stroke mulligan, gear perks, round totals, adaptive quality.

### Iteration 8 (R04) — collectible goal + unlockable gear
Moon shards placed by platform search, pickup FX and persistence, sweep celebration, six ball
skins, basalt horizon rocks, sink beam.

### Iterations 7 and earlier (R01-R03) — first build
Frost, bounce pad, gravity well, sweeper, wormholes; nine holes; level select with stars/locks;
moon theme, windmill/loop/mover, audio and particles; lighting rig + bloom, analytic camera fit,
real shot preview; hit-stop / fov punch / squash; IBL, pastel turf, recessed cup, confetti.
