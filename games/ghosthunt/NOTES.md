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
- **R2**: art pass — spectre rebuilt (hood + face cavity + vapour shader), OutputPass fix,
  film grade, volumetric beam cone, a much richer room, viewfinder HUD, captured-polaroid strip.
- **R3**: real species table `SPEC` (wisp / sprinter / lurker / splitter / warden), floors 7-8,
  per-floor `mix`, the endless **Vigil** with waves, debug hooks.

## Round 4 — READABILITY, JUICE, GOALS (this round)
Shot the game first (menu, floor select, floors 1/5/7, walk, aim, snap, sense, hurt, win, lose,
vigil) and reviewed every PNG. The 10 worst problems and what I did:

1. **The wisps read as glass bottles / perfume flasks.** The lathe profile pinched to a spike at
   the top, so the head was a knob on a bottle. New profile (rounded cowl → wide shoulders →
   flared fraying hem), the cowl moved up and got a bright additive rim shell, the face void and
   eyes were re-placed and shrunk so you get *two eyes in a dark hood* instead of one gold blob.
   Sleeves moved to the real shoulder line, splitter shards orbit the cowl.
2. **Lights blew out the whole screen.** One fireplace dead ahead at spawn was a giant orange sun.
   Bloom .55/.80 → .42/.92, all candle/chandelier/sconce sprite glows cut ~45%, fire and sconce
   lights reduced, exposure and ambient rebalanced. Also a real bug: `buildLevel()` ran *before*
   the player was repositioned, so "keep furniture away from spawn" was using the previous floor's
   spawn point. Fixed the order.
3. **The room was unreadable** (floors 4-8 were a black void). Lighter parquet, brighter ambient +
   hemisphere, a **second fill light from the opposite side** (wall faces turned away from the
   first light rendered as flat black rectangles), and a whisper of emissive on the darkest
   materials. The pure-black MeshBasic fireplace hearth is now an ember material.
4. **You could not find the wisps.** The hunt was 10 minutes of wandering. Spirit sense now
   **recharges** (one eye per 13 s, with a filling animation on the HUD eye) and the three nearest
   wisps **always** get an edge chevron with a distance in metres; the sense lights them all up.
5. **Captures had no impact.** Added a screen-space shockwave (`.boom`), a `suck()` particle swirl
   dragged into the capture point, two extra rings (one on the floorboards), a bigger burst, and
   hit-stop that scales with the combo — plus **slow-motion for 0.34 s on a x3+ combo**.
6. **No music at all**, only a drone. A procedural step-sequenced score now runs in play: bass
   heartbeat, hi-hat and a sparse minor bell arpeggio, with tempo and density driven by danger and
   wave number, on their own gain node so they duck out on the menus.
7. **Stars were just "how many hearts you kept"** — no goals, no reason to replay a cleared floor.
   Every floor now posts four **BOUNTIES** in the HUD (CLEAR THE FLOOR / UNDER m:ss / CHAIN xN /
   NOT TOUCHED). They tick live (the timer chip greys out and buzzes when you miss it), pay +250
   with a fanfare, and the stars are the bounties you finished. The win panel shows a grade
   (APPRENTICE / EXORCIST / MASTER HUNTER / GHOSTMAREST), the bounty checklist and the best combo.
8. **Floating texts printed on top of each other.** A rolling slot queue staggers them; bounty
   banners only fire during play so they can never land on the win panel (that produced literal
   overlapping text and an `undefined` grade when 4 bounties finished at once).
9. **Lurkers were an unfair ambush in a dark corridor.** A lurking wisp now breathes: cold motes
   rise from the floor near it, a low breath tone scales with proximity, and it leaves a **frost
   decal** on the boards (pooled, 8 of them). Its presence glow is no longer fully zero while dark.
10. **The Vigil was the same room forever, and the game-over panel had a wisp sitting on it.**
    The Vigil now applies a **mood every 4 waves** (CANDLELIGHT / BLACKOUT / HOARFROST / BLOOD MOON /
    FLOODLIT) that changes fog, beam colour and intensity and the ambient tint, announced in the
    wave banner and the HUD. On death all remaining wisps dissolve so the panel is readable.

Also: the menu how-to now explains the bounties and the arrows.

## Still weak (start the next round here)
- **Some props still render as flat black slabs** — the partition walls and bookcases on floors 4
  and 6. The second fill light helped but did not kill it; they probably want a real material pass
  (or a small emissive rim) rather than more lights.
- **Up close the wisp face is still odd**: two gold ovals in a black sphere. It reads fine at
  8-25 m (which is where you hunt) but a close-up photo would want a proper cowl interior.
- **The near-fade is now aggressive** (a wisp within ~1.9 m is almost invisible). It stops the
  white-screen but it is a trade: you cannot snap something in your face any more.
- **Species still only differ in behaviour, not in how you must catch them.** A lurker is "wait
  for the lunge", a warden is "snap twice" — there is no floor where the *rule* changes.
- **Bounties are the same shape on all 8 floors** (clear / time / combo / flawless). Per-floor
  exotic bounties ("capture 3 splitters", "no spirit sense", "finish under 90 s with 1 heart")
  would give each floor its own character.
- **No unlocks besides floors.** Nothing to chase in the Vigil (no medals per wave, no skins for
  the viewfinder or the polaroid frame).
- Level pars are still guesses; a full 8-floor run has never been played at speed.
- The floorboard texture still repeats visibly on the 62 m tower floor.
