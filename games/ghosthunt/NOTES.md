# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass spirit lamp in your hand and a viewfinder. Aim, CLICK, the wisp bursts
into sparks and "+100" floats up. 11 floors, 13 wisp species + the house throwing furniture,
per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties, star-gated
RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor, best scores saved. `#all`
opens every floor.

## Rounds 0-20 (summary)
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
- **R16-R17** the TORCH view-model; blacks restored, torch rebuilt as a Victorian lamp, candle
  lathes, brass player chrome, edge markers clamped to a HUD-safe rect.
- **R18** SCREECH + VEIL species, FLOOR 11 THE SEANCE ROOM, the interactive SEANCE TABLE, the
  gauntleted hand on the lamp, wisp hands, level-grid swatches.
- **R19** PACING: batches of 6, progress in CAPTURES, one message lane, real thrown furniture,
  point-size clamp, wave rank for the Vigil.
- **R20** the `.pol` CSS collision (white cards over the game for six rounds), the flattened moon
  fill, a real VALUE pass on the wisp shader, blown-out furniture, the black gauntlet wedge, the
  curse banner over the floor plaque, floor clutter darkened.

## Round 21 — bugs, controls, camera and game feel
Responsive-first pass. Found the real cause of the "glowing balloon wisp" that 20 rounds had
missed: the rim peaked at **2.44x** the rim colour on a body with a **.34 alpha floor** — brighter
than the room and see-through in the middle. Dark-core pass (cloth x.58, `pow(f,3.2)` rim, alpha
floor .58), aura shell .55 -> .22, score-float collision resolver, combo moved off the score
lane, sense callout lane raised, lock bracket re-aimed to the middle of the silhouette, objective
bar widened, capture bursts shrunk, menu condensed to four species.

## Round 22 — ART DIRECTION (this round)
Focus: nothing may look placeholder, flat or debug-like. Played with real input on floor 1
(menu, walk, look, snap, sense, capture, floor grid) and reviewed eight PNGs as a harsh reviewer.

### The ten problems I could see, and what I did
1. **A wisp at 1.4 m was a pale glass DOME over the entire lens with two cartoon headlights.**
   R21 started the dissolve at 1.55 m — *inside* the figure, so a point-blank wisp was still 86%
   opaque and 1.9 m tall at arm's length. The robe now fades `smoothstep(1.30, 3.05, dist)`, the
   aura shell `1.5 -> 3.4`, the cowl got a `vDist` fade of its own, the eyes/eye-glow sprites and
   the cowl brim fade out with `clamp((dist-1.55)/1.5)`. A wisp inside your personal space is now
   a shove and a heartbeat, not a bedsheet. THEN IT CAME BACK AND I FOUND THE REAL CULPRIT: the
   SPIRIT-SENSE halo — a 2.5-4 m additive sprite with `depthTest:false` — is never range-clamped,
   so with Q up it painted a pale disc over half the frame at any distance. It is gated by
   `clamp((dist-1.9)/1.9)` now, along with its scale.
2. **The cloth rendered as a woven PLAID SWATCH.** `sin(vAng*9)` folds crossed with a
   `sin(vY*20)` horizontal band = a grid, and with fresnel on top it looked like a checked shirt.
   Folds are now 6 soft lobes at low contrast, the drape band is `.94 +- .06` at a third of the
   frequency, and the vertical striations are half as deep. It reads as drapery, not fabric swatch.
3. **THE SILHOUETTE WAS A BOTTLE.** The notes had said "fins, not sleeves" for three rounds and
   nobody had added arms. There are now real hanging sleeves (a shared lathe: shoulder joint ->
   tapered arm -> bell cuff) placed at **x +-0.485, i.e. OUTSIDE the 0.43-wide mantle** — the
   first attempt was buried inside the cloak and changed nothing — plus a cowl BRIM (half-torus)
   jutting over the face so the head has a shadow line instead of a smooth alien dome.
4. **The lamp view-model was the darkest object in the game.** Every `shade()` ramp started at
   `#05060a`-`#140e05`, so in a candlelit hall the thing you are holding was a black pipe. All
   five ramps lifted a stop and a half; the blued steel is a dark BRONZE now (full blue read as
   plumbing), and the .255 m coat sleeve that crossed the whole bottom-right corner is a .15 m cuff
   that exits the frame.
5. **THE MIDDLE OF EVERY HALL WAS A HARD BLACK BAND.** At moon-fill .46/.15 every partition,
   pillar and chair back between the torch pool and the far wall rendered as a solid bar of
   nothing, splitting the frame into lit floor / black stripe / dark ceiling. The key is .66/.26
   and every partition carries a wall-tinted emissive, so the middle distance reads as
   silhouettes with an edge.
6. **The ceiling was a black plane and the top third of the frame was void.** Plaster emissive
   .085 -> .19; the beams and the crown moulding now read against it.
7. **The floor turned into a flat LAVENDER sheet** once the moon key came back up (exactly the
   R20 failure mode). Boards are a stop darker and roughness .46 -> .62, so the cool light is a
   sheen on wax instead of a purple carpet.
8. **The captured polaroids were the brightest pixels in the frame** — two #e9e2d2 white ID cards
   parked in the corner. Aged sepia with a brass edge, 52x66 -> 46x60.
9. **The objective — the one thing you must always know — was smaller than the bounty list.**
   12 px muted tan -> 14 px #f6e6bd, brighter border, more padding, a little more tracking.
10. **Four white "pearls" floated around each wisp.** The R22 sleeve hands were first built as
    bright basic spheres and read as floating beads at 15 m; they now use the robe shader.

### Verified this round
Zero console errors on: the menu, the floor grid with `#all`, and four real-input runs of floor 1
(HUNT -> W -> drag-look -> snap -> capture -> bounty banner -> combo), plus a point-blank wisp.

## Still weak (start the next round here)
- **THE ROOM IS STILL A STAGE IN A VOID.** The ceiling and the middle distance are better, but
  the far 20 m is still unlit architecture and the hall has no foreground framing (no doorway,
  arch, banister or hanging sheet you ever walk *under*). Biggest remaining environment weakness.
- **THE HAND STILL READS AS AN OBJECT** — better lit, but it is still tubes on a stick with a
  visible wrist joint; no fingers wrapping the grip.
- **THE WISP IS BETTER BUT STILL NOT GREAT UP CLOSE.** At 4-8 m the sleeves read; at 2-3 m the
  body is a soft blob because the whole figure is dissolving. It needs a closer-range LOD, not a
  fade.
- **THE SEANCE TABLE HAS STILL NEVER BEEN SEEN IN PLAY** — no teleport hook to stand at it.
- **SCREECH AND VEIL ARE STILL UNVERIFIED** visually (never saw a maw open or a veil fold).
- **BLOWOUTS:** a flash-snap or a nearby chandelier still blooms to a white sun in the middle of
  the frame; the bloom threshold needs to ride the exposure.
- **FLOOR 11 IS STILL SATURATED SICK GREEN** and floors 5/11 share it.
- **THE LEVEL-SELECT GRID IS A WALL OF TEXT** with an empty bottom half; the swatch bar is 4 px.
- **NO NEW REWARD STRUCTURE** beyond three star-gated reloads; **AUDIO IS ALL STINGS** (the
  procedural score has never been heard in a review); **THE DIFFICULTY CURVE IS STILL LINEAR IN
  COUNT**; **THE POLTERGEIST THROW IS STILL HARD TO READ** in the dark.
