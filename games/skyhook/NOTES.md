# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES, collapse VOID WELLS, skate the ICE RUNWAYS for
score, and survive skies that change the RULES. WASD move, SPACE jump, Q/E turn camera, P pause.
**15 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.
Test hashes: `#all` unlocks every sky, `#lose` drops the clock so the fail panel can be shot.

## Round history (compressed)
- **R0-R5**: 6 levels -> pendulum rope -> star saves / level select / skins -> art pass -> pads,
  wisps, updrafts, drifting isles, ENDLESS mode; camera rewrite, score/flow, web-audio music,
  landing prediction, the correct PERFECT rule (bottom of the swing).
- **R6-R8**: generated 9-14-isle S-curved courses; sky shader + shader sun; SKY GATES, STORM MINES.
- **R9-R10**: perf (~800 -> ~60 draw calls), SKY FLOW meter, gate pillars + edge arrow, mine
  telegraph, 3 named challenges per sky; far-isle "mesa" rewrite, HUD declutter.
- **R11**: the hooked-camera rewrite, the crumble NaN, the sky-rescue reel-in, the establishing
  shot, the clock retune, HUD layout.
- **R12**: art direction — sky shader rewrite, lighting contrast, player ink outline, grade pass.
- **R13**: VOID WELLS, ICE SHELVES, the first four RULE MUTATORS, 3 new skies, endless escalation.
- **R14**: cloud deck rewrite, THE SKY LINE (route drawn ring to ring), wells as puzzle+goal+
  sound, ICE RUNWAYS + SKATE, 3 more mutators (7 of 15 skies change a rule), the clock bites.
- **R15**: beacon beam and gate curtain de-white-walled, cloud sea as a floor, light rig -30 %,
  bead route, courses +30 % longer, HUD and start screen rebuilt, sky select fits 720.
- **R16**: no dead clicks (fallback ring + ghost reticle), the chain system resurrected, scale
  +28 %, reticle sized to the ring, cape rebuilt, HUD aim corridor, one bottom pill, updrafts
  fade inside 26 m, 3rd challenge is now a PERFECT CHAIN x5.

## R17 — THE LIGHT AND THE IMAGE (art direction round)
### The 10 worst things I saw (start, select, sky 1 launch, hook, mid-swing, sky 13, win, lose)
1. **EVERY ISLAND KEEL WAS A BLACK HOLE.** R12-R16 kept cutting the light rig while the rock
   vertex colours sat at 0.46-0.66 of an already dark hex. The bottom two thirds of every frame
   was pure silhouette — the course read as torn paper, not as stone in a sunset.
2. **THE GRADE PASS WAS CRUSHING THE IMAGE.** pow(1.14) toe + a 0.80 S-curve + a 0.95 vignette
   put the rock, the keels and the lower sky all inside the crushed zone. Contrast was being
   made in post instead of in the lighting.
3. **THE CHARACTER WAS THE UGLIEST OBJECT IN THE FRAME.** A sphere stack: fat teal capsule torso
   with a GOLD EGG stapled to the chest, purple cone hood, red plank cape. From behind (where the
   camera always is) it was an unreadable purple-and-gold blob with no rim light at all.
4. **THE START SCREEN WAS A PURPLE FORM ON A BROWN BLUR.** An 840 px card dead centre covered the
   entire vista; what was left was muddy cloud. The first thing anyone sees said "web form".
5. **THE CLOUD DECK WAS TOBACCO SMOKE.** Every crest took the sky's warm horizon colour, so the
   lower half of the frame was brown haze with no structure — and it dyed the palette of the rock.
6. **THE RETICLE DREW A 200 px SQUARE UI FRAME IN THE SKY** (1.9x the hoop it framed), and the
   ghost bracket was the same bright white as the real one, so two equal frames hung in the air.
7. **A PALE CREAM CIRCLE WAS DRAWN AROUND THE PLAYER AT ALL TIMES.** `perfectGlow` was set to 1
   on a perfect release and NEVER decayed — a real bug — so the "release window" ring became a
   permanent debug circle around the character.
8. **THE COMPOSITION STILL DRIFTED.** The look point chased the single nearest ring, so the route
   sat in whichever third that ring happened to be in, with a dead half-frame opposite.
9. **THE GRASS WAS A FLAT PLASTIC PLATE** at 0.44-0.62 multipliers under a bright key: one even
   green disc per isle with no lit/shade separation.
10. **THE SKY-SELECT SCREEN SAT UNDER A 62-80 % SCRIM** — same problem as the start card: the
    world was rendered and then buried.

