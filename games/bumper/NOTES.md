# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 10 — full playthrough polish

Briefed as **polish the whole loop: start screen → win/lose → restart, zero console
errors, steady 60 fps, every rough edge fixed.** I shot the menu, round 1 (idle and
driving), Gale Dock round 5, Toybox Pro round 4, Storm Bay round 3, sudden death, the
win panel, the lose panel and the pause panel, and measured the projected arena box
with an `eval:` probe instead of eyeballing it.

### The 10 worst problems I could see, and what I did

1. **THE CAMERA SOLVER LIED ABOUT BEING DONE.** `frameSolve` broke out of its loop
   as soon as the fit box was *centred* — it never checked whether the box was
   *full*. So the arena settled at ~67% of the frame width with a dead band of
   platform wall and empty sea across the bottom of every shot. Ten passes now, and
   it only stops when it is centred **and** filled.
2. **The fit included the whole circus lip + platform wall**, which is not
   playable floor, so a third of the frame was decoration. It now fits the playable
   disc plus a 0.6-unit teeter margin and lets the lip run off the sides/bottom:
   the frame is arena instead of sea.
3. **The camera pitch was too steep for a 16:9 frame.** A 42° view turns the disc
   into a tall ellipse, so the vertical budget (which the top HUD eats) forced the
   arena small. Pitch is now 35° — the same vertical budget buys ~20% more width.
4. **The framing ignored the HUD.** The fit box is now biased down by a fixed
   0.10 NDC so its top edge lands exactly under the roster cards, and the vertical
   fill was tuned so a car teetering at the near lip is never cut off at the bottom.
   Measured: the disc lands at y 113…671 with nothing important clipped.
5. **The "YOU" pennant floated a whole car-length above its own toy.** With the
   flatter camera a world-space height projects to far more pixels, so the marker
   sat over whichever car happened to be behind. Height 3.85 → 2.55, scale 1.55 →
   1.28: it is now a tag on the car, not a waypoint.
6. **A teetering car's wheels went off the bottom of the frame** — the one moment
   you most need to see. Cars now contribute both a ground point and a roof point
   to the fit box, and the fit ring includes the teeter margin.
7. **Power-up crates were plain white boxes with a letter** (round 7 complaint,
   still untouched). They are now toy parcels: the power colour all over, a cream
   ribbon cross, an ink border, a round badge for the letter, and a floating name
   tag ("SHIELD", "NITRO", "GOO!") that rides above the crate and does not spin.
8. **The weak planks read as grey concrete slabs** with scratch marks. Rebuilt as
   warm scaffold wood: three boards, per-board grain, knots, four screws, an ink
   edge under the hazard-striped border — plus a **splinter overlay whose opacity
   tracks heat**, so the board visibly splits and groans before it gives.
9. **The oil slick was a rainbow blob.** It read as a rendering glitch on a
   saturated blue floor. Now near-black petrol with a faint sheen and two wet
   specular streaks, and it sits in the outer ring so it never lands on the bar.
10. **The UI stacked on top of the action.** The teeter tutorial toast and the
    red EDGE! bar said the same sentence at the same time, and the EDGE! bar sat
    at the bottom of the frame directly on top of the car you were trying to save.
    The toast is now once per game on cup 1 and reworded; the EDGE! bar moved to
    the left edge over open sea; the toast moved down so it clears the roster.

Also fixed this round: **Gale Dock was a junk drawer** — tier 6 now retires old
hazards instead of only adding (2 posts instead of 3, 1 fan instead of 2, oil pushed
out to 0.62 R). **The win/lose panel was a grey rectangle over a grey rectangle** —
the panel is gold for a win and cold slate for a loss, and a win now rains confetti
from above the camera for four seconds with crowd cheers and a camera punch instead
of one burst that was over before you read the title.

Re-tested clean: **zero console errors, 60 fps** on the menu, brawl round 1 (idle and
driving), Storm Bay round 3, Toybox Pro round 4, Gale Dock round 5, sudden death,
the win panel, the lose panel and the pause panel.

### Still weak (honest list for round 11)

- **The arena is 70% of the frame width, not 90%.** That is the honest price of
  "nothing is ever clipped + the top HUD clears". A 16:9 frame, a disc and a 35°
  pitch cannot give more without cutting a teetering car. If someone wants it
  bigger, the roster cards have to move off the top-centre.
- **Nobody has played a whole 5-round cup start to finish** with the round-9 pace
  numbers and the round-10 camera. Round length per cup is still unmeasured.
- **The middle of the floor is still a slow shove-fest.** The AI edge margin from
  round 9 is safe but the AIs park around 0.6 R and bump each other there.
- **The spinning bar is still a thin yellow pole with two red balls.** It is the
  least toy-like object on the floor and it is easy to miss at a glance.
- **The gust fans are still white ring + pinwheel**; they read as beach toys, not
  as wind. The wind streaks are still pale.
- **No music bed, no difficulty options, no touch/gamepad.**
- **KO score still has no floating "+450" number** at the point of the kill, and
  the combo chip still does not pulse.
- **The floor print is washed out.** The cream/yellow playmat has very low
  contrast against the cars, so the danger ring near the lip does not read.
- **Menu attract mode still starts with the toys in one clump** before the idle
  stations kick in.
- **The pause blur is a downsampled smear**; a real depth-of-field or a cheaper
  two-pass blur would look better.

### Older rounds (summary)

- **Round 9** — box-fitting camera rewrite (`frameSolve`), AI safety ring 3.0 wide,
  teeter window 1.95 s, aggression ramp pushed later, gust force 30 → 17, spectate
  floor, menu framing, `window.__st.dbgD` QA hook.
- **Round 8** — fifth toy (MOJO + herder brain), gust fans, weak planks, the SLAM
  crate, cup 6 GALE DOCK, compacted menu, hazard chips in a column.
- **Round 7** — art direction pass: two-value toy cars, printed playmat, rebuilt
  battle decals and lip, deeper sea with foam rings, key/rim lighting, bloom, sticker HUD.
- **Round 6** — camera fit-everything solver, cars 12% bigger, cups ~10% smaller,
  slower top speed, teeter window + slow-mo, battle decal layer, speed streaks.
- **Round 5** — speed/steering retune, "YOU" pennant, danger vignette, AI idle
  stations, real KO scoring, "you're out" chip + spectate camera.
- **Round 4** — climbable teeter lip (EDGE!/SCRAPE!/clutch save), SCORE ATTACK mode
  with lives + respawn, score/combo/KO points and bests, four tellable toys.
- **Round 3** — beach ball, launch pads, ballistic Y, SHIELD/NITRO/GOO crates, cup 5
  MAYHEM PIER, sudden death, KO tally, AI edge-braking rewrite.
- **Round 2** — sky/sea/clouds, ink outlines, googly eyes, printed floor with a live
  danger stripe, lighting, sticker HUD, pop-up avoidance, bloom + grade.
- **Round 1** — camera fitted to the action, sea/crowd/toys, drift, pause, camera
  toggle, clutch save, AI targeting rewrite, cups with stars, unlocks and a save.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions and
  an aggressor bonus, three AI personalities, power-ups, hazards, a crumbling arena
  with instanced debris, comic BONK pop-ups, Web Audio only.
