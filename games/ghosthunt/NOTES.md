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
- **R23 CONTENT**: BROODMOTHER + BROOD HARVEST, "SILENCE n BROODS" bounty, FLOOR 12 THE ASYLUM,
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

## Rounds 28-31 (summary — all still in the build)
- **R28 CONTENT**: the SALT CIRCLE (`R`), THE HOUND (hide shut until it lunges), FLOOR 13 THE
  CATACOMBS, "THE BONE TIDE" x2.4, CULL/SALT bounties, the SALT row in the HUD.
- **R29 THE PRESSURE LADDER**: four stages climbed by progress AND the clock, a three-pip meter on
  the floor plaque, salt burns a hound's hide away, bounties refund a grain.
- **R30 FULL-PLAYTHROUGH POLISH**: the flash became ONE primary target; robe cloth at .62; the
  per-floor furniture sets and AIR colours; off-screen chips merged; restart loop verified.
- **R31 BUGS / CONTROLS / CAMERA / GAME FEEL**: wisps made legible hooded figures at every range,
  a real additive FLASH cone that stops on the target, the pressure banner became a plate under the
  top HUD, floor-1 pressure calmed, the lock bracket quotes the LIVE score value, the coat warm
  brown, a second near pool at the boots, the bearing band narrowed to 26 degrees.

## Round 32 — ART DIRECTION: THE COOL/WARM SPLIT (this round)
Focus: lighting, materials, colour, effects, HUD. Nothing may look placeholder, flat or debug-like.

### The ten worst things I could see, and what I did
1. **THE WHOLE GAME WAS ONE ORANGE WASH.** A single 235 cd amber spot was the only light with a
   falloff, so walls, ceiling, floor and props were all the same warm brown at the same value. The
   lantern is 150 cd in a tighter, softer cone (a warm POOL you hunt inside) and everything outside
   it belongs to the moon: ambient .50 -> .42 and genuinely cold indigo, hemisphere pulled 55% to
   blue, moon key 1.18 -> 1.55 raking from high-left AND behind the player.
2. **THE MOON KEY WAS INVISIBLE.** It had almost no +Z, so it raked side walls only and every
   surface the player looked AT stayed warm brown. It now comes from behind the camera as well.
3. **THE GRADE HAD ONE TEMPERATURE.** Split-tone was "warm highlights only", so shadows were grey.
   The shadow side is now pushed into the floor's own MOON colour (new `uShad` uniform, set per
   floor), only the top of the range stays warm, saturation is put back, contrast 1.05 -> 1.14 and
   exposure 1.14 -> 1.34. Cool shadows / warm light is now the picture.
4. **THE CEILING WAS THE BRIGHTEST LARGE SURFACE IN FRAME.** .19 emissive warm plaster over the
   whole room. It is .055 emissive, a half-stop darker and tinted to the moon, and the ceiling
   BEAMS got their own near-black oak material instead of the shared prop wood — the two glowing
   orange bars across the top of every frame are gone.
5. **PROPS AND PARTITIONS WERE FLAT SALMON SLABS.** Stone carried .30 emissive, dark wood .26, and
   every dressing prop was drawn at nominal colour. All three are cut to ~a quarter of that and
   pulled toward cool grey; every `std()` dressing albedo is now .62 and 20% cool, so a candle picks
   out an edge instead of flooding the face.
6. **THE FLOOR WAS WET CHOCOLATE / THEN FLAT MAUVE.** Roughness .62 -> .88 (waxed parquet, not
   lacquer), the albedo re-balanced twice against the new rig, and the board-to-board range in
   `woodTex` widened from .50-.72 to .34-.82 with harder seams so planks actually READ.
7. **THE RUGS WERE PALE WIREFRAME WATERMARKS.** The gold guilloche was drawn at .46/.26 alpha and
   was the only thing left reading once the field was darkened. It is a worn border now (.20/.11),
   and the rug field is warmer, dustier and a half-stop BELOW the boards.
8. **EVERY CANDLE WITHIN 3 M WAS A WHITE BLOB.** The flame shader ran at 1.25+core additive into a
   bloom pass with a .92 threshold in LINEAR space, i.e. everything bloomed. Threshold is 1.35 with
   a tighter radius and the flame output is .78+core*.62 at .80 alpha — bloom does the glow, the
   geometry does the shape.
9. **THE TARGET ITSELF WENT DARK.** With the room re-lit, the .58 robe value dropped every wisp
   into shadow and the thing you must shoot became the least visible object in frame. The cloth is
   .86 with a stronger inner luminance (.13): a spirit is the only thing in the house that is not
   lit by the house.
10. **THE "DEAD AHEAD — SNAP · 3.3 M" RED BOX FLOATED ACROSS THE ROOM YOU WERE AIMING INTO.** Red
    means "you are about to lose a heart" everywhere else in the game. It is a small ember-lit brass
    tab with hairline ticks, tucked under the reticle. The flash gauge is a brass instrument plate
    with corner brackets and a recessed channel instead of a bare floating bar.

### Verified this round
Zero console errors on the menu, `#all`, floor 1 from spawn (walk, lock bracket, snap, capture,
polaroid, salt circle, storm, spirit sense) and 10 screenshots reviewed.

## Still weak (start the next round here)
- **THE FLOOR IS STILL THE WEAKEST SURFACE.** It reads as a smooth dark plane at 5-20 m; the plank
  joints only appear inside 3 m. It needs a normal/roughness break-up or a baked AO strip along the
  walls, not more albedo.
- **A FEW PARTITIONS STILL BLOW OUT NEAR THE LANTERN.** The tall slabs on the left of floor 1 render
  as flat warm rectangles with no texture read at 4-6 m. The `wallMat` clone path in `addBox` is
  where to look — its colour scalar is still too high for a surface that close.
- **CANDLE FLAMES ARE STILL TEARDROP CLIPS.** They are dimmer now but every one is the same lathe
  at the same scale; they need per-instance size/flicker variety and a wax drip under each.
- **THE VIEW-MODEL IS STILL NOT A HAND.** The lantern reads, the fist is a mitten and the sleeve is
  a wedge. It has been rebuilt five times; it needs re-thinking (two hands seen from above and
  behind, or a much smaller lamp held at the very frame edge).
- **THE DRESSING IS PLACEMENT, NOT ARCHITECTURE** (R30 carry-over): catacomb niches are boxes on the
  mansion's wallpaper; floors 12-13 still have papered walls and a coffered ceiling.
- **THE DRESSING IS NOT PLAYTESTED FOR SIGHTLINES**: cribs, beds and pews add collision boxes that
  can wall off a wisp; nobody has run a full 13-floor hunt with them.
- **THE SEANCE TABLE, VEIL and SCREECH are still unverified visually in play**, and the procedural
  score has never been heard in a review.
- **THE START SCREEN IS STILL TALL** (three paragraphs + species chips + bestiary + four reloads)
  and its backdrop is a nearly black frame with two bright blobs in it.
- **THE FIRST-10-SECONDS ARE STILL SLOW**: one wisp starts 8.5 m dead ahead, but the player still
  spends the first three seconds walking through an empty hall before the first shot.
- **THE OTHER TWELVE FLOORS HAVE NOT BEEN RE-GRADED BY EYE.** The rig changes are global, so each
  palette (especially 7, 8, 11, 12) needs a look at it before the next round is called done.
