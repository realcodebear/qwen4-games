# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
thread RIBBON GATES, ride DOLPHINS out of the trough, skim hazards for CLOSE CALLS that fill
FEVER, ride SET WAVE windows for x2.
**11 beaches + an endless Score Attack**, 1-3 stars, boards + wetsuits unlock, PRO mode,
localStorage saves. `#all` unlocks everything.

## Rounds 1-8 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead Space
  launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2** art direction: ripple normals, form shading, low side sun, procedural sand, softer swell.
- **R3** camera re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; beaches 8-9.
- **R4** CLOSE CALLS + FEVER; wave/curl rebuilt so the camera is never inside it; HUD contrast.
- **R5** palette + light rebuild, camera rider-relative, solid white lip, bloom tamed, foam churn.
- **R6** LOW BOARD CAM, sets that peel, sky/fog de-washed, water re-textured, night foam glow.
- **R7** ocean palette, streaming foam trail, waves raised, instanced 3-tone clouds, radial blur.
- **R8** RIBBON GATES, DOLPHINS, KELP, TRICK CHAIN, halo/spray/banner fixes.
- **R9** RUN SECTIONS (4-7 per ride, own multiplier + objective + banner), section readout,
  PRO mode, passing-your-best, STOMP landings, live left HUD panel.
- **R10** content density; section envelopes drive the water; results panel stats.
- **R11** THREE-QUARTER SURF CAM (look target yawed 14.5 m across the wave), faceFpAt() fixed the
  camera height clamp, WH_SCALE 0.62 -> 1.0 (a real 7-14 m wave), the lip always throws, board and
  rider proportions fixed, spray doubled, wipeout rig, opening shell arc.

## Round 12 (this round) — ART DIRECTION: stop it looking like a prototype
### The 10 worst problems in the shot.mjs frames
1. **The wave face — 55% of the frame — was a pale washed-out cyan sheet.** Every structure term
   ADDED light on top of an already bright base and the foam terms then veiled it, so the most
   important surface in the game had no depth and no colour.
2. **Fog was the paleness amplifier.** The water shader fogged to a pale sky colour from 300 m
   and the open half of the frame is 400-1700 m of water, so half the screen was flat grey-blue.
3. **The pickups were glowing orange balloons.** A 1 m emissive sphere plus a 2 m additive halo
   sprite: bloom ate the ribs and the silhouette was a blob. Unmistakably placeholder.
4. **The near-field water read as dust / TV static.** Round white FLECKS scattered over the face,
   not streaked water.
5. **Foam was smoke.** Low-contrast noise mixed toward a blue-grey base gave soft grey smears on
   the crest instead of churned white water.
6. **The wake was invisible** (R11 already listed this). a*a*0.30 alpha times a churn mask =
   nothing. No foam behind the board, no speed cue in the frame.
7. **The horizon was a hard line with dead empty sky above it.** 40% of the frame was flat blue
   meeting flat water: the strongest unfinished cue left, no atmospheric perspective.
8. **The headland was five raw brown party-hat cones** — the cheapest-looking asset in the game,
   and the first thing you see behind the menu panel.
9. **Floating score text was pale cyan on white water** — invisible at the moment you read it.
10. **The HUD was three heavy opaque navy slabs** on a bright tropical scene: debug-overlay look.

### What I changed
- **Face palette rebuilt (the big one).** The face is built DARK and saturated first
  (uMid*0.42 + uDeep*0.34 at 0.80 weight), light is added only where water is thin or thrown,
  laminar bands 0.19 -> 0.26, the dark-side multiplier 0.60 -> 0.52, and a new
  **light-through-the-wave turquoise glow** band (peak at fp 0.45-0.70, boosted by the back-light
  term) gives the middle of the face a bright core between a dark foot and a dark lip.
- **Fog pushed out and re-tinted with the DEEP water** (near 300 -> 900, far 1700 -> 2600, colour
  lerped 42% toward the deep sea). Distance stays ocean-coloured; only the last few hundred
  metres soften. scene.fog matched.
- **Shells rebuilt** as a flat scallop: cupped 22-segment fan with 11 radiating ribs, gold tube
  rim, hinge and ears, pearl-white body, emissive 0.75 -> 0.42, core scale 1.05 -> 0.72, halo
  2.0 -> 1.35 at 0.42 opacity, plus an expanding **ripple ring on the water under it** so it sits
  IN the wave instead of hovering.
- **Near-field noise re-streaked**: round flecks replaced by fbm stretched 5x along the flow and
  gated by a sine runner; both chop octaves stretched in z. It reads as water running past.
- **Foam contrast**: churnHi re-shaped to a hard S-curve with a brighter core and a teal (not
  blue-grey) hollow colour. Whitewater is churn, not cloud.
- **Wake ribbon rewritten**: a new aEdge attribute drives two bright rails with churn between
  them; alpha ~3x higher and it no longer collapses under the board. It is finally visible.
- **Horizon scenery**: four layered landmasses (green-scrub headland off the point, two low
  islands, one far ridge) plus a soft haze band welded to the water line, fog-free billboards.
- **Headland rebuilt** as a layered ridge: 7 wide flattened masses, green scrub cap, weathered
  grey-brown rock instead of raw brown cones.
- **HUD glass pass**: one shared sea-glass treatment (translucent, blurred, warm top highlight,
  1.5 px hairline rim) replaces the opaque navy slabs.
- **Score pops** got a dark rounded plate so they read over white water.

### Verified with shot.mjs (zero console errors on every run)
Menu, beach 1 at 2/3/5 s, carving left and right, an aerial, the Ribbon Gates beach, the
Moonlight Reef night palette, a shell-heavy warm-up section, and the results panel.

### Still weak — start the next round here (be honest)
- **Composition is still face-dominated.** The wave runs parallel to the camera yaw so the crest
  reads as a shallow diagonal and 55% of the frame is face. The real fix is a CURVED reef line
  (lip x as a function of z) so the wave sweeps across the frame and the beach recedes — that is
  a rewrite of faceX/aFace, but it is the single biggest remaining win.
- **The far face still goes soft and hazy** past ~60 m: the shed/crest foam terms blur together
  at distance. Needs a distance-based detail cutoff like det/det2 already used elsewhere.
- **The beach is a uniform strip of evenly spaced props** — palms repeat, huts are white boxes
  with red pyramid roofs, the sand is one flat yellow. No cove curve, no visible wet-sand edge,
  no texture variation at gameplay distance.
- **The rider is still a dark red blob** at 1:1 — no rim-light separation from the water, no
  contact shadow, and the yellow board is the brightest thing in the frame.
- **Jellyfish read as neon squiggly worms**; the shark fin is a grey triangle with no water
  displacement around it.
- **The night water is still too bright**: moonlit turquoise reads almost day-lit, and the haze
  band shows a faint rectangular edge on the left horizon.
- **Score pops still spawn at a fixed screen offset**, not at the shell/hazard that scored.
- **No audio change with sections or fever**; big moments are visual-only.
- **"NEW BEST - BEAT 0"** prints when the previous best was 0 — should say FIRST RUN.
- **PRO mode is still just a multiplier + a star.**

Also fixed late in the round: the **night palette no longer uses day clouds** — cloud tops and the
new horizon landmasses take the level look (via a stored base tint in `tintHorizon`, so repeated
level changes do not compound), the sun glare drops to 0.35, and the shell ripple rings fade with
distance so they stop reading as grey saucers floating on the crest.
