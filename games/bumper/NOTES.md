# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 24 — FUN & DEPTH: a power curve, a target, and a grade

Briefed as: **fun and depth** — difficulty curve, variety, goals, rewards,
juice, reasons to replay. I shot the menu, six brawl runs (cups 1 and 8,
score attack, hot seat, overdrive fired from the QA hook), the lose panel and
the win panel, and read every PNG.

### The 10 worst problems I saw going in

1. **The player had exactly one verb.** Twenty-three rounds of tuning gave you
   the boost button and nothing else. There was no power curve, nothing to
   build towards inside a round, and no reason to go looking for a fight —
   you could play passively in the middle forever and lose nothing.
2. **The score had no target.** Stars only ever said "did you win the cup", so
   a 3–0 scored with 40 points read exactly like one scored with 3000. There
   was nothing to chase on the way back into a cup you had already beaten.
3. **Nothing taught a new control.** (This became true the moment I added one
   — see below — and it is the failure mode that bit me first.)
4. **The YOU pennant floated a whole car-length above its own toy**, so in a
   pile-up it read as belonging to whichever car was behind it.
5. **Hit decals built into a brown haze.** Every bonk stamped a 0.26-alpha
   print and they faded at 0.085 every 0.7 s; by round 4 the mat was mud and
   stopped reading as printed plastic.
6. **The banner smeared.** `bannerin` held at full opacity to 78% and then
   faded over 22% of 1.5 s — a translucent grey word sat across the middle of
   the plate for a third of a second after you had read it.
7. **The AI walked through the living hazards.** Round 23 added a gull and a
   crab; every toy kept driving straight through a dive and straight into the
   crab, which made the two new enemies look like scenery at the exact moment
   the floor got interesting.
8. **The "you're out" chip was 86% translucent** over a bright blue mat —
   unreadable at the moment you most need to read which key does what.
9. **First pass at the new gauge was tuned wrong:** heat hit 100% in about ten
   seconds of ordinary play, so overdrive was a constant state instead of a
   reward for a good round.
10. **The overdrive readout was invisible:** the bar sat empty for the whole
    6.5 s (heat is spent on firing) and the running fill was pale gold on a
    cream card.

### What I changed

1. **HEAT → OVERDRIVE (the big one — a new player-side system).** Every solid
   shove, every knockout you land, and every knockout you *eat* fills a gauge
   (bottom-left sticker, above the boost card). At 100% the card goes gold and
   says **PRESS E**; `E` fires **OVERDRIVE** — 6.5 s of glowing gold: +40%
   acceleration, +22% top speed, ×1.5 mass, a fire trail, pulsing ground rings
   and a rising saw-stack sfx. A full gauge auto-fires after 7 s so nobody
   loses it, and it cools at 7/s if you stop feeding it, so the fight has to
   be sustained. This is the thing you now play *for* in the middle of a
   scrap, and it is a comeback tool: being flattened pays 18 heat.
2. **Per-cup PAR + an S/A/B/C/D grade.** `parOf(i) = 800 + i*420`; every cup
   card on the menu now prints `par 800`, and the result panel leads with a
   big coloured grade letter and the par it was measured against. Stars say
   "you won"; the grade says how well, and gives a cup you have already beaten
   a reason to be replayed.
3. **The new control is taught three ways:** an `E OVERDRIVE` keycap in the
   menu key row, a HEAT rule in the printed tip strip, and the gauge's own
   `PRESS E!` label in play.
4. **Readability pass:** YOU pennant down to 2.5 units (roofline, not sky);
   decal alpha 0.26→0.17 with the inner ring at 0.10 and the fade rate
   doubled; the banner now pops out at 84% instead of dissolving; the
   "you're out" chip is opaque ink at 15px/900.
5. **AI respects the living hazards.** A gull in `aim` is now a 4.4-unit
   no-go zone (and the toy eases off the throttle in it); a crab is a wall
   unless the toy is big, boosting, or fast enough to flip it.
6. **Overdrive readout fixed:** the bar DRAINS as the timer while overdrive
   runs (so the corner always answers "how much fight do I have left"), in
   deep orange rather than pale gold, with an orange-rimmed card.
7. **Gauge retuned** after measuring: ~half the old gains, so a full bar is
   three or four knockouts or a sustained fight, not ten seconds of bumping.

### Verified

Zero console errors on: the menu, six brawl runs with driving/boosting/
overdrive (cups 1 and 8), SCORE ATTACK from the menu, HOT SEAT from the menu,
the win panel and the lose panel. QA hooks added: `__game.heat(n)`, `__game.od()`.

### Still weak (honest list for round 25)

- **Overdrive is player-only.** The toys never get one, so late cups do not
  escalate with it — a rival who lights up gold once a round would make cup 7
  and 8 feel meaner without touching the hazard count.
- **Heat only comes from car-on-car contact.** Gull dives, crab pinches, surf,
  bombs and crumbling planks fill nothing, so in cups 6–8 the gauge is fed by
  the least interesting part of the floor.
- **The par numbers are guessed, not measured.** I never played a full five-round
  cup end to end to find out what a good score actually is.
- **No touch / gamepad support** (round 22, untouched).
- **HOT SEAT still has no on-screen hold meter** (round 23, untouched) and I
  still have never seen a 10-second hold through to the win panel.
- **Camera is still solver-led:** a circular arena in a 16:9 frame leaves a lot
  of empty sea, and I did not attempt to crop the disc.
- **A soft grey wash** appears over part of the mat in some frames (shadow /
  bloom artefact). Pre-existing; not chased this round.
- **No new music bed** — overdrive reuses the existing procedural track.

### Older rounds (summary)

- **Round 23** — SEAGULL + PINCH THE CRAB enemies, HOT SEAT mode, cup 8
  SEAGULL SHORE, menu honesty, legend chips + banners.
- **Round 22** — art direction pass: underside follows the crumbling radius,
  real lighting contrast, printed vinyl playmat, emissive clouds, bigger faces.
- **Round 21** — responsive first 10 s: converging camera fit, spawn ring, the
  GO! charge, opening protection, pop-ups thrown clear.
- **Round 20/19** — difficulty settings, hot potato, surf lane, hazard legend,
  procedural music, itemised round rewards, the receipt card.
- **Round 18** — HOT POTATO, SURF SURGE, cup 7 TSUNAMI TOYBOX, menu refit.
- **Round 17/16** — floor repaint, star-burst VFX, countdown rebuilt, safe rect.
- **Round 15/14** — safe-rect camera, fit-the-fight box, SPLASH! stamps, the
  BOUNTY, 5 paints, BOOST-KO / REVENGE bonuses.
- **Round 12/11** — box-fit camera, off-screen chevrons, 3·2·1·GO!, climb-back.
- **Round 10/9** — fit-solver honesty, toy parcels, oil slick, AI safety ring.
- **Round 8/7** — fifth toy (MOJO + herder), gust fans, weak planks, SLAM crate.
- **Round 6/5** — fit-everything camera solver, teeter + slow-mo, idle stations.
- **Round 4/3** — climbable teeter lip, SCORE ATTACK, combo/KO points, power-ups.
- **Round 2/1 + original** — sky/sea/clouds, ink, sticker HUD, arcade physics,
  AI personalities, crumbling arena, BONK pop-ups, Web Audio.
