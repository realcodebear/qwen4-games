# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass SPIRIT LANTERN in your hand and a viewfinder. Aim, CLICK, the wisp
bursts into sparks and "+100" floats up. **13 floors, 15 wisp species**, per-floor CURSES, an
interactive SEANCE TABLE, an endless Vigil, combos, bounties, the SPIRIT STORM, the SALT CIRCLE,
star-gated RELOADS, S/A/B/C ranks, 3 hearts, 1-3 stars per floor, best scores saved. `#all`
opens every floor.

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
  double points, bounty + win-card bonus); blunt dome cowl, slanted eye slits, torn hem.
- **R25 FULL-PLAYTHROUGH POLISH**: the searchlight rebuilt as a SPIRIT LANTERN, the bottom HUD
  pile-up untangled, the floor-12 objective un-clipped, CSS tick boxes, lining figures, the danger
  vignette turned into a red RIM, wisp palette cooled, capture FX shrunk, the hand re-valued.
- **R26 BUGS / CONTROLS / CAMERA**: the per-frame eye update was erasing the slits (every wisp had
  round owl headlights for 24 rounds — now fixed); point-blank robe opacity floored; the view-model's
  "golden banana" arm rebuilt as a dark coat; the storm banner replaced with a real plate; floor
  clutter lifted out of black holes; floating eyes gated on the body; floor 1 grace; polaroid label.
- **R27 ART: LIGHT, MATERIALS, GROUNDING**: `renderer.shadowMap` turned on for the first time (the
  single biggest change in 27 rounds — nothing had ever cast a shadow); every flat orange triangle
  flame replaced with an additive gradient flame shader; the window rebuilt as an arched leaded
  glight with moon, trees and oxblood drapes; the ceiling became coffered plaster; fielded walnut
  wainscot; oil portraits instead of pale eggs; the moon floor decal toned to a hint; off-screen
  wisp chips kept clear of the HUD; a baked contact-shadow decal under every prop; wall sconces
  carrying the middle distance; the emissive partition slabs dropped to a floor value.

## Round 28 — NEW CONTENT: THE SALT CIRCLE + THE HOUND + FLOOR 13 (this round)
Focus: real new content, everything old kept working.

### The ten things that were wrong, and what I did
1. **NO PLAYER MECHANIC BEYOND "AIM AND CLICK".** 27 rounds of one verb. Added **THE SALT CIRCLE**
   (`R`): three per floor (two in the Vigil), a ring 2.3 m across spilled on the boards that burns
   for 14 s. A wisp that steps inside is **HELD** — it cannot chase, cannot lunge, cannot hurt you —
   and everything you snap inside it pays **x2**. It is the only thing in the game you *spend*.
2. **THE SALT WAS INVISIBLE FOR THE WHOLE BUILD OF IT** (first playtest: I threw one and saw
   nothing). `updateSalts` was never wired into the frame loop — the ring sat at opacity 0 forever.
   Wired it next to `updateRings`; then re-valued it twice (the first working version was a
   floodlight: disc .78 → .50, cage .40 → .22, cage height 1.5 → 1.15 m).
3. **NO SPECIES LEFT THE AIM PUZZLE.** Every wisp in the game is caught by pointing at it. Added
   **THE HOUND**: it lope → crouches (charge glow + scorch ring + `sCharge`) → **LUNGES** at 3.6x
   for .5 s, and its hide is SHUT the rest of the time — a flash off a standing hound bounces with
   "THE HIDE IS SHUT / WAIT FOR THE LUNGE · OR SPILL SALT", no score, no capture. A TIMING puzzle
   in a game that only had an aim puzzle. Salt solves it too (a held hound never gets to lunge).
4. **THE HOUND'S SHIELD TELL WAS AN EDGE-ON WHITE HOOPA HOOP.** First pass used near-vertical rings
   (ringGeo lies in XY), which read as one bright hoop through the middle of the wisp. Re-tipped to
   a flat halo + a 55° cage band so you always read two ellipses, scaled 1.05, opacity .30 pulsing,
   spinning fast and going dark the instant it is in the air — that is the snap window, readable
   at 25 m.
