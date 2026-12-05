# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast (distance decides WHAT bites), watch the
shadow approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron. Land it → combo, records, stars.
13 trips, 10 species, endless Moonlight Session.

## Rounds 1-4 (compressed)
- **R1 feel/camera:** rod with a real reel + bend, per-state camera, readable fight
  (calm→warn→surge), line durability instead of insta-snap, guaranteed biter, slow-mo catch.
- **R2 art:** procedural sky shader, rewritten water (swell + reflection + fresnel), bloom/grade
  post, instanced trees, shoreline dressing, per-species fish models, instrument-panel HUD.
- **R3 content:** 5 new species incl. Old Boot junk, 7 new trips incl. an ENDLESS session, the
  HERON enemy, WEED snags, fish fought in a near lane, trophy shelf, touch input.
- **R4 fun/depth:** water recoloured (it was orange sludge), wait camera over the angler, sky seam
  fixed, hookset reaction graded PERFECT/GOOD/LATE, combo ×3 multiplier, THE RUN event + a tiring
  phase, deep-water casting pays, fish shadows are real silhouettes, personal bests, new audio ids.

## Round 5 (compressed) — camera snap on hook, difficulty pass, lure choices
See git history; the file carried those forward.
- **R6 bugs/feel:** the duel became a real duel (8-13 m lane, slow reel, surges peel line back),
  anchored over-the-shoulder camera with a hard cut on every state change, the line runs to the
  FISH, click-while-waiting is a TWITCH instead of losing the cast, a biter always arrives, a
  SHADOW meter, 3 lines per trip, HUD rebuilt, endless ramp fixed.

## Round 7 — ART DIRECTION: lighting, water, scenery, HUD (this round)
### The 10 worst problems, harshly, from ~20 screenshots
1. **The water was grey plastic.** One flat desaturated blue sheet with a smeared white cloud
   reflection in the foreground and no depth at all. It carried 70 % of the frame and looked like
   a debug material.
2. **The far hills were a flat-topped beige mesa.** `pow(|sin|,0.62)` flattened every peak into a
   plateau; three pale ridges stacked into one wall that ate the top third of the sky.
3. **The shoreline was a placeholder.** A flat green ring, a thin sand strip and dark cone trees
   with no light on them. Nothing to look at, no focal point, no sense of place.
4. **The lighting was flat and the scene was dark.** Exposure 0.80, a high sun, no rim on the
   angler: he was a silhouette blob and the whole "golden hour" pitch was a lie.
5. **The hooked fish was a nose-on green ball.** It always faced the pier, so all you ever saw was
   a sphere; and the additive glow sprite was brighter than the fish, so the duel was a white blob.
6. **The bottom of the HUD was four separate strips** (name, REEL, LINE, power bar, tip line)
   stacked over the pier — cluttered, unreadable and it looked like a debug overlay.
7. **The title screen was a blurry wall of sand.** The menu camera orbited over the beach.
8. **The pier was an empty brown slab** filling the lower-left third with nothing on it.
9. **The camera sat too high and too far back** in wait/fight, so the deck dominated and the
   bobber/fish were small.
10. **Nothing reacted to light.** No camera glare, no mist, no fires, no night anchors — every
    palette was the same lighting with a different sky.

### What I changed
- **Water shader rewritten.** Three-octave scrolling ripple normals that never fully fade with
  distance, a radial depth model (teal over the sand shelf → deep blue-green → sandy bottom showing
  through the shallows), sky-facing vs sun-facing shading, stronger subsurface glow, whitecaps in
  heavy water, and a reflection that is (a) distorted by an extra ripple field so it shimmers
  instead of smearing, (b) tinted, and (c) gated to the sun's azimuth so the sunset is a highlight
  and not a purple stain across the whole lake.
- **Palettes re-based.** Every palette now carries its own `deep`/`shal`/`hemiG`; day is a clear
  mountain lake (0x0c3a54 / 0x2e9aa6) under a tighter, punchier sunset gradient.
- **Lighting.** Sun dropped to a real golden-hour elevation (-66, 24, -88) so there is a visible
  sun, a long glitter path and rim light; exposure 0.80 → 0.98; the camera-side fill nearly doubled
  so the angler is no longer a black blob.
- **Camera glare pass.** The grade shader now projects the sun to screen space and adds a warm
  halo, an anamorphic streak and a ghost ring, faded by facing and screen distance.
- **Scenery added.** A log cabin with a lit window, a jetty, a campfire (flickering light, flames,
  rising embers), 150 instanced shrubs, 14 tall sentinel trees and 7 drifting mist banks. The
  cabin and fire are the two warm anchors that make night trips.
- **Pier dressed.** New 256 px plank texture (grain, knots, seams, nail heads, sRGB) plus a barrel,
  a crate, a bucket of water, a coiled rope and a rod rack.
- **Fight readability.** A PointLight rides with the hooked fish in its own hue, the glow sprite is
  4× dimmer, the hooked fish is 1.24× bigger, and it now swings ±0.9-1.2 rad around "away from the
  pier" so you see its whole silhouette instead of a nose.
- **HUD console.** Name + power bar + REEL/LINE meters are now one framed panel that fades in; the
  tip line is shorter; the shadow meter no longer collides with LINES.
- **Hills rebuilt** as three low, sharply-peaked, per-depth-fogged ridges behind the tree line.
- **Cameras pulled in** for wait/fight/ready, and the menu camera is now a slow drift along the
  pier looking out at the sunset instead of an orbit over the beach.
- **Atmosphere fog** retuned per palette so the far shore sinks into haze instead of reading as a
  paper cutout.

Verified: zero console errors; title, day/night/dawn trips, cast, wait, strike, fight, catch card,
win and lose panels all shot and read; a 30 s autoplay run landed fish and kept scoring.

## Still weak (start next round here)
- **The far shore is still a repeating tree line.** The cabin and fire are one focal point; there
  is no variation along the ring, no path, no dock lights, and the same cone silhouette repeats.
- **The water still goes flat violet in the middle distance** at some camera angles — the sunset
  azimuth gate helps but the reflection band is still broad and uniform past ~40 m.
- **No underwater life.** The bed is still a flat dark disc; no god rays, no submerged logs, no
  weed beds you can see through the surface, no shallows gradient on the bed itself.
- **The catch is still a UI card.** The leap is 1.4 s and then a panel: no netting moment, no
  close-up, no photo of the fish on the bank.
- **The heron is a paper bird** with no landing animation, and the weed snag prop is a handful of
  planes that reads as a green smudge.
- **Audio has no music and no per-palette bed**; the ambient loop is one noise file for everything.
- **The angler has no idle animation** beyond a bob and an arm pump; no cast recoil, no lean.
- **Star thresholds are still untuned** and nobody has traced the late trips for 3-star feasibility.
- **No lure/bait loadout or unlocks** beyond stars — the meta is thin.
- **The mist sprites can drift across the whole sky** and occasionally read as pale blocks; they
  should be clamped to the far shore band.
