# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **17 foe kinds**, **21 beaches** + an **Endless Tide**
bonus mode + a **STORM SURGE** modifier, 5 bonus goals per beach, 3-card tide gift draft,
2 tide powers, **7 towers**, a **PEARLS meta shop** (6 permanent upgrades).
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, spots, draft, pick, zoom,
  **only(layer,on)** to isolate paths/pads/sea/sky/decor). Harness:
  `node shot.mjs games/sandcastle/index.html … eval:… shot:name`.

## Rounds before R27 (summary)
- **R00-R06** skeleton: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop, camera rig,
  art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome), unlock curve, end screens.
- **R07-R12** coast wobble, dunes, tide jelly, reef medic, beaches 9-15, ENDLESS TIDE, decor,
  tide powers, 3-card gift draft (12 perks), wave escalation, damage numbers, castle damage state.
- **R13-R18** spitter goo / broodmother / sandhopper, camera pitch, beaches 16-19, bonus objectives
  with live HUD chips, king boss bar, streak multiplier, toast column, end-card side panel,
  INKSQUID / LEECH / WARDEN, honest goal chips.
- **R19-R22** PEARLS + TIDE SHOP, threat auras, sea as a tessellated ring disc, seamless `tileNoise`,
  worn crab lanes, pad snapping + keyboard placement, HUD stack, coastline-fit camera, colour grade.
- **R23** SURF RIPPER + wet slick, CORAL NEST, GHOST CRAB veil, 7th tower (URCHIN SNARE), beaches
  20-21, float stacking, build bar refit for 7 cards.
- **R24** STORM SURGE replay modifier, in-beach difficulty ramp, second outer pad ring, HUD board
  rebuilt 7x3 so everything fits 720p.
- **R25** burrows baked to 5 draws, pads rebuilt as one raked decal, foe contrast pass, critical-HP
  vignette retuned, HP bars tied to bodies, THREAT METER, bloom + auto-off, `DBG.place` hardening.
- **R26** PAD COLOUR-SPACE BUG FIXED (both pad/bang canvas textures were missing `SRGBColorSpace`
  and rendered lighter than the sand — 21 rounds of "where do I build?" was one line). Free-pad
  pins, float discipline (rate-limited flavour words, rolled-up damage numbers, hard cap), threat
  words, HUD de-collision, foe scale back up, shorter intro camera, weaker ghost range, confetti
  over the castle.

## Round 27 (this round) — ART DIRECTION: LIGHT, COLOUR, COMPOSITION
Focus was purely visual quality. Ten screenshots before the edits (menu, board, beach 1 build,
beach 1 wave, beach 17 with 7 towers, beach 17 wave, draft, win, lose, plus a zoomed pad check).

### The 10 worst things I saw
1. **Nothing cast a visible shadow.** The rig was hemi .34 + key 3.25 + THREE extra directionals +
   env .5. The fills alone out-lit the key, so palms, towers, crabs and the castle all floated on a
   flat plate and the beach had no shape at all. This one fact caused most of the other nine.
2. **The whole frame was one pale pastel value.** Sand, sea, castle and towers all sat at 15-30%
   saturation. There was no warm/cool split, no sun side and no shadow side.
3. **The build pads read as hardware.** R26's dark disc + hard black ring + bold cream DASH turned
   under a real sun into fourteen woven basket-lids / manhole covers plastered across the beach.
4. **The "worn crab lanes" were PALE MINT RIBBONS.** `Color.setRGB()` writes the LINEAR working
   space, so the intended damp brown (.46,.37,.22) came out of the renderer as sRGB ~(.71,.65,.51).
   Every beach had milky translucent ribbons arcing to the castle — the most artificial thing in
   the frame, and it had been there since R19.
5. **The sea haze started at d=24**, nine units past the shoreline, so the entire shelf, reef line
   and horizon were the same dead grey-blue. The far water had no depth and no colour.
6. **The CSS vignette laid a flat grey-blue wash (rgba(4,40,68,.20-.40)) over the whole outer
   frame.** With the sea haze on top of it, every edge pixel was the same grey. No framing, just
   a dirty border.
7. **The title screen was a manual page over a cropped island**: nine key chips, a dark scrim over
   the entire frame, and the beach pushed a third of the way off the bottom edge.
