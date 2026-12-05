# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass spirit lamp in your hand and a viewfinder. Aim, CLICK, the wisp bursts
into sparks and "+100" floats up. 11 floors, 13 wisp species + the house throwing furniture,
per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties, star-gated
RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor, best scores saved. `#all`
opens every floor.

## Rounds 0-19 (summary)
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
- **R19** PACING: the floor is played in BATCHES of 6 with a staged release, progress is counted
  in CAPTURES (no more soft-lock), ONE message lane, bounties inside the floor plaque, real
  thrown furniture, point-size clamp, wave rank for the Vigil.
- **R20** full-playthrough polish: the `.pol` class collision that painted white cards over the
  game for six rounds; the moon fill flattened every floor; a real VALUE pass on the wisp shader;
  the thrown furniture blown out to white; the gauntlet black wedge; the curse banner printing
  through the floor plaque; the guard band now names the bearing; floor clutter darkened; the
  house no longer wakes at 3 s on the small floors.

## Round 21 — bugs, controls, camera and game feel (this round)
Focus: make the first ten seconds responsive and non-janky. Played start-to-finish with real
input (HUNT -> walk -> drag-look -> snap -> Q -> P), floors 1/5/8/11, win and lose cards.

### The ten problems I could see, and what I did
1. **THE WISP WAS STILL A GLOWING BALLOON — the top complaint for 21 rounds, and I finally found
   the real cause.** Every previous round treated it as a *rim light* problem and kept cranking
   the rim. Measured in GHOST_FS: `uRim * (rim*(.34+.30*near) + pow(rim,3)*(.85+.95*near))` peaks
   at **2.44 x the rim colour** at the silhouette, on a body whose alpha floor was **.34** — so
   the middle of the figure was see-through and the candlelit room showed straight through it,
   while the edge was 2.4x brighter than anything else in the room. Add the additive aura shell
   (alpha .55) and bloom on top and you get a filled glowing disc. **Fixed with a DARK-CORE
   pass:** the cloth is multiplied to .58, the rim becomes `pow(f,3.2)` + a `pow(f,8)` hairline
   (peak ~0.62 instead of 2.44), the ambient `uColor` lift drops from .09 to .035, and the alpha
   floor rises to .58 far / .34 near so the body has a real core and OCCLUDES the room. A wisp at
   7 m is now a dark hooded figure with amber eyes instead of a lamp with a hat on it.
2. **THE ADDITIVE AURA SHELL WAS THE SECOND HALF OF THE BALLOON.** Same diagnosis: a soft
   fresnel disc drawn *over* the whole figure at .55. Now .22 and it only exists past 2.4 m.
3. **POINT-BLANK WAS STILL A PALE SHEET.** The dissolve started at 1.85 m, which is already
   inside the figure. Now `smoothstep(.5,1.55,vDist)` plus a further 30% alpha cut under 3 m —
   at 2.4 m a wisp is a threat you snap, not a bedsheet over the lens.
4. **THE SCORE FLOATS PRINTED THROUGH EACH OTHER.** R20's collision resolver *clamped* the lines
   into a band, and three texts clamped to the same limit landed on the same pixel —
   "BOUNTY · CHAIN x2" was printed straight over "+100" on every chain bounty. **Fixed:** the
   bounty toast left `floatText` entirely and got its own pinned brass line under the floor
   plaque, and the score lane now resolves collisions FIRST (push down 50 px per clash, 240 px
   horizontal test) and only clamps as a last resort, pushing sideways instead of into a
   neighbour. Four stacked captures now read as four clean lines.
5. **THE COMBO READOUT SAT ON TOP OF THE SCORE STACK.** `#combo` was pinned at +66 px from
   centre, exactly where "+300 x3" ends. Moved to +168 px / +96 px, clear of the lane.
6. **"SPIRIT SENSE" WAS UNREADABLE UNDER THE CURSE BANNER.** `floatText` clamped to y=168 and the
   banner occupies y=100..190, so the sense callout printed through "veils fold away twice as
   fast". The lane minimum is now 236, or 322 while a banner is up.
7. **THE LOCK BRACKET WRAPPED THE WRONG PART OF THE FIGURE.** `ghostAim` returned `y + 1.0` and
   the box was 2.45 m at .92 scale, so at 5 m the bracket sat across the wisp's chest with the
   hood above the top corner — the marker read as decoration, not a lock. Aim point is now
   y + 1.24 (the middle of the visible silhouette) and the box is 2.95 m, uncapped down-scale.
8. **THE TOP OBJECTIVE BAR WRAPPED INTO A CRAMPED TWO-LINE BLOCK** at 39vw on the 14-wisp floors,
   squeezing "CAPTURE ALL 14 WISPS · NEW: LEECH · MIRRORS LIE · SWORN: ONE FLASH, BOTH" against
   the floor plaque and the hearts. Widened to 40vw with a taller leading.
9. **THE CAPTURE BURST LITTERED THE ROOM WITH BIG SQUARE STAR SPRITES** that stayed on screen for
   a second and read as debris (the R0 lesson about `THREE.Points` again). Sizes and lifetimes
   cut so a capture is a flash at the wisp, not confetti across the floor.
10. **THE MENU IS A WALL OF TEXT.** 13 species chips + how-to + reloads fill the screen before
    you play; the first thing a new player sees is a spec sheet. Condensed to the four species
    that actually appear on floor 1-3 with a "13 species" line.

### Verified this round
Zero console errors on: the menu, the floor grid, a REAL-INPUT run of floor 1 (click HUNT, hold
W, drag-look, click-snap, Q, P), floors 5 / 8 / 11, spirit sense on a 14-wisp floor, three
poltergeists in the air, the win card (S, 3 stars) and the lose card.

## Still weak (start the next round here)
- **THE WISP SILHOUETTE IS STILL A DOME ON A CONE.** The value problem is finally fixed, but the
  SHAPE is not: the hood is a smooth dome and the mantle reads as two flat translucent fins at
  the shoulders. It needs a real cowl point, a neck gap and sleeves that hang, not fins.
- **THE ROOM IS STILL A STAGE IN A VOID.** The ceiling is a black plane and the middle 20 m of
  every floor is bare boards. Still the biggest ENVIRONMENT weakness after 21 rounds.
- **THE HAND STILL READS AS AN OBJECT, NOT A HAND** — tubes on a stick, visible wrist joint.
- **THE SEANCE TABLE HAS STILL NEVER BEEN SEEN IN PLAY** — no teleport hook to stand at it.
- **SCREECH AND VEIL ARE STILL UNVERIFIED** visually (never saw a maw open or a veil fold).
- **FLOOR 11 IS STILL SATURATED SICK GREEN**, flat on the right half; floors 5 and 11 share it.
- **NO NEW REWARD STRUCTURE.** Stars gate three reloads and nothing else.
- **AUDIO IS STILL ALL STINGS**; the procedural score has never been touched.
- **THE DIFFICULTY CURVE IS STILL LINEAR IN COUNT** — "more of the same, slightly faster".
- **THE POLTERGEIST THROW IS STILL HARD TO READ** — a purple smudge in the dark rather than a
  chair flying at you.
