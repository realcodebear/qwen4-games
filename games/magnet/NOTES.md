# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 20 shifts + endless, 1-3 medals by
par time and two bonus contracts per shift.

## Older rounds (summary)
* **R1-R5** — real gantry + one-button loop, bloom/IBL/cab, 12 shifts each adding an idea; yard
  tightened, weight ladder, authored contracts, medal rule, chain multiplier, held-load tag,
  off-screen pad arrows, Web Audio music, live contracts.
* **R6-R9** — camera framing fixes, art direction pass, coil heat + magnet skins + contact shadows,
  precision bullseye drops, auto-framing camera, curve rebuilt, HUD declutter.
* **R10-R12** — the bed fills with real scrap clones, tight camera on the load, slow-mo + hit-stop,
  bed lamp, lighting re-rig, hand-authored camera rig, filmic shoulder in the grade.
* **R13** — the through road + the SHUNTER train, the GRUBBER rival crew with a race bar, 4 new
  shifts (17-20), 2 new contracts, bay-camera fix.
* **R14** — published shunter timetable + directional audio, a Grubber that fights back and steals
  brass, two new payloads (copper x2 pay, jammer drag), deliveries scaled by load.
* **R15** — ONE left-rail console instead of six floating plates; X-RAY crane; EIGHT look presets
  (dawn → night); authored scrap heaps that stack in layers; panels lean instead of lying flat.
* **R16** — cool floor / warm scrap; the horizon ridge fixed; GHOST crane; camera a third closer;
  a REAL working limit (hazard border, buffer posts, rebound); the legend became a plate; title and
  shift-report cameras re-aimed.

## Round 17 (this round) — FOCUS: VISUAL QUALITY & ART DIRECTION

### The 10 worst problems when I started
1. **THE IMAGE WAS BLEACHED PINK.** The rig summed to sun 5.4 + hemi 1.2 + amb .42 + fill .85 +
   rim 2.1 + env 1.05 at exposure 1.16. Every surface sat above the ACES white point, so the tone
   mapper desaturated the whole yard to one pale rose with no value range. This is the complaint
   that has run from R12 to R16 and nobody had actually measured the total light.
2. **THE GRADE WAS TWELVE STACKED OPERATIONS.** R10-R16 each appended a colour pass (saturation
   1.30, then a desaturating S-curve, then a teal shadow lift, then a warm lift, then a black lift,
   then a knee, then 1.34 contrast, then another desaturation). Each undid part of the last; the net
   effect of twelve mild pushes was a flat, low-contrast wash.
3. **THE FLOOR HAD NO STRUCTURE.** One mid value everywhere: at 15 m it was a flat sheet with
   speckles, at 60 m three enormous soft blobs (a 13x repeat on a 500 m plane = 38 m tiles).
4. **SHADOWS WERE NAVY.** hemi sky 0x8fb6ef plus a blue fill painted every unlit surface the same
   saturated blue against a grey floor — the shadows read as blue paint on the dirt.
5. **A STAR-SHAPED WHITE BLOB PARKED ON THE TRUCK CAB.** It was the sun: `pow(sd,300)*2.6` in the
   sky shader, so hot that bloom turned it into a lens-flare placeholder in the default camera.
6. **THE GHOST CRANE WAS A PALE GLASS SLAB.** Transparent steel still lit by the key and the env map
   renders milky-white, so the girder over the truck looked like a rendering bug, not a ghost.
7. **THE SCRAP HAD NO COLOUR IDENTITY.** Heaps were rust + ochre (the whole left half of the yard
   was one red drum stack) while the metal pieces (door, engine, tv) went near-black in shadow.
8. **THE MAGNET — THE HERO OBJECT — WAS A DARK RED-BLACK DRUM** at 0x60656e, the lowest-contrast
   thing in its own frame.
9. **THE DISTANT HEAPS RINGED THE FRAME AS CONES.** Attributed near-black in R16, they were black
   holes on one side of the frame; lifting them showed 46 m smooth grey dunes across the horizon.
10. **THE TITLE SCREEN WAS A DARK OVERHEAD VIEW OF EMPTY DIRT** with the panel dead centre on top of
    it, and the "BONUS CONTRACTS" header was loose 9px text floating with no plate.

### Changed
- **THE LIGHT RIG WAS MEASURED, NOT GUESSED.** Sun 5.4→3.4, hemi 1.2→0.98, amb .42→.34, fill
  .85→.36, rim 2.1→0.80, env 1.05→0.72, exposure 1.16→1.24 with a lower-contrast grade. The
  sunlit dirt is now in the mid-tones, the shadowed dirt in the deep ones and the painted scrap
  between. Every LOOK preset was re-authored to the same budget (all eight have their own exp).