8. **Sky met the far water in a hard value step** across the top of every frame — a visible seam.
9. **Locked build cards printed the shell cost AND the unlock beach on top of each other**, so five
   of the seven cards looked broken on the very first beach.
10. **The castle-integrity number was dark brown on a dark track** — unreadable exactly when it
    mattered (at 0%). The end camera also cropped the island's right and bottom edges.

### What changed
- **THE LIGHT RIG IS A REAL SUN.** Key `0xffeeb8` @ 4.30 from (-24,30,14); hemi .34→.20, rim
  .42→.26, bounce .34→.17, bounce2 .14→.06, `environmentIntensity` .5→.24, exposure .94→.86.
  The shadow frustum is now ±19 (was ±26) so the 2k map actually resolves on a 15-unit island,
  `normalBias` .022→.016 and `radius` 2.2→1.7 for tighter, darker contact shadows. **Every object
  on the beach now sits in the sand.**
- **SAND IS SAND AGAIN.** The dry vertex colours were ~90% luminance (`#fce3ae` + a near-white
  dune crest) and clipped to flat cream. Now `#efc987 / #c2904c`, crest `#f7dc9f`, wet `#6b4718`,
  with the ripple strokes thinned and de-darkened (they were smearing into long brown scratches).
- **PADS ARE SCOOPS, NOT LIDS.** The basket-lid recipe is gone: a soft warm damp hollow with a
  faint thrown-up lip, a whisper of occlusion under the rim, scattered grains, and only two short
  bright arcs instead of a full dashed ring.
- **THE LANES ARE DAMP SAND NOW** (`.155,.115,.070` linear, opacity .55→.42). Verified with the new
  `DBG.only('paths',on)` toggle: off = clean beach, on = a faint trodden trail.
- **SEA**: haze pushed from d=24 to d=40-165 and weakened (.94→.72), haze colour `#d6eef4`→`#8ecbe8`
  and multiplied by .86. The shelf keeps its turquoise, the mid water is genuinely blue, and only
  the true horizon softens.
- **GRADE / VIGNETTE**: the grey wash shrank to a tenth of its area and moved outward; the warm
  sun-side lift got tighter and stronger, so the eye goes to the castle instead of to a border.
- **SKY** re-graded with a bright haze band at the horizon that matches the sea haze — the seam is
  gone — and a deeper zenith blue.
- **TITLE SCREEN**: four key chips instead of nine, the scrim clears out by the horizon, and the
  menu camera is d=39 / el=.55 / y=-108 so the whole island sits as a poster under the type.
- **HUD**: locked cards drop the meaningless cost and centre the unlock line; the integrity number
  is cream with a hard outline.
- **END CAMERA** pulled to d=41 — the whole island fits the right half of the win card.
- Verified end to end with ZERO console errors: menu → board → beach 1 build (real card click +
  pad click) → wave → beach 17 with all 7 towers → wave 1 with 24 foes → win card → lose card.

### Still weak (honest list for round 28)
- **Tower silhouettes are STILL the weakest read on the board** (fifth round on this list). Pennants
  and contact shadows exist but at fit distance the Bucket Cannon is a blue bucket and the Sun Ray
  is a gold hoop. They need bigger, chunkier bodies and a shared dark plinth.
- **The parasol / enemy threat auras are pale grey discs** that wash the sand where several overlap
  (clearly visible on beach 17 mid-wave). They want a warm tint, a rim instead of a fill, and a
  much lower opacity.
- **Burrows are PALE ellipses.** Under the new sun they read as flat sand cakes, not holes; the slit
  is invisible from the play camera. They should be the darkest thing on the beach.
- **Palm fronds are still flat textured cards** with visible white speckle. At the frame edge they
  are the last obviously-placeholder asset in the game.
- **Draw calls are still unbounded** (~970 with 16 foes before bloom). Foe shadows, threat auras,
  bubbles and pad pins are individual meshes; they want one InstancedMesh each.
- **Wave pacing on the early beaches is flat**: beach 1 is 5 crabs that cross in ~12 s. The build
  phase is still longer than the wave.
- **STORM SURGE is still a modifier, not a mode** — same wave tables as the normal run.
- **Endless HP still scales linearly** with no ceiling; **no music variation** across 21 beaches.
- **Damage floats still stack** when three guns kill one foe in the same frame (R26's roll-up
  window is 0.43 s but the offsets are identical, so the numbers print on top of each other).
