# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY-THREE** paper-cut canyons PLUS an endless mode, **THE DRIFT** — short **LEGS** (~620 m)
that each pay a clear bonus. Fly the stone, ride the thermals, scoop embers, thread the golden
gates, dodge windmills / fire vents / wisps / crows / kiln fireballs / dust devils / cinder rain /
THE BACKDRAFT / THE ARC / THE CRUSH / THE CINDER HOUND / THE MAW, grab the caged lanterns, and
light the beacon. **Three BOUNTIES per canyon** = the stars, a letter rank (D→S, live in the HUD),
a best score per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO.
Test line: `node shot.mjs games/balloon/index.html 3 "eval:[window.__eb.startLevel(0,false)]" wait:2500`

## Old rounds, condensed
- **R1-R6** — unplayable demo -> a real game: flight model, camera, menus, juice, HUD, skins; then
  content (geysers, mills, gates, wisps), a beat-based course generator, instanced buttes.
- **R7 / R12 / R17 — art direction**: stone fBm + butte textures, the balloon rebuilt (lathe profile,
  gores, crown, cables, burner), the light rig, instanced mesas, a lit cloud deck, UI recut from
  fired clay, bloom + a custom grade pass, ink outlines on lethal stone.
- **R8 / R13 / R18 — content**: crows, kilns, dust devils, cinder rain, lantern charms, THE BACKDRAFT,
  THE ARC, THE CRUSH; twenty canyons in all.
- **R9-R11, R15, R16 — readability and feel**: readable rings, `#floorshade`, one HUD panel, key-cap
  control row, a four-ember opening comb, ember magnetism, cast shadow, risk-pays shaving.
- **R14 — depth**: three named bounties per canyon that tick off live and become the stars, badges on
  the level-select card, chain milestones, slow-mo catch.
- **R19 — ENDLESS DRIFT**: streamed legs, distance banked into `P.legOff`, per-leg escalation.
- **R20 / R21 — playthrough polish**: screen-space camera anchor, burner moved into the open gap,
  PULL UP demoted, scoring re-balanced, tutorial dies on first burn, level select rebuilt.
- **R22 — art direction**: real `scene.fog`, bare snags, floor ripples, a near boulder field, the
  burner rewritten as an fbm fire shader, a fresnel rim, one instrument dock.
- **R23 — two new predators**: THE CINDER HOUND and THE MAW, canyons 21-23, eight new beats.
- **R24 — FUN AND DEPTH**: the live RANK ladder chip, drift legs cut to 620 m, leg-clear bonuses,
  per-theme `STONE_BASE` rock, the MAW hum.
- **R25 — the world stops being one colour**: `groundTexture` from the theme, the HOUND given a
  silhouette, the MAW turned into paper-cut black, a toast QUEUE, a labelled CHAIN dock.
- **R26 — the core verb was invisible**: the burner rebuilt at the geometry level (it had been an
  8-px hairline hidden inside the basket), a fire-light pool on the floor, the envelope glows from
  inside while burning, the CHAIN dock stopped lying, the toast became a real plaque, the level
  select says "start here" once.

---

## Round 27 (this round) — ART DIRECTION: the frame had no light, no depth and one hue

### The 10 worst problems I saw (from 13 screenshots)
1. **THE BACKGROUND MESA LAYERS WERE PALE CARDBOARD BOXES.** Four rows of flat-topped cream
   rectangles with no strata, no shading and hard edges — the brightest object in the frame in every
   single shot, and the direct cause of R25's "amber columns" complaint. Proven, not guessed: hiding
   `world.children[3..6]` makes the same canyon genuinely beautiful; hiding only `[5,6]` leaves the
   boxes. Three causes: albedo at 0.62 of the stone tint lit straight down the +z facet by a 1.15
   cool fill, a stone map at repeat 3x5 stretching into 15-metre blobs, and fog starting at 44 units
   with a 0.72-lightness desaturated pink so every facet took 25-48% straight white.
2. **THE LIGHT HAD NO SOURCE.** There was a sun in the code all along — but at `y = ceiling*0.58 ≈ 15`,
   i.e. BELOW every ridge in the game, on the OPPOSITE side of the frame from the directional light,
   with `renderOrder -20`. It has never been visible once in twenty-six rounds.
3. **THE GRADE MADE EVERY PIXEL THE SAME HUE.** "Warm the highlights, cool the shadows" was a 4% blue
   nudge, so after twenty-six rounds the whole game was terracotta: rock, ground, sky, clouds, HUD.
4. **THERE WAS NO FOREGROUND.** Every frame was sky / rock / balloon / rock / an empty dark band.
   Nothing was ever in front of the flight lane, so the shot had no depth stack and no scale cue.
5. **THE CHECKPOINT LANTERN WAS A BARE LIGHT BULB ON A STICK** — `color:0xffffff` plus a 1.35 emissive
   clipped the ribbed paper straight to white. It read as a lollipop and was the second-brightest
   thing in the frame.
