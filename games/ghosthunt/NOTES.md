# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass spirit lamp in your hand and a viewfinder. Aim, CLICK, the wisp bursts
into sparks and "+100" floats up. 11 floors, 13 wisp species + the house throwing furniture,
per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties, star-gated
RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor, best scores saved. `#all`
opens every floor.

## Rounds 0-18 (summary)
- **R0-R2** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; art pass, viewfinder HUD.
- **R3-R5** species table + per-floor `mix`, endless Vigil waves; readability + juice + goals;
  capture shockwave/suck/hit-stop.
- **R6-R8** bug/controls round; per-floor palettes, real wood/wall/stone/rug textures, brass UI;
  MIRROR echoes, SWORN chained pair, floor 9 CHAPEL.
- **R9-R11** per-floor CURSES with multipliers, EMBER, RELOADS, pars; robe geometry, torch
  exposure, curse banner, camera recoil + muzzle light, footsteps.
- **R12-R13** lighting (cool moon fill, floor hues), LEECH, THIEF, POLTERGEISTS, floor 10
  BALLROOM, fifth bounty, five-chip HUD.
- **R14-R15** pointer-lock whip fixed; THE HOUSE WAKES; telegraphy; TARGET + rank; trail + chip
  collisions; wisp shader = fresnel smoke; brass win/lose/pause cards; moonlit windows.
- **R16** the TORCH view-model built; the impossible volumetric cone deleted; guard band.
- **R17** art direction: blacks restored, torch rebuilt as a Victorian lamp, candle lathes, brass
  player chrome, edge markers clamped to a HUD-safe rect.
- **R18** SCREECH + VEIL species, FLOOR 11 THE SEANCE ROOM, the interactive SEANCE TABLE, the
  gauntleted hand on the lamp, wisp hands, level-grid swatches.
- **R19** PACING: the floor is played in BATCHES of 6 with a staged release, progress is counted
  in CAPTURES (no more soft-lock), ONE message lane, bounties moved inside the floor plaque,
  real thrown furniture (chair / mirror / candelabrum), point-size clamp, wave rank for the Vigil.

## Round 20 — full-playthrough polish (this round)
Focus: play it start-to-finish and fix every rough edge. 8+ screenshots read on the menu, floor 1
(look / walk / snap / sense), floors 5, 8, 9, 10, 11, poltergeists in the air, a near wisp, the
Vigil, pause, win, lose and the floor grid.

### The ten problems I could see, and what I did
1. **A CLASS-NAME COLLISION HAD BEEN PAINTING WHITE CARDS OVER THE GAME FOR SIX ROUNDS.** The
   poltergeist edge markers were `className = 'arw pol' / 'ard pol'` ("pol" = POLTERGEIST) but
   `.pol` was already the **captured-polaroid** style (`.pol{width:52px;height:66px;
   background:#e9e2d2}`). Measured: `.arw.pol` was **117x102 px** and `.ard.pol` **77x78 px** —
   every incoming marker was a cream-white CARD with a shadow, parked at the screen edge and
   following the thrown furniture. This is the "white card blotting out the room", and it is why
   R19 concluded the house was throwing "shapes that read as flying cards". **Fixed:** markers are
   `.thr` now; verified 0x0 before layout.
2. **THE MOON FILL WAS FLATTENING EVERY FLOOR.** `fill .86 + fill2 .30` directionals (no falloff)
   on top of ambient .62 / hemi .95 lit every floor plane equally: rugs became flat blue-purple
   rectangles with hard edges and the halls read as a lit carpentry shop. Proved it by zeroing
   the directionals in a live shot. **Fixed:** fill .46 / fill2 .15 / amb .50 / hemi .74 — the
   value now comes from the candles and the torch, and the blacks are back.
3. **THE WISP AT 3-5 m WAS STILL A PALE BALLOON** (the top complaint for five rounds). The shader
   had no idea how far away it was. **Fixed: a real VALUE pass.** `vDist` is now a varying; close
   up, the folds deepen (a second, higher-contrast fold term weighted by `near`), the cloth is
   multiplied down 34%, the rim light nearly doubles, the mid-body thins to vapour, and under
   1.85 m the figure DISSOLVES instead of becoming a 700 px pale sheet across the lens. A wisp at
   4 m now reads as a dark hooded figure with amber eyes.
4. **THE THROWN FURNITURE WAS BLOWN OUT TO WHITE.** 0x4a3220 wood + an emissive lift, lit by a
   235 cd spot at 7 m, smeared by bloom. **Fixed:** albedo down (wood 0x2e1e12 / brass 0x8a6a24),
   the mirror pane is a dark sheet, the halo sprite is .42 opacity instead of .6, and the four
   hard-coded `scale 1.7`s became one `POLT_S = 1.05`.
