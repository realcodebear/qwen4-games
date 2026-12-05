# Harvest Day - round notes

## Earlier rounds (condensed)
- R1 rules/feel: start screen, fences, collisions, mud, wheat rebuild, grain economy,
  barn guidance, minimap, day timer + ranks, driving feel, audio, camera.
- R2/R4 art + campaign: ACES + bloom, skies, mountains/clouds/pond/windmill, glass HUD;
  level shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups.
- R5-R7 world: slim stalks, bigger plots, neighbour farms + hedgerows, camera rebuilt,
  tilled soil texture, steering authority, GL-point dust pool.
- R8-R11 content: crows, night stage + headlights + fireflies, 16 levels, windrow mounds,
  real sheaf models, cut milestones, drill rows, medal chips.
- R12-R13 grade: crop regraded twice, real time-of-day tinting, sky rewritten, overview
  became an angled drone shot, cumulus clouds, contact shadows, HUD tightened.
- R14-R15 juice + grade: cut VFX rebuilt, off-field boundary fixed, unload tower + camera,
  HUD restructured, end-game pressure, dust/chaff darkened, grain ears stopped shadowing.
- R16 bugs/feel: crop regraded twice, drill rows structural, three-quarter chase rig,
  delivery rebuilt as a moment, ragged plot fringe, intro-cutting bug fixed.
- R17 art direction: canopy floor quad per cell, lighting rebalanced + warm rim light,
  sky gradient rewritten, pasture rebuilt, follow rig in polar space, bloom threshold up.
- R18 content: TUMBLEWEEDS, THE RIVAL FARM (clone combine, race bar, OVERTAKE banner),
  levels 17-21.  R19 fun/depth: BONUS CONTRACTS (two side goals per field, live HUD block).
- R20 layout + rig: start screen rebuilt for 720p, chase rig lowered, hero light +
  per-panel emissive, crop AO ramp lifted, 60 fps restored.
- R21 THE CROP REBUILD: crossed vertical cards with a painted 34-blade canvas texture.
- R22 art direction pass: chaff slivers, sunset split warm/cool, barn pitched roof,
  HUD re-skinned as barn wood, menus re-skinned.
- R23 content: SUPPLY CRATES, BLITZ score-attack, HEXAGON field, fields 22-26.
- R24 THE STORM: moving rain cell that LODGES the crop (tipped, wet khaki, 45% fill),
  telegraphed on HUD + minimap, grip loss + wind shove, slanted rain, bolt + thunder.
- R25 perf + polish: windrow rebuild (1.16 M -> 150 k tris/frame), pale stubble,
  adaptive resolution, `window.__dbg()`.
- R26 bugs/feel: the first 2 s of frozen input removed, chase rig rebuilt around the
  header, overview became a tactical drone, beacon rebuilt, night made playable,
  REAL pause (Esc), honest "can the crop still pay the tonnage?" readout, controls
  documented.

## Round 27 (this round) - focus: visual quality and art direction
Played ~22 PNGs: menu, the first seconds of level 1, follow / overview / cinematic,
mid-cut, day / sunset / night, level 16 and 29 cards, pause.

### The 10 worst problems (all seen in the screenshots)
1. **The sky had no blue anywhere.** The gameplay camera only sees the lowest ~12
   degrees of the dome, and the gradient (pow 0.40) plus THREE wide haze bands put
   the entire play sky in the milky horizon colour. Every day frame was a grey-white
   sheet over a gold field - the classic flat, un-art-directed look.
2. **The mountains were flat paper triangles.** Two rings of instanced 7-sided cones,
   one colour each, hard polygon edges, no atmosphere. The most obviously placeholder
   thing in every frame.
3. **The field read as a mustard carpet.** The 3.4-unit canopy floor quad was a bright
   gold sheet under every cell, so the visible surface was mostly floor and the painted
   blades were dark silhouettes stuck on top of it. No depth, no shading in the crop.
4. **Sunset turned the wheat to brown mud.** The crop's own emissive at golden hour was
   0x2e1a02 - almost black - so under the warm tint the whole plot went khaki-brown.
