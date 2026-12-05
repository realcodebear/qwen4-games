# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 9 floors, 8 wisp species, per-floor **CURSES**, an endless **Vigil**, combos,
bounties, star-gated RELOADS, 3 hearts, 1-3 stars per floor, best scores saved. `#all` opens all.

## Rounds 0-10 (summary)
- **R0** WASD + drag-look + click-snap, seeded floors, chandeliers, portraits, particle pool,
  Web Audio, level select with stars/locks, `#all`.
- **R1** fixed W/S + black room, aim feedback, pointer lock + sensitivity + sprint + spirit sense
  + pause, damage telegraph, `__dbg()` hooks.
- **R2** art pass — spectre rebuilt, OutputPass fix, film grade, volumetric beam, viewfinder HUD,
  captured-polaroid strip.
- **R3** species table `SPEC`, floors 7-8, per-floor `mix`, the endless **Vigil** with waves.
- **R4** readability + juice + goals: rebalanced lights, recharging sense + edge chevrons, capture
  shockwave/suck/hit-stop/slow-mo, procedural score, bounties = stars.
- **R5** silhouette rewrite (hooded robe + cowl), hearth fixed, near-fade.
- **R6** bug/controls round — light budget rebuilt, `GHOST_FS` rewritten, spawn overlaps fixed,
  first wisp placed dead ahead, floating-text columns, lose panel rebuilt.
- **R7** art direction — one palette per floor (`THEME` + `applyTheme`), real wood/wall/ceiling/
  stone/rug textures, glass aura killed, floor light pool + camera bounce, brass UI language.
- **R8** the readability round — every part of the head fades with the robe; species MIRROR (echoes)
  and SWORN (chained pair); floor 9 THE CHAPEL; spirit sense made visible.
- **R9** depth + variety — big bright eyes, per-floor **CURSES** with score multipliers, species
  **EMBER** (lit fuse, detonates in your face), 16 wall sconces, softer damage, star-land win
  panel, star-gated **RELOADS**, pars retuned, bestiary/how-to updated.
- **R10** full-playthrough polish — robe geometry rebuilt, two eyes instead of one, torch exposure
  cut, wallpaper lattice, props pushed into the middle distance, curse banner, vigil wave 1 nerfed.
- **R11** bugs/controls/camera — rugs under the spawn, no-aggro grace on floor 1, hourglass robe
  profile + shoulder mantle, rounded cowl, camera recoil + muzzle light on the snap, real
  footsteps, tighter reticle, correct lock bracket, readable bounty chips.

## Round 12 — ART DIRECTION: LIGHTING, MATERIALS, COLOUR (this round)
Played start -> FLOORS -> floor 1 -> walk -> snap -> spirit sense -> pause, 16 screenshots.
**The 10 worst problems and the fixes:**

1. **BEYOND ~9 m THE ROOM WAS A SOLID BLACK VOID.** The torch pool ended and nothing carried any
   light into the middle distance, so a 40 m hall rendered as three chandeliers in the dark. The
   film grade was also crushing every pixel below .30 luminance to black. Fixed: a cool low
   HEMISPHERE (sky-only lift, so upper walls / ceiling / furniture tops read), a moon key at .58,
   a softer grade toe + weaker vignette, and fog density -22% everywhere (also in `applyMood`).
2. **THE FLOOR READ AS WET GREY CONCRETE.** The boards were multiplied by a flat `0xa4a4a4`. They
   now take the floor's own warm hue back, roughness .50 for a candle rake, and the light rig was
   rebuilt around them: chandeliers 21 -> 34 (range 36), sconces 14 -> 20, tables 13 -> 19,
   hearth 12 -> 18, moon windows 22 -> 30.
3. **THE BOOT-LEVEL FLOOR WAS THE DARKEST THING IN FRAME.** The camera bounce light was intensity
   11 / range 14 — it did nothing. Now 30 / range 20, so there is always a warm pool at the
   player's feet and the beam reads against it.
