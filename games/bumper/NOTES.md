# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 12 — ART DIRECTION: the plate, the light and the frame

Briefed as **visual quality and art direction: nothing may look placeholder, flat
or debug-like.** I shot the menu, the countdown, first-ten-seconds driving, a
pile-up with a boost, round 4 with the bar + posts, a KO with a combo, a teeter on
the far lip and the champion panel, and read the shots as a harsh reviewer.

### The 10 worst problems, and what I did

1. **THE PLAYMAT WAS A WASHED-OUT CREAM VOID.** Every wedge of the old print sat
   between 0.94 and 1.00 luminance, so under the key light it clipped to white,
   the cars (also cream/white bumpers) dissolved into it, and the arena read as a
   blank dinner plate. The print is rebuilt: 20 wide wedges of ivory / deep mango
   / coral, real ink seams (was a 3 px 16 %-alpha line), an ink-ringed teal centre
   field, ink-outlined teal guide rings with cream pips, and a bolder sunflower
   medallion. The toys are now unmistakably the brightest thing on the plate.
2. **THE DANGER BAND DID NOT EXIST.** My first rewrite drew the tomato/cream lip
   wedges as one ring path with two arcs; Canvas filled it unreliably and painted
   the whole band cream, so the single most important "you will fall here" signal
   vanished into the plate. It is 20 per-wedge tomato/cream wedges, 1.45 units
   wide, with a 7 px ink line inside and out, and the ambient-occlusion gradient
   now draws UNDER it instead of grey-washing it to dusty pink.
3. **THE CAMERA CROPPED YOU.** The fit box used `hang = R + 0.35`, i.e. the lip sat
   exactly on the frame border, and a teetering car at the wall was sliced in half
   by the edge of the screen — the worst possible moment to lose your own toy.
   `hang` is now `R + 1.55`, the post-solve `dScale` squeeze is gone, and the
   look-target lag dropped from 100 ms to ~70 ms (it was throwing the solved frame
   off-target exactly when a car hung over the lip). Verified with a deliberate
   left-lip teeter: the whole car is in frame.
4. **EVERY DUST PUFF WAS A HARD WHITE MARSHMALLOW.** Drift smoke, landing dust,
   ball bounces, wind and boost exhaust were all lit *spheres*, which at this
   camera distance rendered as a trail of glossy white balls rolling over the
   playmat. There is now a pooled `puffs` system: camera-facing quads with a soft
   radial alpha (three lobes so a puff is not a perfect circle). Boost also throws
   a real exhaust plume plus a ribbon of tiny cinders in the toy's own colour.
5. **THE BOOST TRAIL LITTERED THE FLOOR WITH GOLD HEXAGONS.** The icosahedral
   sparks were 0.12–0.24 units and fully `toneMapped:false`, so a boost left a
   spray of flat gold dinner-plate hexagons on the mat. They are now 0.055–0.115,
   shorter-lived and pulled 35 % toward white; the collision sparks came down too.
6. **THE PICTURE WAS HAZY AND LOW-CONTRAST.** Bloom was 0.34 at a 1.75 threshold
   over a scene whose floor was already near 1.0, so a white veil sat on the whole
   plate. Bloom is 0.22 / 2.05, the grade contrast went 1.045 → 1.11 and saturation
   1.10 → 1.17 with a slightly deeper vignette, the sea lost some of its smeared
   diagonal swell, and the clouds went from a grey standard material (dirty smudges)
   to near-pure emissive illustration white.
7. **THE WATER BETWEEN THE PLATFORM AND THE HORIZON WAS ONE FLAT BLUE FILL.** The
   frame had no depth. The sea now has a deep/mid/turquoise ramp, a fine two-lobe
   chop in the middle distance and stretched crest foam (the first attempt printed
   a grid of polka dots — the crests are now masked by a second low-frequency wave
   so they read as wavelets).
8. **THE "YOU" RING WAS A SMEAR OF DIRT.** A flat 65 %-opacity white annulus on the
   new printed mat. It is a printed ring now: an ink-outlined tomato band with
   cream dashes on a canvas texture, slowly rotating, and the pennant sits higher
   so it stops covering your own car's face.
9. **BONK POPUPS LANDED ON TOP OF THE BONK.** Every word was projected straight
   onto the car that caused it, hiding both the hit and the "YOU" tag. Words are
   now thrown sideways off the impact, away from screen centre.