5. **THE HAND WAS A BLACK WEDGE, THEN (after the first fix) A GOLD BLOB.** R18's gauntlet was
   drawn at #0b0806-#6a4a34 — the darkest thing in the room. **Fixed:** the leather/brass gradient
   is lifted to a mid value so it reads as a gauntlet catching the lamp, and the sleeve is shorter
   and tapered so it exits the frame instead of filling the corner.
6. **THE CURSE / WAVE BANNER PRINTED THROUGH THE FLOOR PLAQUE.** 46 px centred type at 14% meets a
   five-order plaque at y=190 on the 16-wisp floors: "CURSE · THE UNHOLY HOUR" over "NOT TOUCHED".
   **Fixed:** while a banner is up the ORDERS list collapses (`max-height:0`, animated) so the
   plaque shrinks and the banner owns the frame; it comes back 2 s later. Banner type 39 px.
7. **"IT IS INSIDE YOUR GUARD — SNAP" SAID THAT BUT NEVER WHERE.** The wisp is usually behind or
   beside you, so the fix was a blind 180. **Fixed:** the band now computes the bearing and prints
   "IN FRONT OF YOU / ON YOUR LEFT / ON YOUR RIGHT / BEHIND YOU — TURN AND SNAP · 3.7 M", smaller
   and moved down out of the lock bracket's way.
8. **THE FLOOR CLUTTER READ AS LITTER.** 46 paper sheets at #8f8368 — *brighter than the floorboards
   they lay on* — plus bright books, sprinkled from 6 m out. **Fixed:** 24 sheets at #4e4636,
   books darkened, everything pushed past 8-9 m.
9. **THE HOUSE WAKED AT THREE SECONDS ON THE SMALL FLOORS.** "Half the floor" on a 4-wisp floor is
   TWO catches, so floor 1 was screaming and charging before you had aimed once. **Fixed:** the
   wake needs 18 s AND 3 captures.
10. **TWO MORE SMALL BROKEN THINGS FOUND BY PLAYING.** (a) An empty `#rule` / `#bounties` still
    painted its brass hairline, so the Vigil's plaque showed two ruled empty rows — `:empty` now
    hides them. (b) The `banner` class was never cleared on restart/pause, which would have left
    the orders list hidden forever.

### Verified this round
Zero console errors and a steady 60.0 fps on: menu, floor grid, floor 1 (walk / look / snap /
spirit sense / pause), floors 5, 8, 9, 10, 11, the Vigil, three poltergeists in the air, a wisp at
3.4 m, the win card (S, 3 stars) and the lose card, and NEXT FLOOR from the win card into floor 5.

## Still weak (start the next round here)
- **THE ROOM IS STILL A STAGE IN A VOID.** Lighting is much better, but the ceiling is still a
  black plane, the far wall still dissolves on the left half of the wide floors, and the middle
  20 m is bare boards. This is still the single biggest visual weakness.
- **THE HAND STILL READS AS AN OBJECT, NOT A HAND.** It is legible now, but the fingers are tubes
  on a stick and the wrist joint is visible; it needs a real knuckle/finger sculpt or a mitten
  silhouette that reads at a glance.
- **THE SEANCE TABLE HAS STILL NEVER BEEN SEEN IN PLAY.** Still no teleport hook to stand at it.
- **SCREECH AND VEIL ARE STILL UNVERIFIED.** Never seen a maw open, a white-out or a veil fold.
- **TWO FLOORS SHARE ONE PALETTE.** Floor 5 (CELLAR) and floor 11 (SEANCE) are both sick green;
  the green is also very saturated and flat on the right half of both.
- **NO NEW REWARD STRUCTURE.** Stars gate three reloads and nothing else: no species medals, no
  15/25/33-star unlocks, no run challenge.
- **AUDIO IS STILL ALL STINGS.** The procedural score has never been touched.
- **THE DIFFICULTY CURVE IS STILL LINEAR IN COUNT.** Batches fixed the pacing but every floor is
  still "more of the same, slightly faster". Two floors need a genuinely different rule.
- **THE LOCK BRACKET IS A FEW PX OFF THE FIGURE** at close range because the near-fade eats the
  hem; the bracket hugs the aim point, not the visible silhouette.
- **THE LEVEL GRID LEAVES THE BOTTOM HALF OF THE SCREEN EMPTY** and the cards are text-dense.
