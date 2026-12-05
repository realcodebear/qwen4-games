# Lakefish — notes (marathon 25)

## Pitch
**Hook:** an angler on a wooden dock at golden hour on Glasswater Lake. Hold to charge a cast,
watch the bobber land, wait — then a fish STRIKES and you have ~1 s to click. The fight is a
tension-duel: hold to reel while the fish is calm, ease off the instant it surges (red bar, rod
bends, line vibrates) or the LINE frays and snaps. Land it and it leaps into your hands.
**Loop:** cast → wait/strike → tension fight → catch card + sparkles → trip goal ticks.
6 trips with goals, timers, 1-3 stars, best scores, unlocks, `#all`, `#lvlN`, `#demo` bot.
Night-lantern level, storm level, a rare Golden Koi that darts off if you rush it.

## Round 1 (bug / control / camera / feel) — summary
Rod rebuilt with a bent tip + real reel; whole camera rewritten per state; fight became
readable (calm → **warn telegraph** → surge, plus a LINE durability bar and a REEL progress bar
instead of an instant snap); fish made visible through the water (shadow blobs, surface-skimming,
emissive); water moiré killed; a guaranteed biter is picked the moment the lure lands; the catch
got a slow-motion leap + weigh-in card; lantern/boat props rebuilt; strike telegraph reworked;
storm rain moved into the frustum. Verified winnable end-to-end.

## Round 2 (art direction / visual quality) — this round
The 10 worst problems I saw, harshly, by playing 12+ screenshots:

1. **The water was a flat gradient soup.** No visible waves at all — a 560 m plane with 4.7 m
   quads could only hold a smear. Brown/tan horizontal bands, one giant blurry white sun column,
   it read like wet marble or brushed metal, and it was ~60 % of the screen.
2. **The sky was two flat colours and one blurry white blob.** No sun disc, no cloud shaping, no
   stars at night, no horizon haze. Nothing glowed because there was no post-processing.
3. **The hills were literally flat solid-colour triangles** (MeshBasicMaterial cones) — pure
   placeholder — and the trees were unshaded black paper cones with zero variation.
4. **The shoreline was a hard band of two rings** (olive grass + tan sand) with a visible seam
   where the water plane ended. No reeds, rocks or lily pads: the lake had no edge life.
5. **Fish were invisible blobs / blue blimps.** A navy lozenge with a black dot; during the fight
   the fish hung in mid-air detached from the bobber and the line ran off-screen to a corner.
6. **The fight camera threw the angler away.** You never saw the rod, the pier or the line — just
   "a random fish in a void". Flagged as weak in round 1 and still not fixed.
7. **The cast preview was a string of white debug dots** that flew off the top of the screen into
   the sky, with a tiny landing ring lost on the horizon.
8. **The HUD was generic dark rounded chips** with flat gradient bars, a big grey timer box and
   tiny grey helper text jammed against the bottom edge. No visual identity at all.
9. **Everything was over-exposed** once the new sky went in: blown-out white lake, purple sky,
   orange-rimmed trees.
10. **The bobber and fish scale were wrong** — the bobber was a red bollard filling 1/6 of the
    screen at close range, and the rebuilt fish came out 3× the bobber with boxy protruding bars.

### What I changed
- **Water rewritten from scratch.** 150 m / 220×220 grid (0.7 m quads) with 5 real wave octaves in
  the *vertex* shader + analytic gradients, so there is actual geometric swell; fine scrolling
  value-noise ripple normals faded by distance; **a true reflection of the procedural sky** (the
  same `skyColor()` GLSL is shared by the dome and the water, so clouds and the sunset mirror in
  the lake); Schlick fresnel; subsurface glow on crests; a fine-normal glitter path that sparkles
  instead of smearing; a noise-driven **shore foam ring**; and a horizon melt into the sky colour.
- **Sky rewritten as a shader**: 3-stop gradient (zenith / violet mid / amber horizon), horizon
  haze, a real sun/moon disc with bloom, **procedural fbm clouds** on a plane above the lake with
  a sun-side rim light, and **round twinkling stars** at night (the first attempt drew white
  squares — fixed with a per-cell radial falloff). Sprite sun and sprite clouds deleted.
- **Post-processing**: EffectComposer + UnrealBloomPass + a custom grade pass (S-curve contrast,
  warm-highlight / cool-shadow split tone, vignette, film grain to kill gradient banding) +
  OutputPass. Bloom strength is per-palette.
- **Hills rebuilt** as three depth layers of extruded ridge silhouettes (ridged-noise skyline,
  tapered ends, vertical gradient fading into the haze) — no more party hats, no more hard
  vertical cut (that was the sky dome radius clipping the far ridges; dome 380 → 520).
- **Trees rebuilt**: three-tier fir geometry merged into one InstancedMesh with per-instance HSL
  colour variation and flat shading.
- **Shoreline dressed**: 54 instanced rocks, ~340 reeds and 26 lily pads scattered around the
  lake ring, all with colour variation.
- **Fish models rebuilt per species** — ellipsoid body + pale belly, conical snout, forked
  caudal fin, dorsal / anal / pectoral fins on a ribbed canvas fin texture, gill plate, eye with
  a sclera + pupil, plus species extras: catfish **whiskers**, perch **vertical bars**, bass and
  koi **spot markings** (koi keeps its emissive glow).
- **Fight camera rewritten as an over-the-angler 3/4**: fixed shoulder position that dollies in as
  the fish comes to the pier. You now see the bent rod, the arcing line, the bobber and the fish
  in one frame. This is the single biggest feel improvement of the round.
- **Cast preview**: low amber arc that stays over the water with pulsing scale/opacity and a much
  larger landing ring.
- **Palette + lighting retune**: richer dusk (deep blue → violet → amber), new warm `rim` light,
  per-palette grass/sand/hill/foam colours, exposure brought down from 1.05 to 0.80-0.95 after the
  first pass blew out, reflection strength capped so the lake keeps its deep teal body.
- **HUD art pass**: notched "instrument panel" chips (clip-path cut corners, top highlight,
  inner shadow), segmented power/tension bar with tick notches and a glow, thinner recessed
  sub-bars, Georgia serif timer.

Verified: zero console errors on every level, `#all`, win and lose panels; the `#demo`-style bot
reaches 2/3 fish and 294 pts on level 1 in 40 s of play.

## Still weak (start next round here)
- **The day water is still too orange.** It is a beautiful sunset mirror but the deep teal body
  barely shows; it needs more blue in the troughs and a slightly cooler zenith so the lake reads
  as water and not as lava.
- **The dock and the angler are the weakest models left.** The deck is 4 flat stripes of canvas
  texture, the planks have no gaps/nails/weathering, the angler is capsules and spheres with no
  vest, no tackle box, no face. Against the new sky they look unfinished.
- **The reeds read as thin dark sticks** at distance — they need to be shorter, denser, in
  clumps, and they should sway.
- **No underwater depth at all.** The lake bed is a dark disc; there is no visible shallows
  gradient, no god rays, no submerged logs, so the lake feels like a painted sheet.
- **Fight VFX are thin.** The surge is a small spray burst; there is no water wake trailing the
  fish, no line hum, no rod-shake, no screen-edge red pulse during a surge.
- **The catch card is a plain dark rectangle.** It should be a paper weigh-in tag with a drawn
  fish silhouette of the species you just caught.
- **No touch input** (carried over from round 1) and **audio is still untested by ear**.
- **Levels 4-6 have never been won by the bot**; difficulty past level 3 is still guesswork.
- **The win/lose panels are unchanged** — same generic dark box as the rest of the old UI.
