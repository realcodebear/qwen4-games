# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES, collapse VOID WELLS, skate the ICE RUNWAYS,
time the ARC LANCES, detour for CHRONO SHARDS, and survive skies that change the RULES.
WASD move, SPACE jump, Q/E turn camera, P pause.
**18 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.
Test hashes: `#all` unlocks every sky, `#lose` drops the clock, `#win` jumps to the win panel.

## Round history (compressed)
- **R0-R5**: 6 levels -> pendulum rope -> star saves / level select / skins -> art pass -> pads,
  wisps, updrafts, drifting isles, ENDLESS mode; camera rewrite, score/flow, web-audio music,
  landing prediction, the correct PERFECT rule (bottom of the swing).
- **R6-R8**: generated 9-14-isle S-curved courses; sky shader + shader sun; SKY GATES, STORM MINES.
- **R9-R10**: perf (~800 -> ~60 draw calls), SKY FLOW meter, gate pillars + edge arrow, mine
  telegraph, 3 named challenges per sky; far-isle "mesa" rewrite, HUD declutter.
- **R11-R12**: the hooked-camera rewrite, crumble NaN, sky-rescue reel-in, establishing shot,
  clock retune; then art direction — sky shader rewrite, lighting contrast, ink outline, grade.
- **R13-R14**: VOID WELLS, ICE SHELVES + ICE RUNWAYS, THE SKY LINE, cloud-deck rewrite, the first
  seven RULE MUTATORS, 6 new skies, endless escalation.
- **R15-R16**: beacon/gate de-white-walled, cloud sea as a floor, bead route, courses +30 %,
  HUD + start screen rebuilt; no dead clicks, chain system resurrected, scale +28 %, cape rebuilt.
- **R17**: THE LIGHT AND THE IMAGE — light rig restored, palette to stone, courier rebuilt
  (12 parts + riding light), cloud deck cooled, key-art start screen.
- **R18**: THE TEMPEST PACK — ARC LANCES, CHRONO SHARDS, skies 16-18, 3 more mutators.
- **R19**: the clock finally bites, the chain became a draining live meter, per-sky TARGET,
  an S/A/B/C rank, float text pushed out of the aim corridor, pooled screen flash.
- **R20**: fixed the win-panel TypeError (the game never ended), the end shot, the white-wall
  beacon beam, the white gate panes, bloom threshold, hard cloud-deck edge, sky-select legibility.
- **R21**: a framing lock (`camPan` projects the courier onto a chosen screen point), route bias,
  the rope became a lit core + additive sheath, the HUD cut to 8 elements, the TARGET made
  reachable, shock rings turned into a punch, the mantle given a swallowtail hem.

## R22 — THE ART PASS: NOTHING IS A PLACEHOLDER ANY MORE
Focus: visual quality. Every item below was visible in a plain screenshot of sky 1.

