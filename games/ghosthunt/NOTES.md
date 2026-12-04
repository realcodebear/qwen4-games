# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 8 floors, 5 wisp species, an endless **Vigil** mode, combos, bounties,
3 hearts, 1-3 stars per floor, best scores saved. `#all` opens every floor.

## Rounds 0-4 (summary)
- **R0**: WASD + drag-look + click-snap, seeded floors, chandeliers, portraits, particle pool,
  Web Audio, level select with stars/locks, `#all`.
- **R1**: fixed inverted W/S + black room, aim feedback (lock-on ring, hit marker, MISS),
  pointer lock + sensitivity + sprint + spirit sense + pause, damage telegraph, `__dbg()` hooks.
- **R2**: art pass — spectre rebuilt, OutputPass fix, film grade, volumetric beam cone, richer
  room, viewfinder HUD, captured-polaroid strip.
- **R3**: species table `SPEC` (wisp / sprinter / lurker / splitter / warden), floors 7-8,
  per-floor `mix`, the endless **Vigil** with waves.
- **R4**: readability + juice + goals: rebalanced lights, recharging spirit sense + edge
  chevrons, capture shockwave/suck/hit-stop/slow-mo, procedural score, bounties = stars,
  lurker breathing/frost decals, Vigil "moods" every 4 waves.

## Round 5 (summary)
Full playthrough polish: the wisp silhouette was rewritten (hooded robe + monk's cowl instead of
a glass decanter), the blown-out fireplace hearth was replaced, eyes shrunk and pushed into the
cavity, near-fade so a wisp in your face stops filling the screen, chevrons inset + distance
pills, polaroid strip resized, warden/splitter fittings re-seated on the new body.

## Round 6 — BUGS, CONTROLS, CAMERA AND GAME FEEL (this round)
Focus was "the first ten seconds must feel good and nothing may be janky". Played the loop with
shot.mjs (menu, first seconds, walk, look, snap, combo, hurt, lose, win, floors, Vigil, floors
3-8 with `#all`) and looked at every PNG. The 10 worst problems and what I changed:

1. **THE WHOLE GAME WAS BLOWN OUT.** The torch was `470 / decay 1.85 / penumbra .78`, so any wall
   it touched became a featureless white slab with a hard edge — the room read as lit paper, and
   every capture burned a white hole in the floorboards (the fx point light was 90). Rewrote the
   light budget: torch `175 / decay 1.35 / penumbra .88 / angle .50` (soft, wide, warm pool),
   capture light 90 → 24 with a shorter throw, lantern 6.5 → 11 so the near floor is not black,
   and all five Vigil moods rescaled to the new falloff. No frame has a white slab any more and
   the wood, plaster and stone all read as material again.
2. **WISPS READ AS WHITE PAPER CONES / TRAFFIC CONES WITH LEGS.** The additive aura shell drew a
   hard white outline around a dark body, and the hem rips were deep enough to hang as strings.
   Rewrote `GHOST_FS`: the cloth now gets a fake key light from over the shoulder (`.40 + .60 *
   dot(n, up-left)`) so the robe has VOLUME instead of an outline; the rim term dropped to
   `rim*.09 + rim^5*.20` and is tinted with the species colour; the aura shell is now
   `uColor` with `rim^2` at .26 haze instead of white `rim` at .34; hem rips .34/.13 → .15/.06.
   At 3-15 m a wisp is a dark hooded figure in coloured cloth with two eyes.
3. **TWO WISPS COULD SPAWN INSIDE EACH OTHER.** `spawnWave` kept the last *rejected* spot when
   all 60 tries clashed, so floor 1 spawned two wisps 1.4 m apart that read as one broken ghost.
   Rewrote it: 90 real rejection tries, an adaptive min-distance, and a golden-angle ring
   fallback that is always legal and never stacked.
4. **THE FIRST TEN SECONDS HAD NO CATCH IN THEM.** The opening wisp spawned 12-15 m away and the
   idle wanderer then walked 6 m further off in the first seconds. The first wisp of a floor now
   spawns 8.5-10 m dead ahead, and idle wisps **loiter around the spot you found them** instead of
   wandering to a random corner. Also added a dolly-in on every floor start (`camera.fov = 96`,
   eased to 76) so the level opens like a camera finding its subject.
5. **"NEW: SPLITTER" WAS ANNOUNCED ON THE WRONG FLOOR** (floor 4 introduced it silently, floor 5
   repeated it; floor 1 said "NEW: WISP"). `NEW_SPECIES` is now derived from the mixes themselves
   and skips the base wisp. Floor 6 correctly says WARDEN, floor 4 SPLITTER, floor 1 nothing.
6. **FLOATING TEXT PILED INTO AN UNREADABLE STACK** — five texts on one x. Every text in a burst
   now gets its own column (`FT_X`) *and* its own height, the live count is capped at 6, and the
   bounty banner moved off the combo row.
7. **THE CAPTURE SHOCKWAVE COVERED HALF THE SCREEN** — a 300 px DOM hoop plus three overlapping
   3D rings. Now one 165 px coloured hoop, one body ring and one floor ripple, thinner, faster,
   quadratic fade.
8. **THE SPIRIT SENSE AURA WAS A WHITE BLINDFOLD** at close range (a 2.6-scale additive sprite at
   full opacity right in your face). It now fades quadratically inside 6 m and shrinks with it.
9. **CONTROLS: THE CAMERA WHIPPED INTO THE CEILING** on the first mousemove after pointer lock
   (a huge synthetic movement delta). Per-event deltas are clamped to ±90 px now.
10. **THE PANELS WERE THE WEAKEST UI IN THE GAME.** The lose panel was three bare lines: it now
    shows the floor name, difficulty, wisps captured, "N left", the full bounty checklist with
    ticks/crosses, time, best combo and score. The floor cards are opaque again (chandeliers no
    longer show through the text), locked cards are readable, and every card now shows its PAR
    time, its difficulty and the species it introduces.

Also fixed: partition walls shared the outer-wall texture repeat and stretched into flat olive
cardboard — each slab now clones the wallpaper at a repeat matched to its own size.

## Still weak (start the next round here)
- **Nobody has listened to the music**; it is verified to run, not to be good.
- **The room is still dark in the near field** — the bottom third of the frame is nearly black
  when you stand still. Needs a subtle floor bounce or a wider lantern, tested against the
  "no blowout" rule.
- **Species differ in behaviour, not in the rule you must play by** — no floor changes the
  catching rule itself (the old R5 complaint, still true).
- **Bounties are the same four shapes on all 8 floors.** Per-floor exotic bounties would give
  each floor character.
- **No unlocks besides floors** (no Vigil medals per wave, no viewfinder/polaroid skins).
- Level pars are still guesses; nobody has played all 8 floors at speed in one sitting.
- **The wisp hem still reads as a few thin strands** at < 4 m, and the presence halo makes the
  white lurker a bit blobby at 20 m.
- The floorboard texture still repeats visibly on the 62 m tower floor.
- The **hit marker is very small** compared with the capture burst; a bolder "snapped" tick would
  make single catches feel better.