5. **Clouds were paper cut-outs.** One flat white emissive material for every puff, so
   a cumulus had no lit crown and no shaded belly.
6. **HUD type was too small to read at 720p** (11.5 px rows, 8.5 px labels) and the
   primary objective did not read as the hero of the panel.
7. **The haze band at the horizon was bleached white** in daylight, which cut the field
   off from the sky with a hard grey seam.
8. **Distant scenery had no aerial perspective** - the fog range (420-1250) meant the
   ridges and farmland were barely fogged, so depth cues came from nothing.
9. **The night sky and the horizon were the same flat blue** as day, just darker.
10. **The crop's base-to-tip vertex ramp started at 0.66**, so 90% of the visible plant
    surface was in shadow and the canopy mass read dark.

### What changed
- **SKY REWRITTEN.** Steeper gradient (blue arrives by ~8 degrees up), a second deeper
  zenith band, ONE tight warm dust band hugging the horizon instead of three wide ones,
  a stronger sun-side wash, and real two-octave cirrus veils in the upper sky. Day
  horizon desaturated (0xa9d6f2) and the fog pulled in to 300-1050 so distance now
  actually hazes.
- **THE HORIZON IS NEW GEOMETRY.** Two continuous RIDGE SILHOUETTES (240/220 segments
  swept around the farm, layered |sin| peaks, 480 triangles each) drawn with an unlit
  vertex-coloured material: hazy at the foot, rocky at the crest, `fog:false` and
  re-tinted per sky by `applyRidgeTint()`. Day = blue-grey range + green foothills,
  sunset = warm violet, night = near-black blue. The cones are gone. (They must stay
  inside the 700-unit sky dome or the dome paints over them.)
- **CROP REGRADE #5 - the floor stopped being the picture.** The understory quad is a
  2.3-unit shaded amber (L 0.315, no bright gold), the card ramp starts at 0.84 instead
  of 0.66, and the instance colour is a step brighter and more saturated. Gaps now go
  into shadow, blades stay gold, and the canopy has depth in both the chase and the
  drone view (checked both).
- **SUNSET CROP FIXED.** Emissive 0x2e1a02 -> 0x5a3408 (night 0x120c02 -> 0x1e1606,
  day 0x0a0600 -> 0x120c02). The plot stays gold at golden hour.
- **CLOUDS GIVE VOLUME.** Three tones by puff height - lit crown, mid body, cool shaded
  belly - all three re-tinted by the sky.
- **HUD LEGIBILITY.** Row type 11.5 -> 12.5 px, labels 8.5 -> 9.5 px and lighter, so the
  goal, tank and timer read at a glance on a 720p frame.

### Verified
Zero console errors on every run: fresh load with no `#all` (start -> drive -> steer ->
cinematic -> Esc pause), `#all`, level 1 driven and cut, day / sunset / night, overview,
the level-select grid, level 16 and 29. 60 fps (51-62 in the night + cinematic shots).

### Still weak (start the next round here)
- **The canopy is still noisy at close range.** The painted blade texture has a hard
  alpha edge and no mipmaps, so up close the cards look like scattered hairs; a second,
  lower "inner" card layer or a softer alphaTest would fix it.
- **The cut swath still barely reads from the cab.** The windrow is pale straw on pale
  stubble on gold; the difference is ~8% in value. A darker tilled strip UNDER the
  windrow would make every pass legible.
- **The header still does not read while cutting** (open since R26): the reel is level
  with a 2.4-tall canopy. Needs CARD_H down or the header up.
- **The neighbour pasture is still flat felt green** with a razor-sharp seam to the
  headland; it needs texture variation and a soft transition strip.
- **Grain particles are still small opaque boxes** and read as confetti up close.
- **Draw calls 600-800**; merging the static world (fence, bales, trees, hedges) is
  still the big perf win nobody has taken.
- **Auto drive still ignores crates, blitz and the storm** (open since R24).
- **The bolt is a straight-ish white pole** with no ground light (open since R24).
- **Balance is still unplaytested by a human**, and sound has never been heard (headless).
