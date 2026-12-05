## Round 22 (this round) — focus: VISUAL QUALITY & ART DIRECTION

### The 10 worst problems, all seen in my own shot.mjs screenshots
1. **THE TAN ROOF — six rounds of "the city is beige" and nobody found the cause.** Every
   albedo change (R20, R21) failed. The real culprit is in `addFire`: the burning-tower shells
   (`burn` additive orange, `soot` dark) are CLOSED boxes whose **top cap sits exactly at roof
   height**. The camera is always above the roof, so you were looking straight at an additive
   orange plate + a dark scorch plate painted over the burning rooftop. No albedo change could
   ever remove it.
2. **The fire light was a 62 m orange floodlight.** `PointLight(0xff6a1e, 40..300, 62, 1.25)` —
   soft decay over 62 m washed every neighbouring roof in flat orange. Second cause of #1.
3. **The street albedo was 0xd2ccc2 — near-WHITE tarmac.** With a cool street emissive on top it
   rendered as a bright mauve wash filling the bottom half of every frame, BRIGHTER than the
   roofs. The floor tier was the highest-value thing on screen.
4. **Aerial perspective was switched off.** Fog started at 190 m but the play area is ~150 m and
   the camera sits 33 m back, so every tower rendered at full contrast and the skyline was a flat
   cut-out pasted on the sky.
5. **No contact shadows anywhere.** Every tower was pasted onto a flat floor with zero AO, so the
   city read as cardboard cut-outs standing on a plane.
6. **The main rotor was invisible in every single screenshot** — four 0.30 m near-black strips over
   a lit roof are two pixels wide and gone. The airframe read as a floating red blob.
7. **The helicopter had no relationship with the ground.** No contact shadow, no downwash, nothing
   under the skids. It floated like a sprite.
8. **The score panel was a 196x66 EMPTY RECTANGLE** for the first ten seconds of every mission,
   dead centre of the frame — the most "debug box" thing on screen. The combo fuse inside it was
   `opacity:0` when idle, so the panel had no internal structure at all.
9. **Objective markers were bare 16 px diamonds with unbacked floating text** — debug waypoints,
   not a targeting system. Nothing tied the label to the target.
10. **The airframe was flat colour on a smooth sphere** — no panel lines, no rivets, no hatches,
    no wear — plus a near-white cream belly that read as a painted-on swoosh.

### What I changed
- **OPEN-BOX burning shells** (`burnGeo` now drops the +y/-y caps from the index buffer). This
  single change is the biggest art-direction win in the game's history: the burning rooftop went
  from a flat tan plate to a dark roof with the fire lighting it.
- **Fire light pool re-physicalised**: range 62 -> 26 m, decay 1.25 -> 2.0, intensity 40+260h ->
  26+150h, colour 0xff6a1e -> 0xff7a2e. The fire is now a light SOURCE with falloff, not paint.
- **THE TAN FIX in the grade.** The split-tone ramp ran `smoothstep(0.10,0.78,l)` at
  `hi=vec3(1.10,0.99,0.86)` — i.e. EVERY mid-tone in the city got +10% red / -14% blue. That is
  why six rounds of albedo work never stuck: the grade repainted it all tan. Now
  `smoothstep(0.26,0.92,l)`, `hi=vec3(1.055,0.995,0.925)`, warm 0.72 -> 0.60, sat 1.22 -> 1.14.
  Only real highlights (fire, lit windows, sunlit concrete) go amber now.
- **Key light desaturated**: `lerp(0xffeede, 0.52 -> 0.66)`, intensity `si*2.55 -> si*2.30`. The
  scene colour now comes from the sky and the cool fills, not from painting everything orange.
- **Fog 190/690 -> 52/430** (and the smoke-bank fog sweep retuned to match). Real depth: near
  towers crisp, far towers sinking into the sky colour.
- **Street albedo 0xd2ccc2 -> 0x8b8781**, pavement 0x8f8b84 -> 0x6e6a64, all six LOT tones and all
  six ROOF_TONES now cool dark grey (every warm tone removed) with the kerb band lifted back to
  0x7c7871 so the street grid still reads.
- **Contact shadows**: a new instanced AO blob under every tower (`aoTex`, one InstancedMesh).
- **Rotor reads**: blades 0.30 -> 0.46 m chord in mid grey with a bright leading edge and cream
  tip bands; the rotor disc is now TWO layers (faint additive sheen + a dark blade-strike ring at
  normal blending) and both counter-rotate.
- **Heli ground contact**: a soft dark pool on the surface below that shrinks and sharpens as you
  come down, offset away from the sun, plus a **rotor downwash dust ring** kicked off the roof
  when you are within ~22 m of it.
- **Airframe skin**: a new procedural `heliSkinTex()` (panel seams, rivet lines, access hatches,
  soot streaking aft of the exhausts, grime in the lower half) mapped onto red / dark red / cream;
  cream 0xd9d2c4 -> 0xa89f90 so it stops reading as a toy swoosh.
- **Roof structure**: every roof now has a recessed darker deck inside a lighter walkway border
  and a faded painted access line on the big ones, so a roof is never a blank plate.
- **HUD**: the score panel is a tight horizontal strip (caption + number on one baseline, the
  combo label/fuse/bar always visible and dimmed when idle). The mission panel is ~25% shorter
  with smaller chips. Markers are now designed targeting reticles: a bracketed lozenge with a hot
  core, a hairline stem, and a dark pill label (all seven marker variants rebuilt, no more
  `clip-path` polygons fighting the new shape).
- **Fire ground glow** shrunk again to a tight 2.0-4.2 m core pool at 0.10-0.22 alpha — the last
  of the "orange saucer".

### Verified this round (screenshots, not guesses)
Title -> select -> mission 1 -> warp onto a blaze -> soak bar with the new "SPRAY IT" reticle ->
CITY SAVED panel with the rank/star/bonus breakdown. Zero console errors on every run.

### Still weak (start the next round here)
- **The city may now be TOO cool/monochrome at altitude.** The near and mid towers are all a
  similar dark blue-grey. The fire pops brilliantly, but the skyline itself needs a little value
  and hue variety back — probably by lightening the FACADE tones (which were never the problem)
  and letting the roofs stay dark, so the towers read against the floor instead of against each
  other. Check the night palettes (`blue`, `laststand`) especially: they may now be too dark.
- **The water jet is still the weakest thing on screen.** Straight vertical column, no ballistic
  arc, no impact burst, no steam wall. Seventh round in a row this is the top game-feel gap.
- **The rotor now reads but the blades look "spidery"** — thin light lines. A wider, darker blade
  with a stronger disc would sell it better.
- **The chem plant is still a 2.7 m prop** — sixth round in a row.
- **The drone is still the weakest enemy read**; the promised off-screen edge arrow was never built.
- **Missions 2-20 have still never been flown by a human.**
- **No music, no heat shimmer**, and the lose screen still hides the city.
