# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass SPIRIT LANTERN in your hand and a viewfinder. Aim, CLICK, the wisp
bursts into sparks and "+100" floats up. **12 floors, 14 wisp species** + the house throwing
furniture, per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties,
the SPIRIT STORM, star-gated RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor,
best scores saved. `#all` opens every floor.

## Rounds 0-25 (summary — all still in the build)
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

## Round 26 — BUGS, CONTROLS, CAMERA AND GAME FEEL (this round)
Focus: play the first ten seconds over and over, read 22 PNGs like a hostile reviewer, and fix
everything that is janky, unreadable or simply wrong. Ten problems, all fixed.

### The ten worst things, and what I did
1. **EVERY WISP IN THE GAME HAD CARTOON OWL EYES.** `makeGhost` builds narrow slanted slits
   (`.92 x .24 x .30`) with a flat `.145 x .048` glow — and then the per-frame update overwrote
   both with `eyeL.scale.set(1.0,.74,.7)` (a SPHERE) and `eyeGlow.scale.setScalar(.26)` (a round
   sprite). Twenty-four rounds of "slits not orbs" were being erased 60 times a second, which is
   why every screenshot showed two round amber headlights on every wisp. **The update now keeps
   the slit aspect and the slit glow aspect** (and the MIRROR flare too). This is the single
   biggest visual change the game has had: the wisps read as hooded figures at last.
2. **A WISP AT 1.8 m WAS A METRE-WIDE CELLOPHANE SHEET.** The point-blank "guard floor" forced
   the robe to `.46` opacity, and at that size the translucent cloth swallowed half the frame.
   The floor is `.30` now **and** the whole robe colour is pushed towards its shadow value at
   close range (`_baseCol/_baseDeep/deepRef`, dim `.46 → 1.0`), so a wisp in your face is a dark
   shape with two lit eyes, not a bedsheet. Tuned twice: `.20` was too invisible to aim at.
3. **THE VIEW-MODEL'S ARM WAS A GOLDEN BANANA.** The sleeve ramped up to `#7d5c40` and was only
   `.170 m` long — shorter than the distance from the fist to the corner of the frame — so what
   the player looked at for 25 rounds was a bright gold stub floating in mid-air. It is a dark
   wool coat `.360 m` long that runs OFF the corner now; the gauntlet band and wrist cuff are
   children of the sleeve (they were parented to the torch with their own Eulers, which left the
   ring's axis at +x while the arm ran up the diagonal — a crooked gold WASHER). Plus three
   knuckle bumps, so it is a hand and not a mitt.
4. **THE SPIRIT STORM — the loudest event in the game — WAS ANNOUNCED IN DIM 18 px TEXT over the
   near-black ceiling.** Replaced with a real banner: a plate with cyan rules, a 40 px
   "SPIRIT STORM" headline and a subtitle, that punches in with a spring and fades after 1.9 s.
5. **THE FLOOR CLUTTER WAS BLACK HOLES.** The 24 scattered paper sheets were `#4e4636` — darker
   than the floorboards they lay on — so they read as torn holes in the floor (verified by hiding
   every InstancedMesh: the shapes vanished). Pale paper on dark boards now, books and debris
   lifted out of black too, debris shrunk.
6. **FLOATING EYES WITH NO BODY.** The eye meshes and glow sprites were never gated on the body's
   opacity, so any frame where the robe faded left a pair of amber eyes hanging in mid-air. All
   face parts are gated on `bodyOn` now (a lurker still only shows its eyes when it is lit).
7. **FLOOR 1 COULD TAKE A HEART AT 0:06** while you were still reading the bounty list, with no
   idea what had hit you. Floor 1 gets 8 s of invulnerability and 11 s of grace now; the rest of
   the house keeps its teeth.
8. **THE POLAROID "CAPTURED" LABEL WAS CLIPPED BY THE BOTTOM EDGE** and the filmstrip sat on top
   of it. Strip and label moved up 12 / 10 px.
9. **"SURVIVE THE NIGHT · BEST o"** — the objective line was the one numeric readout R25's lining
   figure pass missed, so the zero still rendered as a small round o. Lining + tabular figures.
10. **THE CLOSE-RANGE CUE HAD NOTHING CARRYING IT.** With the sheet gone, "IN FRONT OF YOU — SNAP"
    needed something to look at: the red guard edges, the SNAP band, the full-brightness eye
    slits and the knock-back on resume now carry point-blank range on their own.

### Verified this round
Zero console errors on: the menu, the `#all` floor grid, **all 12 floors loaded back to back**,
floor 1 (walk, aim, snap, chain x4, bounty chip, polaroid strip, combo), the storm banner, the
point-blank warning at 1.3 m, pause, the win card, the lose card, floor 10 BALLROOM, floor 12
ASYLUM, the endless Vigil, a leech, a sworn pair, a broodmother, a thief, and reload #2 equipped.

## Still weak (start the next round here)
- **THE ROOM IS STILL TOO DARK AND THE CEILING STILL EATS A QUARTER OF THE FRAME.** This has now
  survived ten rounds. The middle distance is a hard black band, the bottom-left and bottom-right
  corners are near-black, and the ceiling is a flat dead grid. The fix is probably NOT more lamps:
  it is (a) a value pass on the floor/wall/ceiling TEXTURES (near-black albedo), (b) shortening
  the room or raising the default pitch so the ceiling stops dominating, and (c) practical lights
  placed ALONG THE WALLS rather than a global lift.
- **FLOOR 12 IS STILL THE FOYER IN A WARMER TINT.** `buildLevel` is ONE shared generator. Per-floor
  set dressing (asylum tile + iron bedframes + caged bulbs; nursery cribs; cellar barrels; crypt
  sarcophagi; tower bells; ballroom dance floor) is still the biggest missing feature in the game.
- **THE WINDOW PANES ARE FLAT BLUE CARDS.** The moonlit windows on the right wall render as a
  saturated flat rectangle with an orange stripe — the most "unfinished asset" thing left in the
  room, and it sits in the brightest corner of the frame.
- **THE LANTERN FIST IS STILL A SHAPE.** Better (knuckles, dark coat, exits frame) but at this
  size it is still a dark blob; the next step is one extruded silhouette, not assembled primitives.
- **THE SCREECH AND VEIL SPECIES ARE STILL UNVERIFIED** visually, and the SEANCE TABLE has never
  been seen in play (no teleport hook to stand at it).
- **THE STORM IS UNBALANCED.** +.13/capture ≈ 8 catches to fill — on a 4-wisp floor 1 you may never
  reach it; on floor 12 seven seconds of half speed may be a free win. It needs a floor-size-scaled
  fill rate.
- **THE DIFFICULTY CURVE IS STILL LINEAR IN COUNT** — no pressure ramp WITHIN a floor (more spawns,
  faster births, lamps going out) beyond `wakeTheHouse`.
- **AUDIO IS ALL STINGS.** The procedural score (`musicTick`) has never been heard in a review.
