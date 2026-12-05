# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 11 — camera, countdown and first-ten-seconds feel

Briefed as **bugs, controls, camera and game feel: it must feel responsive and
satisfying in the first 10 seconds.** I shot the menu, the countdown, round 1 idle
and driving, a pile-up, round 3, round 4 with the spinning bar, the win panel and a
20-second free-play run, and read the projected car state out of `window.__st`
instead of eyeballing it.

### The 10 worst problems, and what I did

1. **THE CAMERA FRAMED THE ARENA, NOT THE GAME.** The fit box always contained the
   whole disc at a 0.745 vertical budget, so the *height* bound and the frame kept
   34% dead sea down each side: the toys were 110 px tall and the floor was a
   postage stamp. Goals are now 1.05 x 0.885 at a 31° pitch — the disc fills the
   frame width edge to edge and the toys are ~170 px. This is the single biggest
   change of the round.
2. **YOUR OWN CAR COULD LEAVE THE SHOT AND NEVER COME BACK.** The pivot was pinned
   to the arena centre and clamped to 0.30 R, so driving to the far lip put you 40 px
   tall behind the roster cards, half hidden by the lip. The camera now takes a
   player-weighted focus point, leans towards a tight pile-up, and a new
   **off-screen chevron marker** (coloured per toy, pinned to the frame edge,
   pointing back) means nobody is ever lost.
3. **THE ROUND STARTED BLIND.** The floor shrank for 1.7 s under a banner and then
   play began with a 30 px "GO!" in world space. There is now a real **3 · 2 · 1 ·
   GO!** (2.85 s, ink-outlined number over the platform wall, a beep per tick, a
   flash + shockwave + shake on GO) with the toys frozen on their start ring.
4. **THE AI RAN OFF AT THE COUNTDOWN.** (found by shooting, not by reading) When I
   re-gated the input block the AI kept its old `drive || attract` guard removed for
   a moment and the whole field charged the middle during the countdown. The gate is
   back and explicit: player input and AI only when `state === 'play'`, parade only
   in the menu.
5. **THE CLIMB-BACK WINDOW WAS INVISIBLE.** Going over the lip gave you 1.95 s and
   no idea of it, plus two UI elements saying the same sentence (the red EDGE! bar
   *and* a toast). The bar now names the fix ("hold a drive key — climb back!") and
   carries a **draining deadline bar**; the duplicate toast is gone.
6. **THE SPINNING BAR WAS THE LEAST TOY-LIKE THING ON THE FLOOR** (a thin grey pole,
   a yellow stick, two red cubes) and it is the hazard you must read fastest. It is
   now a fat candy barber-pole batter: striped beam, two glossy ball mallets, cream
   collars, and the collision radius was widened to match the new silhouette.
7. **THE MENU ATTRACT MODE OPENED ON A PILE-UP.** The fight AI ran in the menu and
   the four toys ground against each other in the middle for as long as anybody
   looked at the title screen. They now drive a tidy **parade** on three radii and
   never touch.
8. **HIT FEEDBACK WAS WHISPER-QUIET.** Small collisions printed `thump / boink`
   at 24 px in flat white, which read as a rendering glitch rather than a bonk.
   They are now shouting toy words at 31 px in cream with the ink stroke.
9. **THE MOJO ROSTER CARD WAS UNREADABLE** — 0.42 x 0.55 opacity put the description
   at 23% contrast on cream. Inactive cards are now 0.68 / 0.72.
10. **THE COUNTDOWN, THE BANNER AND THE FAR LIP ALL FIGHTED FOR THE SAME PIXELS.**
    The number went through three placements (46% over your own car, 23% on the far
    lip) before landing at 83% over the platform wall, with the banner moved to 39%
    so the two never overlap.

### Verified

Zero console errors and 60 fps on: the menu, the countdown, round 1 idle and
driving, a four-car pile-up, round 3, round 4 with the bar + posts, the win panel
and a 20-second run that ended a round and rolled into round 2.

### Still weak (honest list for round 12)

- **The floor print is still washed out.** The cream/yellow playmat has very low
  contrast against the toys and the danger ring near the lip does not read; with
  the arena now much bigger this is the most obvious remaining art problem.
- **Nobody has played a whole 5-round cup with the round-11 camera.** The new fit
  is untested over a long session, and round 5 (r = 7.4) may now be *too* close.
- **The camera still does not track a single car closely.** It frames the arena and
  leans a little; C gives a close cam but that is a separate mode, not a feel fix.
  A speed-based dolly or a look-ahead lead vector would add pace.
- **The gust fans are still white ring + pinwheel** and read as beach toys, not wind.
  The wind streaks are still pale.
- **No music bed, no difficulty options, no touch/gamepad.**
- **The combo chip still does not pulse**, and the score bump is the only reward
  feedback on the HUD.
- **Teetering on the FAR lip is still partly hidden** by the platform: the car hangs
  below floor level so its lower half is occluded. An x-ray silhouette or a floor
  marker under a hanging car would close it.
- **The pause blur is a downsampled smear.**
- **Boost feedback is thin**: sparks + a ring, but no exhaust plume or trail, and
  the HUD meter is the only thing that says "ready".

### Older rounds (summary)

- **Round 10** — camera fit-solver honesty (centred AND full), fit the playable disc
  only, 35° pitch, HUD-aware framing, pennant rescale, toy parcels, warm weak
  planks, petrol oil slick, de-cluttered toasts, Gale Dock junk drawer fixed,
  gold/slate end panels + a four-second confetti rain.
- **Round 9** — box-fitting camera rewrite, AI safety ring, teeter window 1.95 s,
  aggression ramp pushed later, gust force down, spectate floor, QA hooks.
- **Round 8** — fifth toy (MOJO + herder brain), gust fans, weak planks, the SLAM
  crate, cup 6 GALE DOCK, compacted menu, hazard chips.
- **Round 7** — art direction: two-value toy cars, printed playmat, battle decals
  and lip, deeper sea, key/rim lighting, bloom, sticker HUD.
- **Round 6** — camera fit-everything solver, cars 12% bigger, cups smaller, slower
  top speed, teeter window + slow-mo, decals, speed streaks.
- **Round 5** — speed/steering retune, "YOU" pennant, danger vignette, AI idle
  stations, real KO scoring, spectate camera.
- **Round 4** — climbable teeter lip, SCORE ATTACK mode with lives, combo/KO points,
  four tellable toys.
- **Round 3** — beach ball, launch pads, ballistic Y, SHIELD/NITRO/GOO crates, cup 5
  MAYHEM PIER, sudden death, KO tally.
- **Round 2** — sky/sea/clouds, ink outlines, googly eyes, printed floor with a live
  danger stripe, lighting, sticker HUD, bloom + grade.
- **Round 1** — camera fitted to the action, sea/crowd/toys, drift, pause, camera
  toggle, clutch save, AI targeting rewrite, cups with stars, unlocks and a save.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions,
  three AI personalities, power-ups, hazards, a crumbling arena, BONK pop-ups,
  Web Audio only.
