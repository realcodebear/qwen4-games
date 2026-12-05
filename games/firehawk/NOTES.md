# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + numbered HUD marker) -> fly it -> hover and soak it
-> manage the tank and your bucket charges -> chain blazes for a combo -> beat the bonuses.

## Structure
**15 missions + ENDLESS (Night Siege)** + a WATCH AUTOPILOT demo. Level-select cards with
stars, best score, S/A/B/C rank, mechanic chips, 3 stars + localStorage, `#all` unlocks.
**4 unlockable HELI LIVERIES** bought with campaign stars (12 / 27 / 40).
ESC pause, R restart, M mute, **G bucket drop** (or right mouse), F spray, SPACE/SHIFT up/down.

## Rounds 1-16 (summary)
**R1** flight model, chase cam, fires, water jet, HUD. **R2** dusk art direction, real textures,
instanced traffic. **R3** minimap, burning cars, winch rescues, gas cylinders, fire spread.
**R4** jet rebuilt, results screen, bonus objectives, FIRE SURGES. **R5** balance + water
economy, autopilot harness. **R6-R7** blaze billboards, lighting/fog pass, PLUME card.
**R8** building COLLAPSE, WATER TENDER, EMBER STORMS, mission cards. **R9-R10** polish, balance
rebuilt (the game had been UNWINNABLE), colour grade, results card. **R11** jet as droplets,
fires resized, soak bar / minimap contrast fixed. **R12** street skirt, real facades, ambient
cut, lit smoke, sun dropped for raking shadows. **R13** HELI-TACK BUCKET DROP, SMOKE BANKS,
missions 14-15, CLEAN SWEEP bonus, camera pulled back. **R14** sun-core bloom fix, night
ground, rescue beacon, smoke columns, HUD decluttered, 4 LIVERIES, route numbers, difficulty.
**R15** THE WASH FIX (deeper fog palette, real S-curve grade, hotter key / colder ambient),
water jet widened, bucket drop rebuilt as particles, RAIN rewritten as LineSegments streaks,
soot smoke, mechanic chips in-mission, locked cards dimmed by saturate(), sky gradient fixed.
**R16** THE COUNTER-LIGHT (cold blue fill vs warm key so the city stopped being one peach
hue), water impact read (`wetPatch`), fires +25%, FLOOD sheets under a bucket drop, camera
lead/lerp/NDC box retuned, input juice on the first key press, marker labels clamped,
fail-screen copy fixed.

## Round 17 (this round) — focus: VISUAL QUALITY & ART DIRECTION

### The 10 worst problems, as seen on screen
1. **THE CITY WAS FLAT.** R16 stacked three big lights on the key (fill 1.70, bounce 0.70,
   hemi 1.14 = **3.5 of ambient against a 5.1 key**). Every face of every tower landed within
   a few percent of the same value: no lit side, no shadow side, no form. The city read as a
   pile of coloured cardboard crates rather than a place.
2. **THERE WAS NO SUN IN THE SKY.** The `pow(sd,300)` core was too small to see and too dim
   to matter, and the sky's `sunD` uniform was a hard-coded vector that did not follow the
   key light at all. The whole scene was lit from nowhere and the top quarter of every frame
   was an empty pink gradient with no structure in it.
3. **FIRES WERE STILL CAMPFIRES** (the R16 carry-over complaint). A blaze touched its roof
   and nothing else: no scorched facade, no windows lighting up, no fire light on the
   concrete. You could fly past a "burning" tower and not believe it.
4. **THE FIRE YOU WERE STANDING ON HAD NO SMOKE.** The plume's near-distance factor was 0.55
   under 20 m, so at working range the column vanished — the strongest "this is on fire" cue
   at 30 m was simply absent.
5. **THE LOWER HALF OF EVERY FRAME WAS MUD.** With the ambient cut, the grade's gamma (>1)
   crushed the streets, the lots and the far ground to near-black. 40% of the frame was a
   dark void under the city.
6. **THE HELICOPTER WAS A RED BLOB.** From behind it was a red ball, a white ball and two
   sticks; from the title screen it was a sliver clipped by the frame edge.
7. **THE TITLE SCREEN WAS MIS-FRAMED.** The attract camera put the hero blaze dead centre
   behind the FIREHAWK logo and the keys card, with the heli off the side of the screen.
   The first image a player saw had nothing readable in it.
8. **THE HUD WAS DEBUG BOXES.** Every panel was the same neutral grey fill with a hairline
   border and one orange edge — no internal structure, no hierarchy, no shared language.
   The score panel was a large empty grey slab; the flight brief was a 5-line paragraph.
9. **THE AIR WAS PERFECTLY CLEAN.** Nothing between the camera and the buildings: no drifting
   ash, no embers, no sense of wind or depth. The fires read as props pasted on a model.
10. **THE CAMERA HID THE FIRE.** At 21 m back and 4.4 m to the side the airframe sat exactly
    on top of the blaze you were aiming at, and at cruise it was a 60-px speck with a huge
    empty foreground. No focal point.

