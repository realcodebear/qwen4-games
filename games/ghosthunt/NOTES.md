# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 9 floors, 8 wisp species, per-floor **CURSES**, an endless **Vigil**, combos,
bounties, star-gated RELOADS, 3 hearts, 1-3 stars per floor, best scores saved. `#all` opens all.

## Rounds 0-9 (summary)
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
- **R8** the readability round — every part of the head fades with the robe; species MIRROR
  (echoes) and SWORN (chained pair); floor 9 THE CHAPEL; spirit sense made visible.
- **R9** depth + variety — big bright eyes, per-floor **CURSES** with score multipliers, species
  **EMBER** (lit fuse, detonates in your face), 16 wall sconces, softer damage, star-land win
  panel, star-gated **RELOADS**, pars retuned, bestiary/how-to updated.

## Round 10 — FULL PLAYTHROUGH POLISH (this round)
Played start -> FLOORS -> floor 1 -> capture/combo -> curse banner -> win -> NEXT FLOOR -> floor 6
-> vigil wave 1 -> lose -> TRY AGAIN, and read every PNG. **The 10 worst problems and the fixes:**

1. **THE WISPS WERE BLUE JELLYFISH.** This was still the single worst thing in the game: the old
   lathe was a smooth teardrop (fat hem, needle neck) whipped by a .13 lateral wobble, so at every
   hunting distance you got a translucent blob with dangling strands and one amber eye-blob.
   **Rewritten from the geometry up**: a real figure profile (dissolving hem -> waist -> chest ->
   wide SHOULDER STEP at 1.44 -> short neck), a taller pointed cowl, wobble cut to a third, hem
   rips made wide and few, hem alpha fading to mist instead of a hard edge, sleeves on EVERY
   species, and a new HOOD shader that lights the outside and kills the inside
   (`gl_FrontFacing`), so the head is a hood again. Biggest visual win in the game's life.
2. **ONE EYE, NOT TWO.** The .26 additive eye sprites overlapped into a single amber oval.
   Eyes are now further apart, smaller, more slanted, with .17 glows — the face reads as two eyes.
3. **THE TORCH ERASED THE ROOM.** 340 cd blew every surface within 3 m to flat orange, and the
   floor colour + exposure made the bottom half of every frame a glowing plain. Torch 340 -> 235,
   bounce 14 -> 11, exposure 1.22 -> 1.14, floorboards a stop darker, floor pool brighter.
4. **THE WALLPAPER WAS A ROW OF KEYHOLES.** The damask motif is now a proper half-drop lattice
   with a quatrefoil rosette and tendrils, drawn on the tile grid so it seams cleanly.
5. **THE FRAME WAS HALF EMPTY FLOOR.** Furniture kept 12 m clear of the spawn, so every opening
   frame was a plain of boards. Now 7 props with the first pair at 13 m and the rest at 8 m, plus
   10 chairs/crates, three of them 6.5 m out — there is always something in the middle distance.
6. **THE MENU DECOR WISPS HAUNTED THE REAL FLOORS.** They were added straight to the scene and
   never removed, so every floor had 7 extra, uncapturable, unkillable ghosts wandering it (this
   was live in R9 and is why floor 6 looked crowded). They now live in a `decoGroup` that
   `startLevel()` destroys, and they animate + face the orbiting camera while the menu is up.
7. **THE CURSE WAS A 10px CHIP NOBODY READ.** It now gets a full banner ("THIS FLOOR IS PLAYED
   UNDER / CURSE · THE DRAUGHT / the wisps move 30% faster · score x1.15") after the title card,
   with a low sting. Suppressed on floor 1, which has no curse, and it no longer doubles the
   multiplier when the curse note already prints one.
8. **THE VIGIL KILLED YOU IN 12 SECONDS.** Wave 1 was three fast hunters. Now wave 1 is TWO slow
   wisps, an 8 s grace window and 5 s invulnerability, and wisp speed ramps 0.58 -> 1.0 over the
   first five waves (`waveSpd`). Verified: 20 s standing still, three hearts intact.
9. **SPIRIT SENSE DID NOTHING VISIBLE.** A sweep now puts a blazing pulsing halo and white eyes on
   every real wisp (halo forced up, aura 3.1-4.2 m), and the eyes are repainted with the species
   colour the moment it fades so nothing stays white forever.
10. **THE EMBER AND THE CAPTURE BLASTS WHITEED OUT THE SCREEN.** The ember under THE FUSE IS LIT
    reached you in 4 s from across a 56 m room (a tax, not a mechanic) — the fuse now has a 7 s
    floor. Both bursts (capture core 22 -> 14 tight, ember 118 -> 70 slower) no longer paint the
    whole frame with stars.

Also: the start screen was a 9-line wall of text over a black backdrop — cut to 4 lines, the
overlay lightened so the mansion shows behind it, and the bestiary keeps the species detail.

## Verified this round
Zero console errors on load, on `#all`, and through the whole loop: menu -> floors -> floor 1 ->
click-snap (combo x2, bounty ticks gold, polaroid strip fills) -> win panel -> NEXT FLOOR -> floor
6 -> vigil wave 1 -> lose -> TRY AGAIN restarts cleanly. 60 fps reported in every state.

## Still weak (start the next round here)
- **The wraith is still a smooth cone from 15-25 m.** The hood + eyes read now, but the robe has no
  surface detail at a distance — it needs a brighter fold/trim pattern or a shoulder cape so the
  silhouette is unmistakable across a big room, not just up close.
- **The lower third of the frame is still dark and empty** on the big floors. Props helped, but the
  floor itself needs a near-player pattern (boards, a runner rug, dust) or a lower default pitch.
- **The hood reads slightly like a witch's hat** at close range — the peak is too tall/pointy.
- **RELOADS are still mechanical only.** No lens tint, HUD skin or wisp-photo frame unlock.
- **The Vigil HUD pip row** renders as one long grey bar in wave 1 (6 pips for a 2-wisp wave).
- **Nobody has listened to the music**; it is verified to run, not to be good.
- Chandelier bloom is still hot at close range on floors 1 and 6; the floorboards still tile.
