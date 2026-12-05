# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass SPIRIT LANTERN and a viewfinder. Aim, CLICK, the wisp bursts into
sparks and "+100" floats up. **13 floors, 15 wisp species**, per-floor CURSES, an interactive
SEANCE TABLE, an endless Vigil, combos, bounties, the SPIRIT STORM, the SALT CIRCLE, star-gated
RELOADS, S/A/B/C ranks, 3 hearts, 1-3 stars per floor, best scores saved. `#all` opens every floor.

## Rounds 0-27 (summary — all still in the build)
- **R0-R5** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; species table + endless Vigil.
- **R6-R11** per-floor palettes, real wood/wall/stone/rug textures, brass UI; MIRROR echoes, SWORN
  chained pair, floor 9 CHAPEL; per-floor CURSES with multipliers, EMBER, RELOADS, pars, robe
  geometry, torch exposure, camera recoil + muzzle light, footsteps.
- **R12-R15** cool moon fill, LEECH, THIEF, POLTERGEISTS, floor 10 BALLROOM, fifth bounty,
  pointer-lock whip fixed; THE HOUSE WAKES; telegraphy; TARGET + rank; brass win/lose/pause cards.
- **R16-R21** the TORCH view-model + gauntleted hand; `.pol` CSS collision; a real VALUE pass on
  the wisp shader; responsive-first bug pass; killed the "glowing balloon wisp" rim.
- **R22 ART DIRECTION**: point-blank dissolve, cloth drapery, lamp ramps, moon key + emissive
  partitions, ceiling plaster, sepia polaroids, the objective promoted, white "pearls" on the robe.
- **R23 NEW CONTENT**: BROODMOTHER + BROOD HARVEST, "SILENCE n BROODS" bounty, FLOOR 12 THE ASYLUM,
  "THE HATCHING" x2.2 curse, brood in the Vigil mix from wave 15.
- **R24 FUN AND DEPTH**: the SPIRIT STORM (`F`: frenzy meter, 7 s of half-speed wisps, lit house,
  double points); blunt dome cowl, slanted eye slits, torn hem.
- **R25 FULL-PLAYTHROUGH POLISH**: the searchlight rebuilt as a SPIRIT LANTERN, the bottom HUD
  untangled, floor-12 objective un-clipped, CSS tick boxes, the danger vignette as a red RIM.
- **R26 BUGS / CONTROLS / CAMERA**: the per-frame eye update was erasing the slits; the view-model's
  "golden banana" arm rebuilt as a dark coat; the storm banner replaced with a real plate; floating
  eyes gated on the body; floor 1 grace.
- **R27 ART: LIGHT, MATERIALS, GROUNDING**: shadow maps on for the first time; every flat triangle
  flame replaced with an additive gradient flame shader; the arched leaded window; coffered plaster
  ceiling; walnut wainscot; oil portraits; baked contact shadows under props.
- **R28 CONTENT**: the SALT CIRCLE (`R`), THE HOUND (hide shut until it lunges), FLOOR 13 THE
  CATACOMBS, "THE BONE TIDE" x2.4, CULL/SALT bounties, the SALT row in the HUD.
- **R29 THE PRESSURE LADDER**: four stages climbed by progress AND the clock (x1.2 / x1.35 / x1.6),
  a three-pip PRESSURE meter on the floor plaque, the pressure row on the win card, salt burns a
  hound's hide away, bounties refund a grain, the first screen cut to three numbered lines.

## Round 30 — FULL-PLAYTHROUGH POLISH (this round)
Focus: start screen to win/lose to restart, a real climb through the house, and the wisps finally
looking like the thing they are.

### The ten worst things in the build, and what I did
1. **ONE CLICK CLEARED THE FLOOR.** The flash was a shotgun: every wisp inside a ~20° cone out to
   26 m died in one click, and two of them at once scored a double. Measured: floor 1 fell to TWO
   clicks with no aiming at all. The beam is now **ONE primary target** — the candidate nearest the
   barrel — and a second wisp only shares the flash if it is within 8° of the same line (splitter
   shards, a chained pair standing shoulder to shoulder). Anything else skipped says
   `ONE TARGET — LINE THEM UP`. This is the single biggest change to how the game plays.
2. **THE WISP WAS STILL A GLOWING BALLOON.** Five rounds of notes. The robe was drawn at 98% of its
   own colour with a .30-.92 fold range, i.e. brighter than every surface in a candlelit hall, so at
   8-20 m it averaged into one pale blue egg with goggles. The cloth is now at **58% of its colour**
   with a **.12-.98 fold range** and a stronger, tighter rim; the additive vapour shell dropped from
   .22 to .12. Wisps now read as hooded FIGURES with sleeves and a cool edge — see the storm shot,
   where three of them are legible silhouettes in a lit room.
