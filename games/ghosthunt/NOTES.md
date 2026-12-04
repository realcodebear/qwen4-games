# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 8 floors, 5 wisp species, an endless **Vigil** mode, combos, bounties,
3 hearts, 1-3 stars per floor, best scores saved.

## Rounds 0-3 (summary)
- **R0**: WASD + drag-look + click-snap, seeded floors, chandeliers, portraits, particle pool,
  Web Audio, level select with stars/locks, `#all`.
- **R1**: fixed inverted W/S + black room, aim feedback (lock-on ring, hit marker, MISS),
  pointer lock + sensitivity + sprint + spirit sense + pause, damage telegraph, `__dbg()` hooks.
- **R2**: art pass — spectre rebuilt, OutputPass fix, film grade, volumetric beam cone, richer
  room, viewfinder HUD, captured-polaroid strip.
- **R3**: species table `SPEC` (wisp / sprinter / lurker / splitter / warden), floors 7-8,
  per-floor `mix`, the endless **Vigil** with waves.

## Round 4 (summary)
Readability + juice + goals: rebalanced lights (bloom, candles, spawn-facing fire), readable
room on floors 4-8 (fill light, emissive whisper), recharging spirit sense + edge chevrons with
distances, capture shockwave/suck/hit-stop/slow-mo, a procedural step-sequenced score, four
BOUNTIES per floor that double as the stars, staggered floating text, lurker breathing/frost
decals, and Vigil "moods" every 4 waves.

## Round 5 — FULL PLAYTHROUGH POLISH (this round)
Played the whole loop with shot.mjs (menu → floor 1 → walk → aim → snap → combo → hurt → lose →
win → next floor → floor 4 → Vigil) and looked at every PNG. The 10 worst problems and fixes:

1. **THE WISPS READ AS GLASS PERFUME BOTTLES.** Three rounds of fiddling had not fixed it, so I
   rewrote the silhouette and the material instead of tweaking them. (a) New `bodyGeo` profile:
   wide ragged hem → waist → shoulders → short neck (no spike, no bottle neck). (b) New
   **`hoodGeo`: a pointed monk's cowl** (lathe bell) that flares over the shoulders instead of a
   sphere knob, DoubleSide so you see the lightless *inside* of the hood, plus a black `throat`
   so you never see through the crown. (c) **The robe is no longer additive glass**: `GHOST_FS`
   now has a `uMode` — mode 0 is the cloth (NormalBlending, FrontSide, dark, ~0.8 alpha) and
   mode 1 is a thin additive rim shell. (d) **Vertical cloth folds** in the vertex shader
   (`p.xz *= 1 + fold*.075`) plus fold-based shading in the fragment shader, so light falls in
   creases instead of a smooth specular sweep. (e) Two-tier tattered hem. Result at 3-25 m:
   a dark hooded figure with two small eyes in a black cavity — not a decanter.
2. **A giant white sun burned a hole in the far wall.** The fireplace was 4 flames scaled 1.6 x
   2.4 with bloom on top. Replaced with a real hearth: black firebox, a coal bed, a wooden
   mantel, four *small* flames, and the point light cut 14 → 7 with a shorter range. No floor
   has a blown-out hotspot any more.
3. **The eyes were headlight ovals on the rim of the head.** Smaller (.62 x .40), pushed back
   into the cavity (z .145), tilted, glow sprite cut to .10 — and the per-frame update that was
   silently overwriting the eye scale with the old big values was fixed too.
4. **A wisp in your face filled the screen with pale cloth.** The near fade now starts at
   2.6 x scale instead of 1.7 and falls off quadratically over a wider band; the presence halo
   fades out inside 5.8 m and the contact shadow hides inside 3 m. You still get hurt at 1.75 m
   (that is the mechanic) but the screen stays readable.
5. **Edge chevrons were half off-screen and unreadable.** Inset widened (74/78 px) and the
   distance is now a dark pill with a cyan border instead of bare glowing text, so "10 m" is
   readable over a candle or a window.
6. **The captured-polaroid strip was 34 px and its label sat on top of it.** Photos are now
   46 x 56 with more padding, the strip moved up, and the CAPTURED label has clearance.
7. **The warden's iron fittings floated off the new head.** Collar, helm, crown spikes, chest
   furnace and the ragged sleeves were re-seated for the taller body (helm 1.80 → 1.99, crown
   1.99 → 2.15, collar 1.28 → 1.40, sleeves to the real shoulder line).
8. **Splitter shards orbited the old head height.** Orbiter Y and the whole aura/halo stack were
   re-centred on the new silhouette so nothing is detached from the body.
9. **Nothing verified the loop end to end.** Re-ran it: menu → HUNT → floor 1 → combo x2 →
   lose panel → TRY AGAIN, win panel → NEXT FLOOR (floor 2, 5 wisps), floor 4 (7 wisps, new
   lurker), the Vigil. **Zero console errors, 60 fps in `__dbg()` at every point**, no leaks
   from the new geometries (`__shared` flags kept).
10. **The cloth was still washed out white on the first pass.** Damped the rim term
    (`pow(rim,5)*.55` instead of `pow(rim,4)*.5`), deepened the fold shadow range and cut the
    additive shell opacity .55 → .34. The robe now reads as shrouded fabric with a cold rim.

## Still weak (start the next round here)
- **The room still has flat slabs**: the olive partition walls and the crates read as untextured
  cardboard boxes on floors 4-6. They want a real material pass (bevel + texture + a rim), not
  more lights. This is now the worst thing left in the game.
- **The floor-select cards are too transparent** — background chandeliers show through the text
  and the locked cards are near-unreadable. They also hide the par time and the best bounty set.
- **The lose panel is bare**: no floor name, no bounty checklist, no "you were 1 wisp short".
  The win panel is good; the lose panel should match it.
- **Close-up faces**: much better than R4 (dark cavity, small eyes) but the cowl peak is still a
  little rocket-nosed and the robe hem tatters read as thin strings at < 4 m.
- **Species still differ in behaviour, not in the rule you must play by** — no floor changes the
  catching rule itself.
- **Bounties are the same four shapes on all 8 floors.** Per-floor exotic bounties would give
  each floor character.
- **No unlocks besides floors** (no Vigil medals per wave, no viewfinder/polaroid skins).
- Level pars are still guesses; nobody has played all 8 floors at speed in one sitting.
- The floorboard texture still repeats visibly on the 62 m tower floor.
- Music is procedural and was never actually listened to — only verified it runs without errors.