6. **THE DEAD SNAGS WERE PALE BROWN WIRES.** They stood at the rock's own value, so against a lit
   sunset sky they had no silhouette at all and read as scribbles.
7. **THE BOUNTY PANEL WAS THE LEAST READABLE PLATE ON SCREEN** — a 46%-opacity grey-brown smudge with
   `#a8836d` counters. It is the second-most important thing in the HUD.
8. **MEADOW DAWN AND DUSK — the first canyon a player ever sees and the whole Drift — were the two
   muddiest palettes in the game**: near-black violet hills against a desaturated mauve sky.
9. **THE SUN WAS TWICE-BOOKED.** Once the new sun existed the old buried one was still in the world,
   so any future fix would have produced two suns.
10. **THE TOP OF THE FRAME WAS A DIRTY SMEAR.** The cirrus band is additive white-ish puffs at 0.24
    over a dark zenith, which is why every screenshot has a pale stain across the upper third.

### What changed
- **THE CARDBOARD BOXES ARE DEAD.** Fog pushed out to `104 → 330` with a darker, more saturated valley
  dust (`l` capped 0.52 instead of 0.72), the stone map on the buttes lifted to repeat 7x11, and the
  four layer albedos re-ramped as a proper aerial-perspective value stack (skirt 0.19 → near 0.21 →
  mid 0.30 → far 0.34, each hazed toward the fog instead of bleached by it). The canyon now reads as
  dark warm rock in front, hazed rock behind — verified by screenshot against the old frame.
- **A REAL SUN.** `buildSun()` builds a radial-gradient disc, a 165-unit atmospheric bloom, a horizon
  smear and five crepuscular shafts, all additive, `fog:false`, occluded by the mesas by depth, and
  hung off `userData.sunLock` so it tracks the camera. Placed at `(-62, 66, -250)` — above the far
  crests, on the same side as the light rig. The old buried sun is deleted.
- **SPLIT TONING IN THE GRADE PASS.** Amber-gold highlights, real TEAL shadows (`vec3(0.72,0.94,1.06)`
  plus a lift), saturation 1.18 → 1.34, a filmic black-point crush. Warm light on cold stone instead
  of one sepia wash.
- **A FOREGROUND PLANE.** 46 near-black eroded butte crowns plus a low scrub ridge at `z = +15`,
  scrolling at `px 1.22` — faster than the world. They only occupy the bottom edge of the frame; the
  corridor is untouched. First time in twenty-seven rounds anything has been in front of the balloon.
- **THE LANTERN IS AMBER PAPER** (`color:0xffb877`, emissive 0.72) so the ribs and cage bands read.
- **THE SNAGS ARE SILHOUETTES** (albedo x0.52).
- **THE BOUNTY PLATE** got an ember accent spine, a solid gradient plate, 12.5px cream type and amber
  counters.
- **DAWN AND DUSK LIFTED a full value** with a real cool-warm split (indigo zenith → rose break →
  amber horizon) and matching brighter hills / fog / sun / exposure.

### Still weak — start the next round here
- **THE SUN STILL DIES IN THE CLOUDY CANYONS.** It is clearly visible in warm/amber/dusk (verified on
  THERMALS) but MEADOW DAWN's cirrus deck is dense enough to wash it to a smear behind the balloon.
  The cloud band needs its own opacity/value ramp per theme, or the deck needs to sit higher.
- **THE TOP THIRD IS STILL A PALE SMEAR.** Problem #10 above is only half fixed — the cirrus is still
  additive puffs at 0.24 with no value ramp, so it reads as a stain rather than as cloud.
- **THE FRAME IS STILL DARKER THAN IT WANTS TO BE.** The mesa ramp fixed the cardboard but overcorrected
  in the violet themes: canyon 1 is now moodier than it is warm. A per-theme brightness on the mesa
  ramp (not a global one) is the next lever.
- **THE FOREGROUND BAND IS A SINGLE HARD-WIRED HEIGHT.** It works at `camY ≈ 8` and I only tuned it for
  one camera height; at the top of a climb it may pop into frame. Needs a `camY`-linked y offset.
- **THE GOLDEN GATES ARE STILL FLAT CIRCLES** (owed since R25): no plane, no inner wall, no thread beat.
- **CROWS ARE STILL UNREADABLE SMUDGES** against dark rock, and the HOUND still only charges head-on.
- **THE MAW HAS STILL NEVER BEEN SEEN IN A SCREENSHOT** (canyon 22 has not been flown since R24).
- **THE ENDLESS CARD ON LEVEL SELECT IS STILL A FULL-HEIGHT EMPTY PANEL**, there is still no scroll
  affordance for 23 cards, and skins are still a text counter, not swatches.
- **THE EMBERS ARE STILL HARD-EDGED YELLOW DIAMONDS** with a soft halo behind them — they want a real
  glow core and a little squash, not a billboarded quad.
- **STILL OWED FROM R22**: mid-distance stone detail on the near layers (the 7x11 map helped, the
  skirt is still facet-flat), and the backdraft's flat leading edge.