### The 10 worst things I saw
1. **EVERY TREE WAS ONE PALE CONE ON A BROWN STICK.** The single most obviously generated asset
   in the game, on every island top, at every camera angle. Half of them were pale lime
   (`tr2` was a straight 0.70 of the sky's brightest hex) and glowed against the sunset.
2. **THE ISLAND TOP WAS A FLAT GREEN TABLECLOTH.** One hue, one sine patch, no contact shadows,
   no value structure — and a hard 16-gon cut at the rim, so every isle was a dinner plate.
3. **THE ISLAND KEEL WAS A PALE CREAM WAFFLE CONE** — the brightest thing in the frame under the
   turf. The strata bands were a 40 % step blurred over interpolated rows, i.e. invisible.
4. **THE COURIER WAS A BLACK BLOB WITH A RED SQUARE ON HIS BACK.** Near-black cloak + near-black
   boots + near-black helmet merged into one dark mass; the flat crimson mantle read as a plank.
5. **THE RING INTERIOR WAS A LENS SMEUDG.** A soft radial sprite inside the torus; the thing you
   look at every second of the game had a smudge in the middle of it.
6. **TWO GREY PILLS STACKED AT THE BOTTOM OF THE SCREEN.** R16 "fixed" this with an opacity
   hand-over that never landed, so "HOLD TO HOOK" sat on top of the level tip all run.
7. **THE HUD WAS TRANSPARENT ENOUGH TO EAT ITSELF.** A bloomed gold ring behind the clock chip
   bled through it and turned the countdown — the only fail condition — into a ghost. The ring-
   behind-the-clock fade dropped the whole centre column to 0.2 opacity, i.e. unreadable.
8. **THE TARGET CHIP SAID "TARGET —" FOR THE FIRST TEN SECONDS.** A placeholder dash where the
   goal should be, on the very first frame of every sky.
9. **THE LANDING MARKER WAS A 9 M PALE MINT DONUT.** On a 5 m island it covered the whole top and
   read as a debug gizmo painted on the ground.
10. **THE FAR ISLES WERE NEAR-WHITE PAPER SCRAPS** and the sun was a flat white blob with no
    rays — the sky behind the course was dead space, and the horizon banded.

### R22 — what I changed
- **TREES ARE FOUR SPECIES NOW.** `tree()` was rewritten: a tiered conifer with a drooping skirt
  and a jittered 9-gon profile, a broadleaf crown of five blobby icosahedron lobes on branch
  stubs, a bare wind-spire with offset limbs, and a low clumped shrub. Tapered, slightly bent
  bark with a root flare and a lit side; foliage dark at the base, warm at the tips; every tree
  leans and rotates by seed. A bare spire under 0.62 m is demoted to a broadleaf so no small
  tree is a stick. Islands now carry a GROVE (1-3 trees + 3 saplings) instead of one cone.
- **THE TURF HAS STRUCTURE.** Three noise scales (broad dry/wet patches, mid mottling, fine
  speckle), a dry ochre patch colour pulled from the sky's own horizon, a warm cast on the sun
  side and a cool one in the shade, and **baked contact-shadow pools** under every tree and
  boulder — the prop layout is deterministic from the seed, so the pools are baked into the
  cap's vertex colours for free. The whole turf value came down ~30 % so it stops being the
  brightest thing in the frame, and a 44-tongue grass fringe now hangs over the rim so the
  coastline is not a straight cut.
- **THE KEEL IS STONE.** Rock value 1.05 -> 0.82 of a desaturated hex and the strata step widened
  to 1.38 / 0.66, so the bands read as geology. Islands now look like weathered spires.
- **THE COURIER READS.** The dark masses were lifted into warm charcoal with real value steps:
  pale boot soles, lit cuffs, a brighter teal suit, an amber trim line up the back, and a mantle
  in a lighter crimson with a lit hem and baked fold shading. He is a figure, not a blob.
- **THE RING IS A PORTAL.** The smudge sprite is gone; the hole now holds an additive shader —
  three counter-rotating SPIRALLING arms (rr inside the phase), a hot inner rim, and a soft warm
  fill, with a clear centre so you can always see what you are flying through.
- **ONE BOTTOM PILL, ENFORCED.** The tip/prompt hand-over is a hard `display` switch now.
- **THE HUD IS SOLID.** Chips went to 90-99 % opacity, the clock plate is opaque, the
  ring-behind-the-clock fade is 0.55 instead of 0.2, and the PAR chip is a real plate. The
  TARGET chip shows `0 / N` from the first frame instead of a dash.
- **THE LANDING MARKER IS A RETICLE** (0.55-1.05 scale, 0.30 opacity) instead of a 9 m donut.
- **THE SKY HAS ATMOSPHERE.** Crepuscular god-rays drawn with angular noise around the sun axis,
  a tighter three-term corona, a warm dust band on the sun side, and double the dither so the
  horizon no longer bands. Far isles are darker and cooler silhouettes (facet shade 0.62 -> 0.44,
  haze mix 0.42 -> 0.28). Grade saturation 1.26 -> 1.14.
- **AN ORB CAN NO LONGER SWALLOW THE SCREEN.** The collect magnet could sling an orb past the
  player into the lens, where a 1.8 m orb filled a quarter of the frame as a pale cyan blob.
  Orbs within 8 m of the camera are hidden.

## Verified with shot.mjs (zero console errors in every run)
Start screen · sky select (18 cards + 5 suits) · sky 1 launch, hook, swing, flight x4, chain
meter, landing · `#win` panel (3 stars + rank + challenges) · manual hold/release with the real
mouse. 20+ screenshots reviewed as a harsh reviewer, each fix re-shot.

## Still weak (honest — R23 starts here)
- **THE COURSE IS STILL A TIGHT VERTICAL COLUMN.** Rings sit 20-25 m apart directly above each
  other, so the route projects as a ladder in the middle of the frame. Carried since R21 and
  untouched — a wider S-curve with real lateral spread is still the biggest composition win left.
- **THE MID-FRAME IS EMPTY.** Half of every in-flight frame is cloud sea with nothing in it.
  The scenery layers are all beyond 150 m; a NEAR parallax band (cloud banks, drifting rocks,
  birds) between the player and the far isles would fill it.
- **THE GRASS IS STILL ONE MATERIAL.** The value and the shadow pools help, but at a grazing
  angle the cap is a single flat-shaded surface. Real grass geometry (instanced blades on the
  near isles only) or a cap shader with a noise normal would finish the job.
- **NO TOUCH CONTROLS**, and the bot still never touches a well, a runway, an ice isle, a lance
  or a shard — R13/R14/R18 content remains unproven live.
- **NO FPS COUNTER / NO PERF PROOF.** The new tree geometry (4 species, more parts), the 44-blade
  fringe and the ring shader have never been measured; per-island prop count went up.
- **THE SKY SELECT SCREEN IS DRAB.** Nineteen identical purple cards over a blurred still. It is
  the second screen you see and it has no art direction at all.
- **THE COURIER STILL HAS NO FACE OR ANIMATION** beyond a bob and a mantle wave — no swing pose,
  no arm reach toward the hooked ring.
- **THE ICE, CRUMBLE AND GATE SKIES WERE NOT RE-SHOT THIS ROUND.** The turf/keel/tree changes
  touch them, but only sky 1 and the win panel were verified live in R22.
