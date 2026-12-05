# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 10 floors, 10 wisp species + the house itself throwing furniture, per-floor
**CURSES**, an endless **Vigil**, combos, bounties, star-gated RELOADS, 3 hearts, 1-3 stars per
floor, best scores saved. `#all` opens all.

## Rounds 0-11 (summary)
- **R0-R2** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; art pass (spectre rebuilt,
  OutputPass fix, film grade, volumetric beam, viewfinder HUD, captured-polaroid strip).
- **R3-R5** species table + per-floor `mix`, the endless **Vigil** with waves; readability + juice +
  goals (bounties = stars, capture shockwave/suck/hit-stop/slow-mo); silhouette rewrite, hearth fix.
- **R6-R8** bug/controls round (light budget, GHOST_FS, spawn overlaps); art direction (one palette
  per floor, real wood/wall/stone/rug textures, brass UI); the readability round (MIRROR echoes,
  SWORN chained pair, floor 9 THE CHAPEL, visible spirit sense).
- **R9-R11** depth: per-floor **CURSES** with multipliers, EMBER, RELOADS, pars; full-playthrough
  polish (robe geometry, two eyes, torch exposure, curse banner); bugs/camera (rugs under the
  spawn, no-aggro grace, hourglass robe, camera recoil + muzzle light, footsteps, lock bracket).
- **R12** the lighting round: the middle distance was a black void (cool moon fill + softer grade
  toe), the floor read as concrete (per-floor hue + sheen), the boot-level bounce light did nothing
  (30/20 now), rugs were a glowing race track (a texture per rug at its own aspect), candles
  clipped to white pills, the wisp was a traffic cone, the mantle was a mushroom cap, nothing
  existed within 8 m (ransacked clutter: papers, books, chips, toppled chairs), broken UI.

## Round 13 — NEW CONTENT: two new species, the house itself, and a tenth floor (this round)
The brief was content. Everything below is new and nothing old was removed.

1. **NEW SPECIES — LEECH (floor 8, Vigil wave 11+).** The only wisp that attacks the CAMERA.
   It ignores everything and comes for your face; on contact it **LATCHES** to your right
   shoulder in camera space, **jams the flash** (every other wisp becomes immune — the flash
   "whites out"), siphons ~90 score/s, drinks your lamp down to 45%, and lives 8 s. The way off
   is to snap it off your own face (+200 SHAKEN OFF, +150 RECOVERED if you take a thief too).
   Unmistakable state: green edge-burn over the whole frame, a pulsing green reticle, the flash
   bar reads **FLASH JAMMED BY A LEECH**, and a bottom-centre instruction line.
2. **NEW SPECIES — THIEF (floor 9-10, Vigil wave 13+).** The only wisp you CHASE. It runs away
   from you, and if you corner it within 4.4 m it **blinks out** of the room and pockets 120 of
   your score (and your combo). Catch it and 150 comes back. Visual: black coat, a wheel of gold
   coins round the hood, a satchel and a glint at the hip.
3. **NEW OBSTACLE SYSTEM — POLTERGEISTS (floor 3+, Vigil wave 3+).** From the Library upwards a
   wisp (or the building itself, thrown from out of frame) picks up furniture and hurls it at
   you: a pooled system of 6 objects (porcelain plate, brass candlestick, stone bust), each with
   its own warm halo and a comet trail so a 45 cm object is trackable at 20 m. There is a 0.85 s
   wind-up (red floor ring, rising whistle, the thrower flinches), then a flat readable arc.
   It breaks your combo, jams the shutter for 1.3 CD, knocks you back and kills the NOT TOUCHED
   bounty — and you can **SHOT IT DOWN IN MID-AIR for +120** with a shatter burst.
4. **NEW FLOOR 10 — THE BALLROOM.** Champagne-and-gilt palette (a new THEME entry), 66 m, the
   widest and emptiest room in the game, 13 wisps including 2 LEECHes and 2 THIEFes, and its own
   curse **THE WALTZ OF HATRED** (score x1.9, poltergeists thrown at 45% of the normal interval).
   DIFF gains `possessed`. `save.u` now unlocks 10 floors.
5. **NEW BOUNTY (bonus tier).** Floors with poltergeists post a fifth goal — SHOOT DOWN 3
   POLTERGEISTS — with a live `2/3` counter in the chip. It pays +250 but is flagged `bonus` so
   it can never steal a star from the other three (stars still come from clear/time/combo/flaw).
6. **Vigil extended**: leeches from wave 11, thieves from wave 13, cap raised 13 -> 14 wisps, and
   new wave hints ("THE HOUSE STARTS THROWING — SHOOT IT DOWN", "LEECHES CLING…", "THIEVES
   STEAL — CHASE THEM DOWN"). Floors 8/9 pars raised for the extra wisps.
7. **HUD rebuilt for five chips.** The bounty row was colliding with the floor plate and the
   hearts; it is smaller, and it now sits BELOW the objective line, which wraps to 2-3 lines
   instead of being ellipsised. The floor-select grid is 5-up and scrolls — with ten cards the
   Back button was below the fold and unreachable.
8. **Start screen de-densified** (the standing complaint): the how-to is 2 lines instead of 6 and
   the bestiary chips carry 2-4 word descriptions, so eleven species fit in three tidy rows.

## Bugs found and fixed while playing it (all verified in shot.mjs)
- A stray `while (poltGeos.length) {}` in the pool initialiser froze the page on the first throw.
- Poltergeists at gravity 11 peaked FOUR metres up and sailed over your head: gravity 6.5, a
  flatter arc, the object 1.7x and the halo 2.4x, so the throw is now visible and dodgeable.
- The latched leech was first placed at 1.5 m at full scale — a green sheet over a third of the
  frame. It is now shoulder-height, 2.15 m out, 0.6 scale, and gets a 31-degree aim cone because
  an emergency target on your own face must not miss because you forgot to look down.
- The latch trigger lived inside the chase branch, so during the no-aggro grace a leech sat
  inside your face doing nothing. It is now checked every frame.

## Verified this round
Zero console errors on load and on: menu -> FLOORS (10 cards) -> floor 1 capture + combo ->
floor 3 poltergeist in flight -> floor 9/10 -> leech latch -> shake-off -> thief -> vigil ->
win panel -> lose panel. 16 screenshots reviewed.

## Still weak (start the next round here)
- **THE POLTERGEIST IS HARSH AND OFTEN UNSEEABLE.** It is thrown at you from up to 34 m while you
  are busy aiming, and the telegraph is a floor ring you are unlikely to be looking at. It needs
  an on-screen incoming indicator (an edge arrow like the wisp chevrons, or a red arc on the
  lens) and maybe a longer wind-up on the first throw of a floor.
- **THE THIEF IS UNDER-TELEGRAPHED.** At 20 m it is a dark coat; the coin ring is 4 px. It also
  blinks so fast that a chase can end before you understand why you lost 120. It needs a bright
  gold tell and a "IT HAS YOUR MONEY" chip while it is alive.
- **THE LEECH STILL READS AS A WISP IN THE ROOM**, not as something clinging to you — there is no
  tether between it and the lens. A green tendril from the bottom of the frame would sell it.
- **Nothing new was done to the RELOADS** (still three stat sticks, no lens tint / HUD skin).
- **Nobody has listened to the music**; it is verified to run, not to be good.
- Close range (1-3 m) is still the weakest view: the robe is see-through and the hood interior is
  unlit. Ceiling corners are still pure black; big pillar faces are still flat slabs.
- The win/lose panels were not restyled this round; they inherit the R9 look.