- **THE GRADE IS ONE DELIBERATE CHAIN**: contrast about a 0.44 pivot → mid-weighted saturation →
  a gentle split-tone (steel shadow / amber highlight) → a soft shoulder → vignette, flash, panic,
  grain. Five operations, in the right order, instead of twelve that fought.
- **THE FLOOR GOT MACRO STRUCTURE**: dark oil runs, pale wind-swept gravel drifts and paired wheel
  ruts with light shoulders, all drawn at 1/6-1/2 of the tile so they read at play distance; the
  repeat is 26x (19 m tiles) and the albedo is a warm-cool mid slate.
- **SHADOWS ARE DIRT IN SHADE, NOT BLUE.** Hemi is a pale steel sky over a warm rust ground bounce,
  the fill lost most of its blue, and the grade's cool is a fraction of what it was.
- **THE SUN IS A DISC, NOT A FLARE.** `pow(sd,1400)*1.5`, the broad glow and inner bloom halved, and
  the bloom threshold raised 1.22→1.55 with a tighter radius, so bloom only fires on genuinely
  emissive things (coil ring, lamps, target glow) — the truck blob is gone.
- **THE GHOST IS A SILHOUETTE.** `uGhost` now also drives diffuse: the more the machine is faded,
  the darker it gets (0.26 alpha, 42 % value at play). It reads as steel in shadow, never as glass.
- **A COLOUR IDENTITY PER SCRAP FAMILY**: bright galvanised, oxide red, teal panel, sage appliance,
  blue-grey cast iron, warm brass. The dark metals lost metalness so they take diffuse light
  instead of only reflecting a dark sky — nothing renders as a black hole any more.
- **THE MAGNET IS THE BRIGHTEST STEEL IN THE YARD** (0x9aa3ae iron, a machined 0xc8d0da face, a
  saturated safety-orange band with a little emissive) so it wins the frame over dirt or over the bed.
- **THE HORIZON IS A LOW BROKEN SKYLINE**: the spoil heaps moved out to 64-80 m and were flattened
  to 0.21 of their width, and are mid-dark warm/cool greys so the key rakes their facets.
- **TITLE SHOT IS AUTHORED**: a fixed south-west three-quarter at 4.3 m that only drifts, with the
  panel moved to the left so the yard and the truck are visible beside it, and a lighter scrim.
- **HUD**: the contracts header is now a real section rule (amber tick + hairline), and the truck
  goal — the entire purpose of the shift — is a machined housing with a taller amber LCD tube,
  marching segment ticks and a glow.

### Verified
`node shot.mjs` over the menu, the level select, shift 1 start → drop → carry → haul, shift 9
(night, hazmat), shift 20, a forced win report. **Zero console errors on every run.**

## Still weak (honest, for round 18)
- **THE TITLE SHOT IS STILL TOO HIGH.** I lowered it twice (9.2 → 5.4 → 4.3 m) and the frame still
  reads as looking down at a table; the horizon sits at a quarter from the top instead of the middle.
  Something in the rig is fighting the lookAt — worth instrumenting the camera position directly.
- **THE DAY LOOK IS STILL WARM-DOMINANT.** The night look is excellent and the dawn look is good;
  the golden-hour look (shift 1, 6, 13, 20 — a quarter of the campaign) is still brown-grey with
  little cool anywhere. The floor albedo is cool but the key, the env map and the fog are all warm,
  so it collapses back. It wants a genuinely cool ambient occlusion / sky term in the yard.
- **THE GRADE HAS NOT BEEN TUNED PER LOOK.** One contrast/saturation chain runs under all eight
  looks; the night look would take less contrast and the noon look more.
- **THE SPOIL HEAPS ARE STILL SMOOTH.** Faceted low-poly is better than smooth but they read as
  sand dunes rather than crushed metal; they want instanced debris silhouettes on their crests.
- **THE TRUCK IS A PLASTIC RED BOX** with a flat green bed. It is the goal and the reward and it has
  the least material work in the game — no panel lines, no grime, no decals.
- **The ghost crane is still a compromise**: correct over the load, but the cab and trolley fade with
  it, so at the bay the machine you are driving nearly disappears. Per-part ghost values.
- **The briefing card still sits bottom-centre over the drop zone** for its first ~3 s.
- **No touch / gamepad**, and no ghost of your best run to give a cleared shift a reason to revisit.
- **The gantry rebound at the limit can stall you**: `vx *= -.18` plus a 0.35 s cooldown means
  holding a direction against a wall buzzes. It should coast, not bounce, when you keep pushing.