10. **THE HUD SAID THINGS IN INK YOU COULD NOT READ.** The countdown was floating
    plain white text over the near lip (now a yellow toy rosette sticker with an
    ink rim, moved to the empty centre medallion, banner moved to 26 % so the two
    never fight); the boost cooldown number was greyed out by a `saturate(.35)`
    filter on the whole card (now only the gauge desaturates); the combo chip never
    pulsed (it pops on every new multiplier); and the "climb back" bar sat on the
    left edge exactly where a teetering car lives (now top-centre under the cards,
    with the toast moved below it).

### Verified

Zero console errors and ~55–60 fps (headless) on: the menu, the countdown, first
seconds of driving, a four-car pile-up with a boost, a KO with a combo, round 4
with the spinning bar and bumper posts, a left-lip teeter with the climb-back bar,
and the CHAMPION panel.

### Still weak (honest list for round 13)

- **The floor print is now bold but the outer band is busy.** Sunburst + three teal
  rings + a tomato/cream lip checker + a red/white curb skirt is a lot of
  concentric rhythm; at a glance the lip zone and the curb compete. A simpler
  two-value outer field would probably read faster.
- **The camera still frames, it does not perform.** No dolly-in on a pile-up, no
  speed-based pull-back beyond the FOV kick, no look-ahead lead vector. The lean
  is 0.22 R and the player weight 2.15 — tuned by eye, never tested over a full
  5-round cup with the new `hang` margin (round 5 at r = 7.4 is now much closer
  in).
- **The near platform wall is still ~12 % of the frame** and is the least
  interesting thing in the picture. Pitch 0.585 rad is a compromise between seeing
  the print and seeing the toys as toys; nobody has A/B'd it.
- **The crowd and sea toys are still tiny background confetti.** The pennants,
  parasols and floating balls read as noise at the frame edges rather than as an
  audience.
- **No music bed, no difficulty options, no touch/gamepad.**
- **The gust fans are still white ring + pinwheel** and read as beach toys, not wind.
- **Teetering on the FAR lip is still partly occluded** by the platform (the car
  hangs below floor level). Needs an x-ray silhouette or a floor marker.
- **The pause blur is a downsampled smear.**
- **Power-up crates are still flat coloured boxes**; the "bad" trap crate reads as
  a dark lump rather than a hazard at gameplay distance.

### Older rounds (summary)

- **Round 11** — box-fit camera, player-weighted focus, off-screen chevrons, a real
  3·2·1·GO! countdown, AI gated out of the countdown, climb-back deadline bar,
  candy barber-pole batter, menu parade, louder hit words, readable roster cards.
- **Round 10** — camera fit-solver honesty, fit the playable disc only, HUD-aware
  framing, toy parcels, warm planks, petrol oil slick, gold/slate end panels.
- **Round 9** — box-fitting camera rewrite, AI safety ring, teeter window 1.95 s,
  aggression ramp, gust force down, spectate floor, QA hooks.
- **Round 8** — fifth toy (MOJO + herder brain), gust fans, weak planks, the SLAM
  crate, cup 6 GALE DOCK, compacted menu, hazard chips.
- **Round 7** — art direction: two-value toy cars, printed playmat, battle decals,
  deeper sea, key/rim lighting, bloom, sticker HUD.
- **Round 6** — camera fit-everything solver, cars 12 % bigger, slower top speed,
  teeter window + slow-mo, decals, speed streaks.
- **Round 5** — speed/steering retune, "YOU" pennant, danger vignette, AI idle
  stations, real KO scoring, spectate camera.
- **Round 4** — climbable teeter lip, SCORE ATTACK mode with lives, combo/KO points.
- **Round 3** — beach ball, launch pads, ballistic Y, SHIELD/NITRO/GOO crates,
  cup 5 MAYHEM PIER, sudden death, KO tally.
- **Round 2** — sky/sea/clouds, ink outlines, googly eyes, printed floor with a
  live danger stripe, lighting, sticker HUD, bloom + grade.
- **Round 1** — camera fitted to the action, sea/crowd/toys, drift, pause, camera
  toggle, clutch save, AI targeting rewrite, cups with stars, unlocks and a save.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions,
  three AI personalities, power-ups, hazards, a crumbling arena, BONK pop-ups,
  Web Audio only.
