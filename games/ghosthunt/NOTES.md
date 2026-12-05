# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 9 floors, 7 wisp species, an endless **Vigil** mode, combos, bounties, 3 hearts,
1-3 stars per floor, best scores saved. `#all` opens every floor.

## Rounds 0-7 (summary)
- **R0**: WASD + drag-look + click-snap, seeded floors, chandeliers, portraits, particle pool,
  Web Audio, level select with stars/locks, `#all`.
- **R1**: fixed inverted W/S + black room, aim feedback (lock-on, hit marker, MISS), pointer lock
  + sensitivity + sprint + spirit sense + pause, damage telegraph, `__dbg()` hooks.
- **R2**: art pass — spectre rebuilt, OutputPass fix, film grade, volumetric beam cone, richer
  room, viewfinder HUD, captured-polaroid strip.
- **R3**: species table `SPEC`, floors 7-8, per-floor `mix`, the endless **Vigil** with waves.
- **R4**: readability + juice + goals: rebalanced lights, recharging spirit sense + edge
  chevrons, capture shockwave/suck/hit-stop/slow-mo, procedural score, bounties = stars.
- **R5**: silhouette rewrite (hooded robe + monk's cowl), hearth fixed, near-fade.
- **R6**: bug/controls round — light budget rebuilt, `GHOST_FS` rewritten (cloth not paper),
  spawn overlaps fixed, first wisp placed dead ahead, floating-text columns, lose panel rebuilt.
- **R7**: art direction — one palette per floor (`THEME` + `applyTheme`), real wood/wall/ceiling/
  stone/rug textures, the glass-bubble aura killed, floor light pool + camera bounce, grade
  shader rewritten, brass UI language.

## Round 8 — NEW CONTENT + THE BIG READABILITY FIX (this round)
Played it hard (menu, floors 1/4/5/9, aim, snap, sense, tether cut, mirror hunt, win, lose,
Vigil) and looked at every PNG. **The 10 worst problems and what I did:**

1. **THE TARGETS WERE BLACK HOLES.** The single worst thing in the game: the cowl was painted with
   the species' `hood` colour (0x0b1420 …) as a plain MeshBasicMaterial and the robe's shadow side
   was `body*0.16` — so the thing you must shoot rendered *darker than the room*. At 9 m the first
   wisp of floor 1 was a silhouette you had to already know was there. Fixed in three places:
   `deep` is now `body*.42 → hood*.30`, the robe shader got `key .52+.48`, `*1.28`, a real rim
   (`rim*.26 + rim^3*.55`) and `+uColor*.10`, and the cowl is `hood` pulled 50% towards the robe
   colour with a hotter cowl rim. Wisps are now unmistakable glowing cloth figures at any range —
   this one change is most of the round's improvement.
2. **A WISP THAT GOT CLOSE WAS A GIANT BLACK CONE WITH EYES.** The near-fade only faded the robe
   shader; the hood, the lightless throat, the face void and the eyes are separate meshes with
   their own materials, so they stayed at full opacity and a chasing wisp glued a black shape to
   your lens. All of them now fade with the same `vis` curve (which also starts fading earlier:
   2.2 m → 5.2 m).
3. **NEW SPECIES — MIRROR (floor 4+, Vigil wave 7+).** Every real mirror casts **two echoes**.
   The echoes copy the shape and nothing else: drained grey colour, no floor shadow, dead-cold
   eyes, a 22% halo, and a shimmer instead of a breath. Snapping an echo is `EMPTY LENS -150`,
   combo wiped, and it scatters and reforms elsewhere. Spirit Sense makes the real one blaze while
   the echo stays a flat smudge — so Q finally has a job beyond "find things".
4. **NEW SPECIES — SWORN (floor 5+, Vigil wave 9+).** Pairs joined by a visible chain of light.
   The chain **eats a flash**: hit one and the pair absorbs it (`THE CHAIN HOLDS`, +40) and one
   breaks free enraged (+45% speed, red eyes). Hit **both in the same flash** and you get
   `SWORN CUT +500`, `BOTH IN ONE FLASH`, a gold shockwave and a bloom kick. This is the first
   species whose rule is about *how* you play (one flash, two targets) instead of how it moves —
   it answers the R5 complaint that species only differ in behaviour.
5. **NEW FLOOR 9 — THE CHAPEL.** New name/difficulty/palette (candle-amber, `key 0xffa030`,
   rug 0x8a4a10), 64 m, 15 wisps, every species including two mirrors and two sworn pairs.
   Floors 4-8 mixes rewritten so MIRROR arrives at 4 and SWORN at 5 and both stay in every floor
   after that; `NEW_SPECIES` now lists *all* new species on a floor (it used to print SPLITTER on
   the mirror floor and never announce MIRROR at all).
6. **FLOATING TEXT WAS AN UNREADABLE SOUP.** Five texts per capture printed through each other
   (and the "BOUNTY ·" banner sat exactly on top of "COMBO x2"). Every text — including the
   fixed-offset ones — now takes a slot in ONE column with a 52 px vertical stagger, the bounty
   banner moved up to -215, the stack starts at 46% height, the objective plate got 60 vw, and
   the COMBO readout hides itself after 1.3 s instead of living on screen forever.
7. **PARTICLES WERE SOAP BUBBLES.** New `sparkTex`: a hot core with an anamorphic cross. Capture
   bursts, trails and hits now read as sparks/glints.
8. **THE MIDDLE DISTANCE WAS A BLACK BAND** (R7's own complaint, still true). hemi .74 → .88,
   moonlight fill .36 → .50, fill2 .22 → .30, and the camera lantern's throw doubled (15 → 26 m).
   The far wall now reads as depth instead of a void — verified on floors 1, 5 and 9.
9. **SPIRIT SENSE DID NOTHING VISIBLE.** The aura was a 0.3-alpha sprite that vanished at 2 m and
   was tiny everywhere. It is now a pulsing 2.5-3.4 unit blaze that stays visible up close, and
   it is the mirror's answer button (see 3).
10. **THE HUD NEVER TOLD YOU WHAT YOU WERE SHOOTING.** The lock bracket label was "24 m · SWORN
    SWORN" (duplicated) and said nothing about armour or echoes. It is now "24 m · SWORN ·
    CHAINED", "· ●● ARMOUR", "· ECHO?" or "· BONUS", and the brackets turn gold for a chained
    pair and dashed violet for an echo.

Also: echoes are excluded from the capture count (the `bonus` field in `makeGhost` was silently
the *species* flag and ignored its parameter, so echoes counted towards the floor and won it for
you), the tether rule is resolved **before** any capture happens (deciding it per-hit meant the
bonus could never fire), chains are disposed on wave change / win / lose, and `#dbg` gained
`__pair`, `__clear`, `score` and `chained`.

## Still weak (start the next round here)
- **The side walls are still black voids.** The mid-distance is fixed but a wall 8 m to your left
  is pure black; the room needs wall sconces or a cheap AO gradient at the room edges.
- **The wisps are now bright but FLAT** — they read as clean cartoon cloths. They want a little
  back-scatter / internal glow gradient so they feel lit from inside by their own light.
- **MIRROR is still subtle.** The grey-vs-violet tell works at 10 m but at 20 m the echoes and the
  real one are close. It wants a stronger cue (the real one's floor shadow could pulse).
- **No new *mode*.** The content is species + one floor; a third mode (a timed Ritual, or a
  "no spirit sense" Hunted run) would be the next big content step.
- **No unlocks besides floors** — no Vigil wave medals, no viewfinder/polaroid skins.
- Level pars are still guesses; floor 9 is 4 minutes, over the 1-3 minute target.
- Nobody has listened to the music; it is verified to run, not to be good.
- The chandelier bloom is still hot at close range on floors 1 and 6.
- The floorboard texture still tiles visibly across the 62-64 m floors.