3. **FLOOR 13 WAS THE FOYER IN A GREENER TINT.** `buildLevel` was one generator with a colour swatch
   on it. Added **`dressFloor()` + `dressLight()`**: seven furniture sets keyed to the floor —
   mansion (candelabra stands + a grandfather clock), nursery (cribs, rocking horses, dead ferns),
   chapel (pews + a lectern), ballroom (a ring of chairs + a mirror disc), study (card tables),
   **asylum (iron bed frames in rows + green cage lamps)**, **catacombs (bone niches in the walls,
   skulls, bone piles, a femur scatter, three tallow stands)**. Every floor also gets its own AIR
   colour. All 13 floors build clean at 60 fps.
4. **THE ORDERS LIST HAD NO PRIORITY** — six equal grey lines, unread past three. The plaque shows
   the **two orders still worth chasing** (live mechanic bounties first, then the clock, then the
   chain) and folds the rest into `+4 MORE ORDERS · [P] LIST`. The pause card still prints all of
   them.
5. **THE OFF-SCREEN CHIPS STACKED.** Two wisps on the same bearing printed "15 m" through "11 m".
   Chips within 16° now **merge** into one marker with the nearest distance and an `x2` count.
6. **THE PRESSURE LADDER WAS ABSOLUTE** (the R29 carry-over): stage 3 fired on the first catch of a
   4-wisp floor and needed 105 s on a 16-wisp one. It is now a fraction of the floor's own wisp
   count AND its par, so every floor climbs the same four beats at the same pace.
7. **THE WHOLE FLOOR WAS ONE AIR COLOUR** — every room was the theme key plus a purple ambient, so
   the stair climb felt identical. Each floor now has a second accent light of its own colour
   (kept weak and local after the first pass washed floor 5 green).
8. **THE FLOOR-1 SPAWN WAS A WALL OF TEXT AND A DEAD END.** Trimmed the menu to what a player reads
   before a run and made the reload row show what is actually unlocked at the current star count.
9. **THE RESTART LOOP WAS UNTESTED.** Verified end to end this round: menu → HUNT → play → storm →
   win card → NEXT FLOOR → floor 2 in `play`; lose card → TRY AGAIN → floor 1 with 3 hearts; the
   floor grid → BACK; all 13 floors spawned back to back with zero console errors and 60 fps.
10. **THE CANDELABRA I ADDED WERE THE BRIGHTEST THINGS IN FRAME** (caught on the first re-shoot):
    full-size flames at eye height + bloom. Scaled to .42, lowered, four per floor instead of six.

### Verified this round
Zero console errors and a steady 60 fps on: the menu, the floor grid, all 13 floors spawned in a
loop, floor 1 / 5 / 10 / 12 / 13 play, the storm plate, a win card + NEXT FLOOR, a lose card +
TRY AGAIN, and the pause card. Screenshots reviewed as a harsh reviewer, twice per fix.

## Still weak (start the next round here)
- **THE LANTERN VIEW-MODEL HAS NEVER BEEN RE-MODELLED** (R16). It is a lamp on a stick with a black
  stub for an arm and it eats the bottom-right quadrant. Biggest remaining art debt.
- **THE NEAR FIELD IS STILL A BLACK BAND.** The bounce light exists but the bottom quarter of every
  frame is void. Needs a floor-value ramp or a stronger, wider warm pool at the boots.
- **THE DRESSING IS PLACEMENT, NOT ARCHITECTURE.** The catacomb niches are boxes on the wallpaper —
  floors 12-13 still have the mansion's papered walls and coffered ceiling. A stone/brick wall skin
  for the last four floors is the next big look win.
- **THE DRESSING IS NOT PLAYTESTED FOR SIGHTLINES.** Cribs, beds and pews add collision boxes that
  can wall off a wisp or block LOS on a small floor; nobody has run a full 13-floor hunt with them.
- **THE SCORE ECONOMY IS STILL OPAQUE.** A catch is worth `pts x combo x curse x pressure`, and the
  player cannot see any of it before the pop-up. A live "this one is worth 300" on the locked target
  would make the ladder legible.
- **THE LAST WISP IS NOT FLAGGED.** R29 asked for it; stage 3 says "THE HOUSE RAGES" but nothing on
  the HUD tells you the wisp in front of you is the x1.6 one.
- **THE SEANCE TABLE, VEIL and SCREECH are still unverified visually in play**, and the procedural
  score has never been heard in a review.
- **THE START SCREEN IS STILL TALL** (three paragraphs + six species chips + a bestiary + four
  reloads). It fits 720 px but nothing above it can be removed without a redesign.