5. **FLOOR 12 WAS THE END OF THE GAME.** Added **FLOOR 13 — THE CATACOMBS**: 16 real wisps across
   three batches, THREE hounds, a screech to break your timing, a leech to jam the flash mid-lunge,
   par 3:52, its own theme (wet bone / cold limestone, no wood, the only green-white light in the
   house) and its own curse.
6. **NO CURSE FOR THE LAST FLOOR.** `THE BONE TIDE`: hounds lunge a third faster (`hound: .62`),
   score x2.4, everything at once — the hardest floor in the mansion.
7. **THE HUD HAD NO ROOM FOR A NEW RESOURCE.** The right panel now carries a **SALT** row with
   three grains of rock salt that go dark as you spend them (`[R]`). First attempt rendered one
   grain instead of three — the `<span>` holding them was not a flex container; fixed.
8. **THE ORDERS LIST WAS ALREADY SIX LINES DEEP AND I MADE IT EIGHT.** New bounties are capped:
   a floor with hounds **swaps** its last bonus slot for `CULL n HOUNDS`; only hound-free big
   floors get `CATCH 2 INSIDE SALT`. Never more than one new line.
9. **NOTHING TOLD THE PLAYER THE NEW RULE.** The hound hint wins the objective slot on floor 13,
   the menu how-to now explains salt in one line, the bestiary says "HOUND unshootable until it
   lunges — salt it", the pause card lists `R`, and the Vigil prints the hint on the wave it
   arrives.
10. **THE VIGIL COULD NEVER MEET THE NEW CONTENT.** Hounds join the endless night from wave 16
    (two from 22), and the Vigil pouch is two grains instead of three so the resource still bites.

### Verified this round
Zero console errors on: the menu (new bestiary + salt line), the floor grid, floor 13 spawn and
curse banner, the hound shield at 10 m, a salt throw on floor 1, a hound trapped and snapped inside
salt (300 → **600**, "SALT-BOUND x2"), a rejected flash on a standing hound, floor 10 unchanged,
and the win card with the new `CULL 3 HOUNDS` bounty row. 60 fps on floor 1.

## Still weak (start the next round here)
- **THE WISP IS STILL A PALE BLOB** and the captured wisp that rises to the ceiling is still a huge
  dark egg. This is the #1 art problem and it has now survived two rounds: ramp the robe alpha to
  zero over the last .35 m of the profile, drop the body value at hunting distance and let a cool
  rim carry it, and shrink/fade the captured rise.
- **FLOOR 13 IS THE FOYER IN A GREENER TINT.** `buildLevel` is still ONE shared generator; real
  per-floor set dressing (catacomb niches + skulls, asylum beds, nursery cribs, cellar barrels) is
  still the biggest missing FEATURE in the game.
- **THE SALT IS A PURE DEFENCE.** It should also *burn* a hound (a held hound loses its hide and
  can be shot from any angle), and a spent pouch should be refillable by a bounty — right now three
  throws is the whole budget on a 16-wisp floor.
- **THE HOUND HAS NO SOUND OF ITS OWN.** It uses `sCharge`; it needs a growl on the crouch and a
  snarl on the lunge, or the timing tell is visual-only.
- **THE FLOOR STILL READS FLAT** when the torch is on a wall — no sheen/roughness map, so the
  specular streak from the candles is missing outside the beam.
- **THE DRAPES ARE FLAT DARK SLABS**; the lantern fist is still a shape at the corner of the frame.
- **THE STORM FILL RATE IS NOT SCALED BY FLOOR SIZE**, and the difficulty curve is linear in count
  with no pressure ramp WITHIN a floor.
- **THE SCREECH, VEIL AND SEANCE TABLE ARE STILL UNVERIFIED** visually in play, and the procedural
  score (`musicTick`) has never been heard in a review.
