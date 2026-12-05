# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast at a marked target, watch the shadow
approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron, chum your own line. Land it -> it thrashes
in the net while the weigh-in card pays out. 21 trips, 15 species, 5 lures, endless session.

## Rounds 1-13 (compressed)
- **R1 feel:** rod with a real reel + bend, per-state camera, readable fight, line durability,
  guaranteed biter, slow-mo catch. **R2 art:** procedural sky, water, bloom/grade, instanced
  trees, per-species models. **R3 content:** 10 species incl. Old Boot, trips incl. ENDLESS,
  the HERON, WEED snags, trophy shelf, touch input.
- **R4 fun:** hookset graded PERFECT/GOOD/LATE, combo, THE RUN event, deep-water casting pays,
  real fish silhouettes, personal bests. **R5-6:** the duel became a real duel, hard camera
  cut per state, click-while-waiting is a TWITCH, a SHADOW meter, 3 lines per trip.
- **R7 art:** water shader, golden-hour sun + rim light, glare pass, cabin/campfire/shrubs/mist,
  pier props. **R8:** camera snap on hook, difficulty pass, lure choices, HUD console.
- **R9:** fight heading solved from the camera, fight lane clamped off the pier, the catch became
  a scene (leap + close-up + card), surge telegraph, heron framing, music pad.
- **R10 full playthrough polish:** fight pacing, cast target made real, STRIKE camera, fight
  console with red zone, popups collision-stacked, payoff framing, level-select polish.
- **R11 bugs/camera/first-10-seconds:** fish kept out of the pier/lens, hookset shrinking ring,
  LINES row restyled, rod wind-up clamped, surges take line even when released.
- **R12 art direction:** water shader rewritten (ripple normals, real sky reflection, glitter,
  sun pillar), all five palettes repainted, fish rebuilt with painted skin maps + real fin
  membranes + eyes, hairline fishing line, duel camera punched in, 150-tree forest wall.
- **R13 new content:** 3 species with their own verbs (Mirror Carp DIVES, Mud Lurker AMBUSHES,
  Glass Darter), CHUM (key E), RISING WATER bonus, the DIVE that inverts the duel, the `set`
  goal type, trips 18-21 (rises / lurkers / storm carp / three-species finale).

## Round 14 (this round) — FUN, GOALS AND READABILITY
### The 10 worst problems I saw (screenshots: start, level select, wait, strike, fight x3,
### dive, rises, bonus HUD, win panel, auto-bot run)
1. **Trip 21 was literally unreachable.** The trip grid was a fixed 5x152 px with `max-height:47vh`
   and no visible scrollbar: the last two trips sat below the fold with their tag text clipped
   mid-word. Nothing told you to scroll.
2. **Every trip had exactly one goal and nothing to chase inside it.** Catch N / score N. No
   secondary objective, no way to play a trip "well" beyond not failing.
3. **The rises — the one thing the lake does on its own — were invisible.** A rise 25 m out was a
   ~1.5 m additive ring: a few white pixels. The player learned "RISING WATER" from HUD text.
4. **The duel camera was punched in past the point of readability.** R12's framing put the hooked
   fish 75 % across the frame with the angler reduced to a shoulder in the corner and the line
   leaving through the top of the screen.
5. **The angler was a lavender capsule.** A blue shirt lit by a golden-hour sun turns purple;
   from behind he was a featureless blob and the worst thing in every fight frame.
6. **The bonus/score HUD had no room.** Adding anything to the goal chip pushed it into the LINES
   plate (they were 4 px apart at 70 px).
7. **Level cards said "best" only if you had a best** — a fresh trip showed an empty line, so the
   select screen gave no sense of what had been played.
8. **Nothing recorded which trips you had mastered**, only stars and score.
9. **The start-of-trip hint never mentioned the trip's own twist**, so trips 18-21 started with
   no idea what was new.
10. **The weigh-in / win panel did not report the trip's side goals**, so a player could never
    tell what they had missed.

### What I changed
- **NEW SYSTEM · BONUS OBJECTIVE on every trip.** `bonusFor(level)` derives a second, smaller
  goal from the trip's own roster, on a 5-kind cycle that steepens every 5 trips:
  `perfect` (N perfect hooksets), `big` (a fish over N cm, scaled to the biggest species ON that
  trip so it is always reachable), `combo` (reach a ×N streak), `species` (land N different fish),
  `noloss` (lose no lines — paid at the flag fall). Pays **+400 pts** with a gold popup, confetti
  burst, slow-mo, record chime; shown live in the goal chip (`BONUS 1/3 · REACH A ×3 STREAK`),
  on the trip card, in the start hint and on the win panel. Cleared bonuses are saved
  (`SAVE.bo`) and tick green on the trip card. This is the round's main depth addition: every
  trip now has a goal AND a style of play to master.
- **Rises are now an event you can see from the pier.** Each rise carries a dark feeding SLICK
  that swells on the surface, a ring 3x wider than before (up to ~13 m across when it pops), and
  a **leaping fish**: a pooled arcing silhouette (8 of them) with spray droplets thrown off it.
  `riseReset` clears all three.
- **Duel camera re-centred** (R14): camera pulled back 2.80+0.50·near, side 1.40+0.22·near, FOV
  40, look target blended 26 % toward the pier. The fish now sits near centre frame with the
  whole angler, rod, line and wake in shot.
- **Angler repainted:** rust-red flannel shirt, sand hat. He reads as a person against the water
  instead of a purple pill.
- **Level select rebuilt as a flex column:** the panel is now height-bounded, the grid takes the
  leftover room and scrolls with a real amber rail, cards are compact (4 columns at 1280), names
  wrap instead of truncating, every card shows a best-score line and its ★ bonus objective, and a
  "21 TRIPS · SCROLL FOR MORE · ★ IS THE BONUS OBJECTIVE" rail sits under the grid.
- **HUD spacing fixed** for the taller goal chip: LINES 70→96 px, SHADOW 106→128, FRENZY 132→156.

Verified: zero console errors on load, `#all`, trips 1 / 8 / 18 / 21, level select, cast, strike,
surge, weed snag, dive fight, rise + leaper, bonus payout, win panel, a 20 s auto-bot run.

### Still weak (start next round here)
- **The bonus objectives are generated, not designed.** A cycle of five kinds is variety, not
  craft: hand-write `bonus:{}` for the 21 trips so each one fits its fiction, and make the reward
  matter more than +400 (a star nudge, an extra chum charge, a lure unlock).
- **Nothing new was added to the DUEL this round.** The fight still has four verbs (release on
  surge, hold on dive, tap weeds/logs, shoo heron) and the same tension bar for 15 species.
  Per-species fight *personalities* (a pike that only surges in bursts, a carp that feints) are
  the obvious next depth pass.
- **The wait is still one button.** No wind drift, no re-aim, no reason to move the lure except
  chum. The rises are now visible but you still cannot steer toward them.
- **The rise leaper is a dark ellipsoid**, not a fish shape; at 20 m it reads as a rock.
- **Fish colour at distance** is still the R11 problem for the darkest species (the Mud Lurker in
  the dive shot is a brown log).
- **No stats / records screen.** Personal bests exist per species but there is nowhere to look at
  them outside the select-screen shelf; no totals, no best trip, no completion percentage.
- **The weigh-in card is still text only** — no portrait, no size comparison.
- **No music melody**; the pad is still a drone and the trips share it.
- **Star thresholds have never been traced** for trips 18-21, and the +400 bonus now shifts them
  all by one notch — they need re-checking.
