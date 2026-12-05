# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (BULLSEYE = dead centre = 3x, PERFECT = 2x, 5 perfect in a row = free OVERDRIVE),
BURN the jet pack for 2x points, ride AIR DASH pads, grab coins, dodge crows / storms / whirlwinds /
drones / lasers / SLAM GATES, pop the chute, stick the bullseye on the beacon pad.
18 drops + SKY RUN + CHAIN. 6 BIOMES. Every drop also carries 2-3 live BONUS OBJECTIVES.
1-3 stars + S/A/B/C rank + GOLD/SILVER/BRONZE medal, 4 suits, endless top-3 leaderboard,
`#all` unlocks all (`#slam` also forces shutter gates).

## Round 17 — focus: VISUAL QUALITY AND ART DIRECTION. The world stopped being a tablecloth.

### The 10 worst problems in this round (12 shots: menu, select, first 10 s, mid-drop, finale,
### the win panel, and a late level in the storm biome)
1. THE GROUND WAS ONE FLAT QUAD. Nine rounds blamed the texture, the fog and the camera. It was
   simpler: no relief at all. No silhouette, no slope shading, no horizon break — so no matter how
   good the field art got, the world read as a map on a table.
2. THE FARMLAND WAS BLEACHED. 16 field colours all inside L 58-78 %, under a 2.35 sun and ACES.
   Every review frame was milky sage.
3. FOG NEAR (620 m) WAS ALWAYS IN FRONT OF THE GROUND. The camera sits 400-1900 m ABOVE the field,
   so every ground pixel in the game took haze. This is the real cause of the flat watercolour,
   not the texture, the tiles or anisotropy.
4. THE HORIZON WAS A STACK OF PALE PAPER STRIPS. The ranges stood 150-470 m tall, i.e. far BELOW
   the horizon line from a camera 850 m up, and their colour ramp started at 8 % ridge / 92 % haze.
5. THE MID-FIELD WAS AN EMPTY PALE BAND. The village stopped at 1050 m, so 1050-4000 m — the dead
   centre of every frame — had nothing in it at all.
6. THE HUD WAS SIX CREAM PAPER CARDS WITH 3 px NAVY BORDERS AND HARD DROP SHADOWS, three different
   widths, over a bright sky. Cream is right for the menu and the result card; in flight it read as
   a stack of sticky notes, and the yellow gradient altitude stick read as a debug bar.
7. THE FLOATS WERE 380 px OPAQUE BLACK PLATES. Rounds 15/16 made every score pop a navy brick that
   covered the hero AND the next gate for a second, in every frame.
8. THE LANDING CINEMATIC LERPED IN AT 4.5/s, so the first second was the chase rig flying THROUGH
   the pad — a wall of coral rings with the arm clipped off the bottom edge.
9. THE CONFETTI WAS 220 soft sprites at size 1.2-1.9 right at the cinematic lens — the last image
   of the game was a cloud of blurry coloured bubbles (gl_PointSize was never clamped).
10. NO GRADE AT ALL: no vignette, no colour shaping, everything at one value edge to edge.

### What I changed
- TERRAIN. The ground is a 200x200 displaced heightfield: four octaves of value noise, a smooth
  flat valley floor kept around the landing pad, and per-vertex tinting from height + slope + aspect
  + a 1650 m macro mottle. The separate multiply-blend macro sheet is gone (its job is the mottle,
  and it was floating a flat plane through the new hills). Every ground prop — conifers, broadleaves,
  barns, roofs, hay bales, turbines — now SAMPLES terrainH(), so nothing floats or sinks.
- MOUNTAINS. terrainH() adds a range from 2.6 km out (amplitude 1250 m, deliberately taller than
  the camera altitude or the peaks never break the horizon line). Lit, shaded and hazed by depth.
  The four unlit paper ridge rings are replaced by TWO real backdrop ranges at 4.3 and 8.2 km,
  760-1620 m tall, ramp starting at 34 % ridge colour instead of 8 %.