### What I changed
- **THE FORM FIX (1).** The key is now the dominant light (`si*2.55`) and the two fill lights
  are RIM lights only: `fill 1.70 -> 0.88+night*0.50`, `bounce 0.70 -> 0.30+night*0.22`,
  `hemi -> hi*0.70+night*0.55`. Ambient fell from 3.5 to ~2.2 against a 6.3 key. Sunlit faces
  are hot, shaded faces are genuinely blue, towers throw readable shadows again. Verified on
  missions 1, 5, 13 and 16.
- **A REAL SUN + A SKY WITH STRUCTURE (2).** Crisp low disc (`smoothstep(0.99835,0.99925,sd)`)
  plus a wider warm wedge of horizon haze towards the sun, a much stronger cloud band and a
  new high **cirrus layer** so the upper sky is no longer an empty gradient. `sunD` is now
  `sun.position.normalize()` — the visible disc and the shadows point at the same place.
- **THE TOWER CATCHES FIRE (3) — the big one of the round.** Two unit boxes fitted to every
  burning building: an ADDITIVE shell that lights a **window grid** (per-cell flicker, heat
  rising with `pow(y,3.2)`) and licks flame over the parapet, plus a dark **soot shell** that
  scorches the concrete under it. Both scale with heat and die with `prog`, and are hidden on
  douse / collapse. A blaze is now visibly a BUILDING on fire from any distance.
- **SMOKE COLUMN AT EVERY RANGE (4).** Plume near factor 0.55 -> 0.82 and the soot colour
  lifted from near-black (0.030) to lit grey-brown (0.075 -> 0.400 at the top), so the column
  is LIGHTER than the towers behind it instead of disappearing into them.
- **THE MID-FRAME LIFT (5).** Grade back to a gentle S (`gamma 0.97/0.98/1.02`, lift up, gain
  up), exposure 1.10 -> 1.20, and the street / lot / far-ground emissive all raised. The
  tarmac reads as tarmac; only the deepest corners go dark.
- **CAMERA (10).** 21 -> 25.5 m back, 7.6 -> 8.8 m up, 4.4 -> 6.2 m to the side: the airframe
  moves into the upper third and the blaze you are soaking sits in the middle of the frame.
- **ATMOSPHERE (9).** A slow drift of ember/ash motes spawned around the helicopter every
  85 ms (pooled, no allocation) gives every frame depth and a sense of wind.
- **HUD LANGUAGE (8).** All panels are now one "fire-service tactical glass": deep navy plate,
  cool glass rim, warm accent edge on the OUTSIDE (mirrored for the right-hand panels), a
  hairline warm rule along the top, inner warm bloom. The score is a warm plate with a
  gradient underline and bigger tabular numerals; all captions are monospace; the flight brief
  is a cool cyan-accented card; the tac map and water plate are clearly the cool elements.
  The results card got the same treatment (top rule, deeper shadow, monospace figures).
- **TITLE SCREEN (6,7).** The attract camera is lower and closer, the look point is offset so
  the hero blaze sits right of the logo, and the heli is now placed in **camera space**
  (20 m ahead, 9.5 m left, 5 m below) so it always lands in the lower-left over the street,
  clear of every piece of UI, at every point of the sway. The old code used the focus
  direction, which was 22 degrees away from where the camera actually pointed.

- Verified end to end: mission 1 still clears for 3 stars / rank A / 6080; missions 5, 8, 13
  and 16 (Night Siege) checked; the fail screen and the win card checked; **zero console
  errors** on every run.

### Still weak (start the next round here)
- **THE WATER JET IS STILL THE WEAKEST ASSET.** At 20-30 m it is a thin white smear under the
  belly; you cannot see where it lands on the roof. The wet patch helps but the COLUMN does
  not. It needs a real tapered sheet + mist, and a bright impact splash card.
- **The near rooftops are big flat planes.** Clutter is 1-3 units per roof and the roof texture
  is very low contrast, so the bottom-right quadrant of a low frame is a featureless tan slab.
  Needs parapet shading, more/denser clutter and a stronger roof texture.
- **The burn shell can look like a solid orange box** on short towers where the whole facade is
  within `pow(y,3.2)` range. It needs a per-building cap on how much of the tower is involved.
- **Missions 2-15 have still never been flown by a human.** Only the autopilot has cleared
  mission 1. The real difficulty curve is unverified.
- **No music, no heat shimmer, no rain-on-glass.** Audio is still all one-shot SFX + rotor.
- **Liveries are still colour swaps only** — no tail number, decal or rotor-blur difference.
- **The lose screen hides the city** behind the card (it orbits, but you cannot see it).
- **Smoke banks are still only a vision penalty** — no hidden blaze, no reward for flying them.
- **The heli model is undetailed up close** — no panel lines, no rotor-head detail, no strobe.
