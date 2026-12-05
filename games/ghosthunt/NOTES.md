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
- **R26 BUGS / CONTROLS / CAMERA**: the per-frame eye update was erasing the slits (every wisp had
  round owl headlights for 24 rounds); the view-model's "golden banana" arm rebuilt as a dark coat;
  the storm banner replaced with a real plate; floating eyes gated on the body; floor 1 grace.
- **R27 ART: LIGHT, MATERIALS, GROUNDING**: `renderer.shadowMap` on for the first time; every flat
  orange triangle flame replaced with an additive gradient flame shader; the arched leaded window;
  coffered plaster ceiling; walnut wainscot; oil portraits; baked contact shadows under props.
- **R28 CONTENT**: the SALT CIRCLE (`R`, holds wisps for 14 s, x2 inside), THE HOUND (hide shut
  until it lunges — a TIMING puzzle), FLOOR 13 THE CATACOMBS, "THE BONE TIDE" x2.4 curse,
  CULL/SALT bounties, the SALT row in the HUD, hounds in the Vigil from wave 16.

## Round 29 — FUN AND DEPTH: THE PRESSURE LADDER (this round)
Focus: the difficulty curve, the goals, the rewards and the reasons to replay.

### The ten things that were wrong, and what I did
1. **EVERY FLOOR HAD EXACTLY ONE TEMPO.** 28 rounds of "difficulty = wisp COUNT" meant one
   escalation event (THE HOUSE WAKES at 50%) and then the same hunt to the end. Replaced with
   **THE PRESSURE LADDER**: four stages climbed by *both* progress and the clock —
   `0 A QUIET HOUSE` · `1 THE HOUSE STIRS` (25% caught or 34 s, wisps 8% faster, **x1.2**) ·
   `2 THE HOUSE WAKES` (55% or 62 s, everything aggros, **x1.35**) · `3 THE HOUSE RAGES`
   (last wisp or 105 s, 30% faster, fog closes in, **x1.6**). Each stage is a real banner, a red
   pulse, a boom, enraged eyes on every remaining wisp, and it rewrites the objective line.
   `wakeTheHouse()` is now `setPressure(2)` — one system, one banner, one multiplier.
2. **THE LADDER WAS INVISIBLE.** A three-pip **PRESSURE** meter now sits on the floor plaque under
   the curse: pips fill, the label prints the stage and its multiplier, so the player can always
   see what the house is worth right now.
3. **THERE WAS NO REASON TO RUSH OR TO WAIT — NOW THERE IS BOTH.** Because every stage pays more,
   the last wisp of a floor is worth 60% more than the first, and the win card prints
   **PRESSURE REACHED · THE HOUSE NEVER STIRRED / THE HOUSE RAGES x1.6**. That single row is the
   new "one more try": clean it fast for a tidy card, or let it build for the score.
4. **THE WISP WAS STILL A BLACK PLASTIC EGG WITH A YELLOW VISOR** — the #1 art complaint for three
   rounds, and this round I stopped shading it and changed the *materials*: robe value .58 → .98,
   the shadow side keeps 80% of its own hue instead of 58%, alpha floor .58 → .34 (you see the room
   *through* it), rim strengthened and no longer dimmed up close, cowl interior .22 → .46 (it was a
   black slot), face cavity shrunk 52%→40% and its black dropped to .80.
5. **THE BROW WAS A 30 cm SOLID BLACK SLAB** across the face — at 3 m it was a black rectangle with
   two slits in it, i.e. a bandit mask on a balloon. Half the size, half the value.
6. **THE CLOSEST WISP WAS INVISIBLE.** The point-blank dissolve faded to *nothing* by 3.05 m, so the
   wisp that was about to hit you vanished and the one at 2.5 m was a 500 px grey egg. It now fades
   to 26% mist instead of a hole — legible at arm's length, never a wall across the lens.
7. **THE HOUND'S WHOLE ENCOUNTER WAS SILENT.** Its timing tell was graphics-only, so a player with
   the sound low never learned it. `sGrowl()` on the crouch, `sSnarl()` on the lunge.
8. **THE SALT WAS PURE DEFENCE.** It stopped a hound but you still could not shoot it. Salt now
   **BURNS THE HIDE AWAY**: a hound standing in a live ring is defenceless from any angle
   ("THE HIDE IS BURNED AWAY"), and the hide grows back the moment it steps out.
9. **THREE THROWS WAS THE WHOLE BUDGET ON A 16-WISP FLOOR**, decided in the first twenty seconds.
   **Every bounty now refunds a grain of salt** — clearing the objective list keeps you hunting.
10. **THE FIRST SCREEN WAS A 200-WORD PARAGRAPH** and floor 13's HUD was a wall of six bordered
    grey crates. The how-to is three numbered lines plus a key strip; the orders are plain ticked
    lines now (only a COMPLETED order still gets the gold plate); the hound's shield hoop was
    1.05 scale at .30 opacity — the brightest object on the floor and it hid the creature — now
    .74 at .17, and the charge scorch was a 3 m blazing hoop, now a scorch mark.

### Verified this round
Zero console errors on: the menu, the floor grid, floor 1 / 3 / 5 / 13 spawns, the PRESSURE meter
at stage 1 (floor 5, "THE HOUSE STIRS · wisps 8% faster · every catch pays x1.2" in the objective
line), the storm plate, a hound at 6 m with its shield and scorch tamed, the win card with the new
PRESSURE row, and the lose card. 60 fps throughout.

## Still weak (start the next round here)
- **THE PRESSURE LADDER IS NOT TUNED.** Stage 3 needs "one wisp left or 105 s", so on a 4-wisp
  floor it fires almost immediately and on a 16-wisp floor rarely. It should scale with
  `LEVELS[i].ghosts` and `par`, and the *last* wisp should be flagged on the HUD as the x1.6 one.
- **THE WISP IS STILL A PALE BLOB AT 8-20 m.** Close range is fixed; at hunting distance the robe
  still averages into one light shape. It needs the silhouette back — a darker core behind a cool
  rim, and the sleeve/shoulder read is lost entirely beyond ~10 m.
- **NO PER-FLOOR SET DRESSING.** `buildLevel` is still ONE shared generator: floor 13 is the foyer
  in a greener tint. Catacomb niches and skulls, asylum beds, nursery cribs, cellar barrels —
  still the biggest missing FEATURE in the game.
- **THE FAR ROOM IS STILL BLACK.** Floor 5's left third and floor 13's corners are pure void; only
  the torch beam and the sconces carry anything. A cheap ambient occlusion / floor-value ramp would
  do more for the look than another species.
- **THE LANTERN VIEW-MODEL IS A SHAPE AT THE CORNER** — a lamp on a stick with no arm, and it
  occludes the bottom-right quadrant. It has never been re-modelled since R16.
- **THE OFF-SCREEN CHIPS STACK.** Two wisps at the same bearing print "15 m" over "11 m" on top of
  each other; they need to merge into one chip with the nearest distance.
- **THE BOUNTY LIST HAS NO PRIORITY.** Six equal lines is still six lines. Only two should be
  live; the rest should collapse into a "+4 MORE" that expands on the pause card.
- **THE SEANCE TABLE, VEIL and SCREECH are still unverified visually in play**, and the procedural
  score (`musicTick`) has never been heard in a review.