- FOG IS ALTITUDE-DRIVEN. near = max(900, camera.y*1.05) every frame, far = near+4200. The field
  under you is crisp; the distance still dissolves.
- HAZE IS NOT WHITE. fog colour = biome fog lerped 50 % toward its own mid sky and scaled 0.9, and
  the SAME colour is pushed into the sky shader horizon band, so the join stays seamless.
- PALETTE. Field colours re-spread over L 30-68 % (deep pasture to dry straw) with hue doing the
  variety; base fill, mottling and woodland darkened to match. Sun 2.35 -> 2.07, hemi x0.72,
  exposure 1.06 -> 0.98.
- SCENERY DENSITY. Conifers 320 -> 620, broadleaves 230 -> 440, placed in CLUMPS out to 3 km, so
  the middle field has woodland instead of an empty band.
- HUD REWRITE. Every in-flight widget is now one material: smoked glass, hairline cyan rim,
  backdrop blur, coral/mint/amber accents, one 214 px column (the score chip was 120 px). All the
  dark-on-cream type colours became the light equivalents.
- FLOATS. No plate. Bright saturated fill under a 5 px -webkit-text-stroke with paint-order:stroke
  — legible on sky, cloud or grass and it covers almost nothing. Dim float colours brightened.
- LANDING. gl_PointSize clamped to 30 px everywhere; confetti is smaller, faster, thrown wider;
  the cinematic rig is 27 m out / 10.5 m up and eases in at 9/s instead of 4.5/s.
- GRADE. A permanent radial vignette + faint warm centre lift (#grade) behind the HUD. Bloom stays
  OFF on purpose (round 11: a sunlit cartoon sky is already over the threshold).

### Still weak (start the next round here)
- THE MOUNTAIN SILHOUETTES ARE SOFT. At 120 m per terrain quad the peaks are smooth lumps and the
  two backdrop ranges are still fairly pale against the sky. A third, darker, nearer range and a
  snow-line tint on the peaks would finish the horizon.
- THE STORM / ICE / DUSK BIOMES HAVE NOT BEEN LOOKED AT SINCE THE TERRAIN CHANGE. Only green was
  reviewed this round. The storm frame is very dark and the grey cloud lobes read lumpy.
- NO TOUCH / NARROW-VIEWPORT PASS, ever. NO AUDIO VERIFICATION AT ALL (17 rounds).
- SKY RUN and CHAIN have never been seen end to end with any of this code.
- THE GATES THEMSELVES WERE NOT TOUCHED. Thin coral torus + membrane; the "next" gate does not read
  strongly enough at 300 m and passed gates do not fade to a cool colour. This is the obvious next
  visual target.
- THE HERO IS STILL A SMALL DARK BLOB against a bright sky — no rim light, no separation.
- ASSIST MIGHT BE TOO STRONG (round 16 worry, unmeasured since). OBJECTIVE THRESHOLDS ARE GUESSES.
- THE MENU KEY ART IS STILL ABSTRACT and the card has dead space under the buttons.
- 60 fps is UNPROVEN with 200x200 terrain + 1060 trees. F toggles the frame readout; nobody has run it.

### Rounds 1-16, still true
- `shock()` is camera-facing and must NOT be used for anything on the ground (use `dustRing`).
- Keep `window.__dbg()` — the follow bot needs `nscr`, `pad`, `chute`, `ended`.
- There are two `.float` CSS rules historically; the SECOND one wins (round 17 replaced the second).
- The OFF-LINE warning must stay driven by the aim point and must not fire before the 1.6 s grace.
- The level cards need `#lvcards .lv` nth-child, not hard-coded pixels.
- Round 16 pacing is the baseline: fall x1.42, ~40 s drops, gate every 1.25 s, lateral 34 m/s.
- Round 16 aim reticle + tether, default aim = next gate, camera near 5, launch intro, scarf trail
  at ~40 degrees — all still in place and still wanted.