### R17 — what I changed
- **THE LIGHT RIG IS BACK.** hemi 0.26 -> 0.85 (warm sky / violet ground bounce), ambient
  0.085 -> 0.30, fill 0.38 -> 0.62, rim 0.30 -> 0.48, backlight 0.52 -> 0.66, and a NEW warm
  uplight from below (0.40) so the keels are lit by the cloud sea instead of going black.
  Exposure 0.94 -> 1.06.
- **THE PALETTE IS STONE, NOT CHARCOAL.** Rock 0.66 -> 1.05, deep 0.72 -> 0.92, the dark strata
  band 0.64 -> 0.80, turf 0.50/0.44/0.62 -> 0.70/0.64/0.56. Isles now have a lit top, a banded
  body and a shadowed tip.
- **THE GRADE WAS RETUNED**: toe exponent ~1.0, S-curve 0.80 -> 0.46, vignette 0.95 -> 0.55,
  shadow lift 0.016 -> 0.055. The image keeps its contrast from the lights.
- **THE COURIER WAS REBUILT** (12 new parts): long tapered legs with emissive knee bands, a
  narrow-waisted torso, an amber cross-strap harness with a glowing spine core, shoulder rings,
  an aviator helmet with a gold rim and a wide emissive visor, a grapple canister with nozzles,
  and a full MANTLE (flared, folded, shoulder-wrapped crimson cloth) that keeps its rest shape
  under the wave animation. Plus a **point light that rides with the player** so the suit reads
  at every camera angle without an additive blob.
- **CLOUD DECK COLOUR**: cool white-blue crests with the warmth only on the sun side
  (`seaLit` mixes a cool white into the sun colour by azimuth), deeper gaps, cooler cloud
  sprites. The bottom of the frame is sky and cloud again, not mud.
- **THE START SCREEN IS A KEY-ART LAYOUT**: left-anchored 600 px panel over a directional scrim,
  the right half of the screen left open, and a new hero camera (behind-left of the launch isle,
  aimed so the isle chain and the gold rings recede into the sun down the RIGHT half). The sky
  select scrim went from 0.62-0.80 to 0.34-0.72 so the world is the background.
- **RETICLE**: bracket box 2.36 -> 1.58 of the projected ring (max scale 3.2 -> 2.1) so it hugs
  the hoop; brackets are thinner; the ghost is a faint cyan 1.5 px outline with no glow.
- **THE CREAM CIRCLE IS FIXED**: `perfectGlow` now decays at 1.1/s, the ring is amber, additive,
  and only exists inside the release window.
- **ROUTE CENTRING**: the look point blends 42 % toward the centre of mass of the next four
  rings, so the chain stays in the middle of the frame and a climb lifts the whole frame.

## Verified with shot.mjs (zero console errors in every run)
Start · sky select (#all) · sky 1 launch · manual hook · mid-swing · a 26 s autopilot run to the
beacon (10/10 orbs, 117 k) · LOSE panel (#lose).

## Still weak (honest — R18 starts here)
- **THE ROCK IS STILL FLAT.** Brighter, but every face is one flat-shaded value: no texture, no
  ambient occlusion in the crevices, no strata detail at play distance. It reads as painted
  paper-mache next to the sky. This is the biggest remaining art gap.
- **THE MANTLE STILL FLICKS AT SPEED.** The wave adds a per-vertex-index sine across an 8x7 grid,
  so at high speed the cloth breaks into a red triangle instead of a sheet. It needs a proper
  curve (or a skinned strip) driven by velocity, not by vertex index.
- **THE ISLE TOPS ARE STILL ONE GREEN DISC** at a distance: the tufts are too sparse and the cap
  has no path/rock/dirt variation. Nine clumps on a 5 m isle is a sprinkle.
- **THE SUN IS A FLAT WHITE DISC** with no god rays, no lens treatment and no light shafts through
  the isles — the one effect that would make a sunset sky sing is missing.
- **THE HUD IS STILL FIVE GREY SLABS.** The bars are empty at the start and read as unstyled
  progress bars; "TO BEACON 297 M" is a plain pill. No icons, no accent hierarchy.
- **THE RING SWIRL IS STILL A MUDDY ORANGE SPIRAL** painted inside the hoop; at 40 m+ it is a
  brown smudge. It wants a crisp energy disc or clean chevrons.
- **NO TOUCH CONTROLS**, and the bot still never touches a well, a runway or an ice isle, so the
  R13/R14 content is unproven.
- **SOUND IS THIN**: no skate sound, no GALE wind, no well/gate stinger, no rising chain pitch.
- **THE LEVEL IS STILL ~20 s FOR A GOOD PLAYER**; par 32-46 s is never a threat for a chainer.
- **THE FALL RESCUE IS STILL SILENT** — the -2/-3/-6 s penalties pop a float text but nothing
  happens on the clock chip itself.
