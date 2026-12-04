# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 8 floors, 5 wisp species, an endless **Vigil** mode, combos, bounties,
3 hearts, 1-3 stars per floor, best scores saved. `#all` opens every floor.

## Rounds 0-5 (summary)
- **R0**: WASD + drag-look + click-snap, seeded floors, chandeliers, portraits, particle pool,
  Web Audio, level select with stars/locks, `#all`.
- **R1**: fixed inverted W/S + black room, aim feedback (lock-on, hit marker, MISS), pointer lock
  + sensitivity + sprint + spirit sense + pause, damage telegraph, `__dbg()` hooks.
- **R2**: art pass — spectre rebuilt, OutputPass fix, film grade, volumetric beam cone, richer
  room, viewfinder HUD, captured-polaroid strip.
- **R3**: species table `SPEC` (wisp / sprinter / lurker / splitter / warden), floors 7-8,
  per-floor `mix`, the endless **Vigil** with waves.
- **R4**: readability + juice + goals: rebalanced lights, recharging spirit sense + edge
  chevrons, capture shockwave/suck/hit-stop/slow-mo, procedural score, bounties = stars.
- **R5**: silhouette rewrite (hooded robe + monk's cowl), hearth fixed, near-fade.

## Round 6 (summary)
Bug/controls round. Rewrote the light budget after the whole game was blown out (torch 470 → 175),
rewrote `GHOST_FS` so wisps are cloth not paper cones, fixed double spawns inside each other,
put the first wisp of every floor 8-10 m dead ahead, fixed the "NEW: SPLITTER" floor labels,
spread floating text into columns, shrank the capture shockwave, killed the spirit-sense
blindfold, clamped the first pointer-lock mousemove, rebuilt the lose panel and floor cards.

## Round 7 — ART DIRECTION (this round)
Focus was "nothing may look placeholder, flat or debug-like". Played it (menu, floors screen,
floors 1/3/4/5/6/7, aim, snap, combo, win) and looked at every PNG. **The 10 worst problems and
what I did about them:**

1. **THE ENTIRE GAME WAS ONE FLAT BLUE-GREY WASH.** ambient 1.25 + hemi .8 + two directionals
   (1.0/.55) all blue, on top of exposure 1.46 = ~3.6 units of flat blue everywhere. Every floor,
   every wall, every pillar was the same desaturated blue. **Rebuilt the rig as a night interior:**
   ambient 1.12 (theme-coloured), hemi .74, directionals cut to .36/.22, exposure 1.46 → 1.22, and
   the candles/fire/sconces that are actually in the room now do the shaping (chandelier 36 → 21 but
   with a wider throw, sconces/table/fire all up). No frame is monochrome any more.
2. **ALL 8 FLOORS LOOKED IDENTICAL** (verified: floor 7 was pixel-for-pixel the mood of floor 1).
   Added a `THEME` table — one palette per floor (fog, ambient, hemi sky/ground, key light,
   moonlight, floorboards, wallpaper, ceiling, rug, grade tint) — applied by `applyTheme()` in
   `buildLevel`. Foyer is candle-amber, Gallery cold teal, Library firelit sepia, Nursery rose,
   Cellar damp green, Attic dusty violet, Crypt cold cyan, Tower deep indigo.
3. **THE SURFACES WERE FLAT COLOUR, NOT MATERIAL.** Rewrote `woodTex` (512 px, staggered plank
   ends, knots, grain, theme-tinted), `wallTex` (theme wallpaper with silk bands), `ceilTex`
   (plaster panels + moulded borders + damp stains), `rugTex` (theme colour), and added a real
   **ashlar `stoneTex`** — the pillars were blank white pipes before. Shared prop materials
   (stone/darkwood/wood/fabric) now follow the theme, and their `emissiveIntensity` dropped
   .9 → .26-.30 (the old glow is what made stone read as plastic).
4. **EVERY WISP WAS INSIDE A GLASS BUBBLE** — the single most placeholder thing in the game.
   Two causes, both fixed: the additive aura shell was `rim^2` on a 1.09 copy of the robe, which
   draws a HARD CIRCLE at the silhouette; it is now a soft fresnel that peaks inside the outline,
   is broken by drifting noise and dissolves to zero at the edge. And the lock-on marker was a
   fixed 96 px **DOM circle** around a 40 px ghost — it is now four **viewfinder corner brackets**
   that scale to the target's actual screen size and turn gold when the flash is charged.
5. **THE BOTTOM THIRD OF EVERY FRAME WAS A BLACK VOID.** The torch is aimed at the horizon so its
   cone never reaches your feet. Added a warm `floorPool` decal that slides 2.6 m ahead of the
   camera, plus a knee-height `bounce` point light parented to the camera. The floorboards now
   read all the way to your boots without any blowout.
6. **THE CEILING WAS A BLACK SLAB** above the frame with one brown beam line. New plaster texture,
   a theme emissive so it never goes to zero, and a stronger grade vignette balance.
7. **THE FLOOR FOG COLOUR WAS NEAR-BLACK**, so anything past 25 m dissolved into a void instead of
   haze. All eight fog colours raised ~2x; depth now reads as moonlit dust.
8. **THE GRADE SHADER DID ALMOST NOTHING.** Rewrote it: an edge-only chromatic split, a real
   split-tone (shadows pulled toward the floor's own fog colour, highlights toward its tint), a
   soft S-curve, a lifted tinted black, and a softer vignette (the old .34 corner multiplier was
   crushing the frame).
9. **THE CAPTURE RIPPLE WAS A FLOATING ARC.** The floor ring billboarded to the camera, so a
   capture drew a circle plus a half-circle under it — a smiley face. `ringFx` now takes a `flat`
   flag: the body hoop billboards, the floor ripple lies on the boards and expands 3.4x.
10. **THE UI WAS NEON-PURPLE ON A BRASS GAME.** Rebuilt the HUD and the menus in one antique-brass
    language: hairline gold rules, 4 px radii, small-caps labels, gold pips instead of cyan bars,
    brass buttons and floor cards, and locked cards made readable (.62 → .80 opacity). Also
    softened the CSS `#haze` (a 30% ellipse that read as a dirty smear on the lens) to a tight
    screen-blended lens bloom, and rebuilt the partition slabs — they were raw cardboard boxes and
    now have a capping rail, a gold picture rail, a skirting and a theme-tinted wallpaper repeat.
    Also fixed the HUD collisions I found while re-shooting: the centre objective plate ran under
    the floor panel (shortened to "CAPTURE ALL n WISPS", 47 vw cap) and the "GHOSTHUNT · VIEWFINDER"
    label sat behind it (moved to the bottom-right corner).

## Still weak (start the next round here)
- **The middle distance is still dark.** The near floor and the candles read well now, but a room
  you are 20 m from is a dim band. It needs either one more light source per room or a cheaper
  ambient occlusion-ish darkening at the walls so the eye reads the lit pool as intentional.
- **The chandelier bloom is hot**: the flame sprites + bloom make a white ball at close range on
  floors 1 and 6. Needs the sprite opacity cut and the bloom threshold raised.
- **Capture particles read as round bubbles**, not sparks. They need anisotropic/streaky sprites
  or a motion-stretched quad, and smaller sizes at close range.
- **Wardens and splitters are still small on screen** — the warden's iron crown is barely legible
  at 15 m; its silhouette needs a bigger read (glowing chest is the only cue).
- **Nobody has listened to the music**; it is verified to run, not to be good.
- **Species differ in behaviour, not in the rule you must play by** (old R5 complaint, still true).
- **Bounties are the same four shapes on all 8 floors.** Per-floor exotic bounties would give each
  floor character.
- **No unlocks besides floors** (no Vigil medals per wave, no viewfinder/polaroid skins).
- Level pars are still guesses.
- The floorboard texture still tiles visibly across the 62 m tower floor.
