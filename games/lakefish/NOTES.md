# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast at a marked target, watch the shadow
approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron, chum your own line. Land it -> it thrashes
in the net while the weigh-in card pays out. 21 trips, 15 species, 5 lures, endless session.

## Rounds 1-16 (compressed)
- **R1 feel:** rod with a real reel + bend, per-state camera, readable fight, line durability,
  guaranteed biter, slow-mo catch. **R2 art:** procedural sky, water, bloom/grade, instanced
  trees, per-species models. **R3 content:** trips incl. ENDLESS, the HERON, WEED snags, trophy
  shelf, touch input. **R4 fun:** hookset graded PERFECT/GOOD/LATE, combo, THE RUN, deep-water
  casts pay, real silhouettes, personal bests.
- **R5-6:** the duel became a real duel, hard camera cut per state, click-while-waiting is a
  TWITCH, a SHADOW meter, 3 lines per trip. **R7 art:** water shader, golden-hour sun + rim
  light, glare pass, cabin/campfire/shrubs/mist, pier props. **R8:** camera snap on hook,
  difficulty pass, lure choices, HUD console.
- **R9:** fight heading from the camera, lane clamped off the pier, the catch became a scene,
  surge telegraph, heron framing, music pad. **R10:** fight pacing, cast target made real,
  STRIKE camera, fight console with red zone, popup stacking, level-select polish.
- **R11 bugs/camera:** fish kept out of the pier/lens, hookset ring, LINES row, surges take line
  even when released. **R12 art direction:** water shader rewritten, all palettes repainted,
  fish rebuilt with painted skin maps + fin membranes + eyes, hairline line, forest wall.
- **R13 content:** Mirror Carp DIVES, Mud Lurker AMBUSHES, Glass Darter, CHUM (E), RISING WATER
  bonus, the DIVE that inverts the duel, `set` goal type, trips 18-21.
- **R14 goals/readability:** BONUS objective on every trip (+400, saved), visible rises, duel
  camera re-centred, angler repainted rust, level select rebuilt, HUD spacing.
- **R15 polish:** angler rebuilt as a person, the fight camera became a FIXED anchor, the tension
  gauge rewritten (scale on the TRACK + needle + live number), level-select grid spacing, the
  trophy close-up moved side-on, `#demo` actually plays, ENTER on every panel.
- **R16 bugs/camera/feel:** fixed a hard `S is not defined` crash in the fight, made the hooked
  fish visible (foam wake + bold silhouette), the aim guide is now always on in `ready`, ready
  camera pulled over the shoulder, popups capped at two and moved to a left lane, gauge number
  in a dark pill, a real landing net at the world point the fish lands, ripples softened,
  ROD_BACK cut.

## Round 17 (this round) — ART DIRECTION PASS
### The 10 worst problems, seen in screenshots (title, select, ready, charge, wait, fight x3,
### land, weigh-in card, win panel, trip 5 storm, trip 4 night, 2x 30 s bot runs)
1. **The shore foam was a rendering bug, not foam.** The foam belt was 9 m wide at r=44..53
   with 1.6x noise, and the pier sits ON that ring — so every frame had two or three huge soft
   white blobs painted over the foreground water. This was the single ugliest thing in the game.
2. **Storm whitecaps were flat white sheets.** `caps` fired on ANY crest above 0.30 and the
   storm runs at amp 1.95, so trip 5's lake was half plain white.
3. **The water body colour was two huge low-frequency noises** (22 m and 52 m features) mixed
   at full strength: big pale blotches, no depth ramp, no readable "deep lake".
4. **The sky was a bare 3-stop gradient** with a blown-out white coin. No horizon glow band, no
   sun-side falloff, clouds had no underside, and the dome under the horizon was bright orange.
5. **The forest was a picket fence of mid-sage cones.** One value, no depth, no shadow read —
   the horizon looked like toys.
6. **Every fish rendered as the same silver pancake.** metalness .22 + a grey emissive lift +
   a cool fill light meant the painted species skin never showed, and facing the low sun the
   fish was pure backlight.
7. **The HUD top row was four disconnected chips** with dead space; the timer was a big empty
   box and "0 pts" was tiny in its own box. No labels, no unity.
8. **The power/tension gauges were raw rainbow gradients** with tick marks — debug-looking,
   and at 94 % power the whole bar read as one beige wash.
