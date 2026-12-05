# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass SPIRIT LANTERN and a viewfinder. Aim, CLICK, the wisp bursts into
sparks and "+100" floats up. **13 floors, 15 wisp species**, per-floor CURSES, an interactive
SEANCE TABLE, an endless Vigil, combos, bounties, the SPIRIT STORM, the SALT CIRCLE, star-gated
RELOADS, S/A/B/C ranks, 3 hearts, 1-3 stars per floor, best scores saved. `#all` opens every floor.

## Rounds 0-29 (summary — all still in the build)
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

## Round 30 — full-playthrough polish
The flash became ONE primary target instead of a 20-degree shotgun; the robe cloth dropped to 58%
of its colour with a .12-.98 fold range; `dressFloor()` gave all 13 floors their own furniture sets
and AIR colour; the orders list folds into two lines; off-screen chips merge; the pressure ladder
became a fraction of each floor; the restart loop was verified end to end.

## Round 31 — BUGS, CONTROLS, CAMERA, GAME FEEL (this round)
Focus: the first ten seconds, and everything janky in the frame while you play them.

### The ten worst things I could see, and what I did
1. **THE WISP YOU WERE AIMING AT WAS ALMOST INVISIBLE.** R29/R30 dropped the body core density to
   .34 so "you see the room through it" — at 8-14 m the target of the whole game dissolved into a
   lit doorway and vanished. The robe core is .62 now (.54 near) and the vapour striation dip is
   .87 instead of .76. Wisps are legible HOODED FIGURES at every hunting distance — the single
   biggest visual change in months.
2. **THE GAME HAD NO FLASH.** A game called FLASH-SNAP whose shot was a sound plus a 200 ms white
   CSS rectangle. There is now a real additive light cone that leaves the lantern, stops ON the
   thing you shot (beamReach = the target's distance, not the wall) and fades in 130 ms.
3. **THREE TEXT BLOCKS PRINTED THROUGH EACH OTHER IN THE MIDDLE OF THE ROOM.** The pressure banner
   sat at 47% of the screen at 39 px, dead across the room you were aiming in, with the float-text
   lane and the "AIM AT A WISP AND CLICK" hint straight through it. The banner is a 560 px PLATE
   under the top HUD, the bottom message lane goes quiet whenever it is up, and the float lane
   starts below it.
4. **YOUR FIRST REWARD WAS A RED ALARM.** On floor 1 the FIRST catch (six seconds in, one wisp of
   four) fired pressure stage 1: red pulse, screen shake, boom, wail. Floor 1 now needs half the
   wisps or 55% of par, and stage 1 is a plate plus a low swell — the house only roars from
   stage 2 up.
5. **THE SCORE ECONOMY WAS STILL A BLACK BOX** (asked for in R29 and R30). The lock bracket now
   quotes the LIVE value — species x combo x curse x pressure x salt x storm — e.g. "10 m · WISP ·
   160 x2", turns gold above 400, and prints "x1.6 LAST" on the final wisp.
6. **THE BOTTOM-RIGHT OF EVERY FRAME WAS A PURE BLACK WEDGE.** The coat sleeve was painted with the
   darkest values in the game and the rig covered a fifth of the frame under the text lane. The
   coat is a warm dark brown now, the sleeve is shorter and squarer to the diagonal, and the whole
   rig moved into the corner at .74 scale.
7. **THE NEAR FIELD WAS STILL A BLACK BAND.** The 8.5 m pool gave the middle distance a value and
   left the boards under your boots flat black. There is now a second, tighter 3.4 m pool at the
   boots that breathes with the flame and kicks on every snap; the wide pool went .15 -> .24.
8. **"IN FRONT OF YOU — SNAP · 4.0 M" POINTED AT EMPTY AIR.** The bearing band was 42 degrees wide
   (so a wisp 38 deg to one side read as "in front"), the distance was measured to a point 1.24 m
   above its head, and wisps behind furniture counted at all. Bands are 26 degrees now, the readout
   is the floor distance, and only a wisp with a CLEAR LINE counts.
9. **"ONE TARGET — LINE THEM UP" SHOUTED A 30-CHARACTER SENTENCE ACROSS THE ROOM** on every
   crowded shot. It is a one-off lesson per run and it says "ONE TARGET ONLY".
10. **THE WIN CARD CONTRADICTED ITSELF**: three gold stars, a B rank and a score under TARGET, with
    nothing explaining that stars come from ORDERS and the letter from the score. The card now says
    "3 of 4 orders cleared · rank is the score".

### Verified this round
Zero console errors on: the menu, the floor grid, floor 1 played from spawn (walk, lock, snap,
combo, bounty callout, pressure plate, storm, salt, spirit sense), the win card, the lose card, the
pause card, and floor 13 with `#all`. 60 fps throughout.

## Still weak (start the next round here)
- **THE ORANGE WASH.** Every floor is still one amber key; the mid-distance fogs into a warm haze
  and the coffered ceiling is the brightest large surface in frame. A cool moon key against the
  candle warm — and a darker ceiling — is the biggest remaining look win.
- **THE VIEW-MODEL IS STILL NOT A HAND.** It is a lantern with a brown wedge. It has been rebuilt
  four times and never once looked right; it needs re-thinking (two hands seen from above and
  behind, or a much smaller lamp held at the very frame edge).
- **PROPS BLOW OUT NEAR THE TORCH.** Cabinets and planks within 3-5 m render as flat salmon slabs
  with no texture read. The 235 cd torch still over-exposes anything with a light albedo.
- **THE DRESSING IS PLACEMENT, NOT ARCHITECTURE** (R30 carry-over): the catacomb niches are boxes on
  the mansion's wallpaper; floors 12-13 still have papered walls and a coffered ceiling.
- **THE DRESSING IS NOT PLAYTESTED FOR SIGHTLINES**: cribs, beds and pews add collision boxes that
  can wall off a wisp; nobody has run a full 13-floor hunt with them.
- **THE SEANCE TABLE, VEIL and SCREECH are still unverified visually in play**, and the procedural
  score has never been heard in a review.
- **THE START SCREEN IS STILL TALL** (three paragraphs + species chips + bestiary + four reloads).
- **THE FIRST-10-SECONDS ARE BETTER BUT NOT GREAT.** One wisp does start 8.5 m dead ahead, but the
  player still spends the first three seconds walking through an empty hall before the first shot.