4. **THE RUGS WERE A GLOWING RACE TRACK.** One 256 px square design stretched over 4.2 x 11 m and
   9 x 6.5 m planes: the medallion became long chevrons, the gold border became two bright lane
   markings. `rugTex(base, pw, pd)` now draws **a texture per rug at the plane's own aspect and in
   world units** — Aubusson lozenge field, a round world-scaled medallion only where it fits, a
   dusty (not brass) guilloche border, woven pile lines, walk-wear and dirty corners.
5. **THE CEILING WAS A SELF-LIT ORANGE PANEL OVER A BLACK VOID.** Emissive .26 + warm raking
   candles. Now emissive .05 and tinted 28% darker than the walls.
6. **EVERY CANDLE CLIPPED TO A WHITE PILL.** `flameMat` was `0xffc887` (almost white) and the
   additive glow sprites were .28-.34 at .46 scale. Flames are now `0xffa04a`; the glow sprites
   use `glowTex` at .17-.18 and .30-.34 scale, so the flame mesh reads and bloom stops eating it.
7. **THE WISP WAS A TRAFFIC CONE WITH A REFLECTOR STRIPE.** The rim (`pow(rim,3)*.55`) was hotter
   than the cloth, the hem trim was a .5-opacity additive white ring, and the lower robe was
   multiplied by .42 so it was a dark bag. Rim cut to .30, the trim is now a .16 under-glow at
   y .06 in the body hue, the hem gradient is shallower (.66) and `deep` lifted from .42 to .58.
   At 5-9 m it finally reads as a hooded figure.
8. **THE SHOULDER MANTLE WAS A MUSHROOM CAP.** It flared to .508 at y 1.22 and stopped, drawing a
   hard open circle under the head. It is now a hanging cloak: widest at the shoulder line, then
   tapering back in and continuing down to the waist.
9. **NOTHING EXISTED WITHIN 8 m.** Added ransacked-house clutter, all InstancedMesh: 46 loose
   papers (a canvas page texture), 16 fallen books, 90 plaster/wood chips, plus 4 toppled chairs
   with real silhouettes. Kept out of the 6 m around the camera (paper under the lens read as
   white confetti) and the paper tone pulled down to `#8f8368`.
10. **THE UI WAS BROKEN OR UNREADABLE.** Pausing during the floor intro printed "FLOOR 1 — CALM /
    THE FOYER" straight on top of "PAUSED" (any non-play screen now clears the banners). The
    54 px corner brackets at the extreme screen corners read as broken chrome — now 26 px hairlines
    inset below the HUD. The floor cards were flat dark rectangles with 10 px grey type: they are
    brass plaques now, with a readable stat line, a rule and the curse called out in its own colour.

## Verified this round
Zero console errors on load, on menu -> FLOORS -> floor 1 -> walk -> snap -> spirit sense -> pause.
16 screenshots reviewed.

## Still weak (start the next round here)
- **CLOSE RANGE IS STILL THE WEAKEST VIEW.** At 1-3 m the wisp is a large translucent sheet: you
  see through the robe, the hood interior is not lit and the eyes are two big orange ovals. It
  needs a proper close-up treatment (opaque inner shell, a lit hood lining, smaller pupils at
  <3 m, maybe a subtle cloth normal/normal-map look).
- **The near floor is still dark and flat** in the bottom ~20% of the frame; the rug pattern is
  visible but the boards around it are a uniform dark slab. A board-level specular streak or a
  stronger raking light along the hall would fix it.
- **The ceiling still shows a warm horizontal band** where the chandeliers rake it, and the top
  corners are pure black. The ceiling needs its own faint cool fill or a moulded cove.
- **Big empty pillar / partition walls** on the right of many spawns swallow 25% of the frame as
  flat unlit slabs. They need sconces, wainscoting or a portrait on every face.
- **RELOADS are still mechanical only** (no lens tint / HUD skin / photo-frame unlock).
- **Nobody has listened to the music**; it is verified to run, not to be good.
- The start screen is still a wall of text (8 bestiary chips + a long how-to) and the menu deco
  wisps sit behind the copy; it needs a real composition pass.
- Win / lose panels were not re-checked this round after the lighting change.
