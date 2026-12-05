# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 9 floors, 8 wisp species, per-floor **CURSES**, an endless **Vigil**, combos,
bounties, star-gated RELOADS, 3 hearts, 1-3 stars per floor, best scores saved. `#all` opens all.

## Rounds 0-8 (summary)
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
- **R8** the readability round — wisps were BLACK HOLES (hood painted with the species' near-black
  `hood` colour); every part of the head now fades with the robe; new species MIRROR (echoes) and
  SWORN (chained pair, one flash both); floor 9 THE CHAPEL; floating text put in one column;
  spark sprite; mid-distance black band lit up; spirit sense made visible; lock label rewritten.

## Round 9 — DEPTH + VARIETY (this round)
Played the menu, floors 1/6/8/9, the vigil, snap, sense, curse floors, win and lose, and read
every PNG. **The 10 worst problems, and what I did about them:**

1. **THE FACES WERE BLACK SLOTS.** The face cavity was a big void with two 3-pixel eyes inside it,
   so at any hunting distance every wisp read as a pale jellyfish with a dark mouth. The cavity is
   now small (`.50,.58,.34`), the eyes are 3x bigger, sit proud of it, slanted, and carry a bright
   additive core at `.26` scale. The face now reads as TWO EYES across the room — biggest single
   readability win since R8.
2. **NO VARIETY BETWEEN FLOORS.** Every floor was "capture all wisps, different colour". Added
   `RULES`: a **CURSE** per floor (DRAUGHT +30% speed, SMOTHERED LAMPS amb .42, SHATTERED GLASS
   extra echoes, HUNGRY AGGRESSION global aggro, THE FUSE IS LIT, THE SILENCE half sense regen,
   CRACKED LENS 1.7x recharge, UNHOLY HOUR everything) and every curse pays a **score multiplier**
   x1.15 … x1.8, so a harder floor is a better floor. Shown as a HUD chip, on the level cards and
   on the lose panel.
3. **NO NEW MECHANIC SINCE R8.** New species **EMBER**: it carries a lit fuse, runs straight at you
   (aggro 999), the wick shrinks, the fuse ring on the floor closes in, a tick accelerates, and then
   it **detonates in your face** (blast, light, shake, -1 soul). Snuff it early and you bank
   `SNUFFED +150…500` scaled by the fuse left. It is a BONUS target (`realCount()` keeps embers and
   shards out of the floor tally) so a blown ember can never make a floor unclearable.
4. **THE WALLS WERE BLACK VOIDS.** 4 sconces in a 60 m room. Now 16 brackets (4 per wall), each with
   a flame, a glow sprite and an additive **wall wash** plane (only 4 real point lights, so the light
   budget and 60 fps survive). The room finally has edges.
5. **DAMAGE WAS A PINK WASH OVER THE WHOLE SCREEN.** It hid the room exactly when you needed to see
   what hit you. Fades .8 -> .45, chill .8 -> .35, danger vignette roughly halved, and the giant
   centred "-1 HEART" became a smaller "-1 SOUL" below the crosshair.
6. **THE WIN PANEL WAS A TEXT LIST ON BLACK.** Stars now land one at a time with a chime and a pop,
   there is a `NEW BEST SCORE` line, a `RELOAD UNLOCKED` callout, a bloom swell and a light pop.
7. **NO REWARDS BEYOND FLOOR STARS.** Added **RELOADS**: three star-gated builds — STEADY HAND (9★,
   cone 70% wider), DEEP FLASH (18★, range 26 -> 38 m), THIRD EYE (27★, 4 sense charges). Pickable
   on the start screen, saved, shown with lock states and a "next reload at N★" line. `applyAbil()`
   drives range/cone/maxSense everywhere.
8. **THE BLAST AND THE EMBER BLOWN THE SCREEN OUT.** First pass of the ember white-washed everything
   (bloomKick .9 + a 24-intensity light + a 2.5 m fuse ring). Tuned: fewer/smaller particles,
   bloomKick .35, shorter light, fuse ring .5-1.6, wick glow .34-1.0, and the fuse ring + wick are
   hidden the moment an ember is captured.
9. **PARS WERE GUESSES AND FLOOR 9 WAS 4 MINUTES.** Pars retuned to ~12 s per real wisp (floor 9 is
   now 2:58, floors 1-3 1:15-1:55), and the floor cards now print curse + par + species so you can
   plan a run.
10. **THE START SCREEN DIDN'T EXPLAIN THE GAME ANYMORE.** Bestiary gained EMBER, the how-to explains
    CURSES and RELOADS, and the level cards carry the curse.

## Still weak (start the next round here)
- **The Vigil is brutally unfair**: standing still on wave 1 lost all three hearts in ~12 s. Wave 1
  needs a grace ramp (fewer spawns, slower wisps, a longer invulnerability window) or the endless
  mode is unplayable for anyone but a perfect player.
- **Wisps still read as smooth balloons** up close — the cowl is there but low-contrast against the
  robe, so the "hooded" silhouette is lost at 3-6 m. Needs a darker cowl seam / shoulder shading.
- **The floor is still a big empty dark band** in the lower half of the frame; the room needs props
  or a floor pattern near the player, not just at the centre.
- **Curses are not yet *felt* in the HUD**: the chip is small and easy to miss. A 2 s banner at floor
  start ("CURSE · SMOTHERED LAMPS") would sell them.
- **MIRROR is still subtle** at 20 m; the real one's floor shadow should pulse.
- **No optics/skin unlocks** — RELOADS are mechanical only; a lens tint or a HUD skin would add
  another reward lane.
- Nobody has listened to the music; it is verified to run, not to be good.
- The chandelier bloom is still hot at close range on floors 1 and 6; the floorboards still tile.