9. **The coaching line was a grey lozenge parked over the middle of the lake**, on top of the
   water you were aiming at, and the popup lane (y>=186) collided with the new wide top plate.
10. **The grade lifted everything and bloom was 0.6 @ 0.82**, so no pixel was dark, the sun was
    a white hole and the whole upper frame was haze. The wind-up rod also stood out of frame.

### What I changed
- **Water rewritten (colour + foam).** The body is now a clean depth ramp (deep indigo -> teal
  shelf) with a subtle 8-14 m weed/depth mottle instead of 22 m blotches. The foam is a thin
  2 m lace that LAPS on the swell plus a wet-line highlight; the storm caps are a broken lace
  on the top ~15 % of the wave only. Reflection capped at 0.44 and the water is fully opaque,
  so the orange sky dome can no longer bleed through.
- **Sky rewritten.** A real horizon glow band that is brightest under the sun and fades along
  the arc, a cool counter-glow opposite it, a tighter 3-lobe sun (halo / inner glow / disc) and
  clouds with a lit crown and a heavy dark underside. The dome below the horizon is now dark.
- **The grade is a real S-curve**: midtone deepen, smoothstep contrast at 0.55, +16 % saturation,
  warm highlights / cool shadows, vignette 1.15. Bloom is now a tight 0.34 @ 0.94 sparkle pass.
- **The forest got depth**: darker, cooler, wider hue spread, and a value falloff with distance
  so the back rows sink into the haze.
- **Fish are dielectric now** (metalness .05, roughness .46, no emissive lift) so the painted
  skin carries the species colour, plus a new warm `catchLight` that follows the hooked fish and
  flares for the weigh-in — the duel and the trophy shot are no longer played in backlight.
- **HUD top row is ONE instrument plate**: a single lacquered panel with hairline dividers, a
  small amber caption (TRIP / GOAL / TIME / SCORE) over every value, the timer given real width
  and a warm glow, and a fixed min-width per cell so nothing jumps.
- **Gauges redesigned**: the track is four discrete zones (green / amber / orange / red)
  separated by hairlines, the fill is a light wash that leaves the zone colours readable, and
  the needle + dark number pill still mark the live value.
- **Layout**: the coaching line moved to a bottom-anchored caption above the control strip with
  an amber left rule; the popup lane now starts at y 214, clear of the wide top plate; LINES /
  SHADOW / FRENZY were re-stacked under the new plate; the level-select grid fades out at the
  fold so the clipped row reads as "scroll for more".
- **Panels and title**: the result/title panels carry the sunset (warm top edge, cool body,
  amber bloom behind the heading) and LAKEFISH is a gradient-clipped word with a drop glow.
- **ROD_BACK 0.30 -> -0.42**: the wind-up is a readable diagonal instead of a flagpole leaving
  the frame. Storm palette lifted (exposure 1.10, brighter amb/deep/shallow) so trip 5 is moody
  rather than black.

### Still weak (start next round here)
- **The near water is still a bit flat/milky** in the lower right of the ready shot: the fine
  ripple detail fades out too early near the lens, so the foreground has no sparkle. Give the
  capillary octave more reach and a stronger glitter response close up.
- **The pier is a large empty brown wedge** in the bottom-left of every play shot. It needs
  props (crate, tackle box, rod rest, coiled rope in the light) and a wet sheen, or the camera
  needs to lose a third of that deck.
- **The leap camera is still the worst shot in the game** — the landed fish arcs over the
  angler's head against the sun. It has never been re-framed.
- **The wait is still one button.** No wind drift, no way to steer the lure toward a rise;
  5-8 s of nothing with a 6 px bobber. The biggest gameplay hole left.
- **No per-species fight personalities** — every fish runs the same surge/run/dive script.
- **The hint line goes stale**: "DEEP WATER — trophy species bite out here" survives from the
  charge into the wait (`update._deepHint` is only written in the charge branch).
- **The night sky shows almost no stars** at the default camera pitch, and the mist sprites are
  still faint grey lozenges over the far water at dawn.
- **The trees are still cones.** They read much better now, but a third silhouette (a bare
  dead snag, a drooping spruce) would fix the last of the "toy" feel.
- **Star thresholds for trips 18-21 have never been traced** and the +400 bonus shifts them.
- **No records/stats screen**; the rise leaper is still a dark ellipsoid.
