# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(~3700 lines, three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 5 — full-playthrough polish (this round)

Round 4 added the teeter and score attack. Round 5 was briefed as **play it end to
end and fix every rough edge**: menu → first 20 seconds → mid-game → knocked out →
win/lose → restart, with zero console errors and a steady 60 fps. I ran the game
with `shot.mjs` for ~20 screenshots (menu, opening, driving, boost, teeter, KO,
out, win panel, lose panel) and looked at each one.

**The 10 worst things I saw, and what I did**

1. **Holding W for 3 seconds killed you.** Top speed was 11.4 m/s on an arena 23 m
   across, so a new player crossed the whole floor in two seconds and was in the
   sea (and a round down, 0/1/0/0) before they had found the arrow keys. Speed is
   now 8.9 / 15.6 boosted, accel 19.5 → 15.5, boost impulse 9.5 → 7.6, reverse
   capped at -6, steering rate up so the slower car still turns. The first six
   seconds are now playable.
2. **You could not find your own car.** From the fitted camera the four toys are
   ~55 px blobs and the white ring + chevron under the player are invisible. The
   player now has a bobbing **"YOU" pennant sprite** above the roof (canvas texture,
   built once, `depthTest:false`) so your car is never lost.
3. **The red danger vignette was a full-screen mud wash.** At 0.9 opacity it turned
   the whole picture brown-red exactly when you most needed to see the lip. Now it
   starts at 62% radius, is much softer, ramps with `danger²` and caps at 0.72.
4. **Pop-ups piled up.** Four words overlapped into an unreadable mess ("EDGE!
   SPLASH! KO! EDGE!"). Only **two** pops may be live at once; a new big word evicts
   the oldest, your own words always win a slot, the separation box is wider, and
   `clearPops()` runs on every round start. The duplicated `EDGE!` 3D pop for the
   player was removed (the HUD chip already says it).
5. **The teeter clipped through the arena wall** and read as a car stuck in the
   striped skirt. It now hangs clear of the coping at `r + 1.12`, sinks to y −0.34,
   and the model pitches nose-down 0.42 rad with a shiver — it reads as "hanging
   over the sea" from the fixed camera. A red ring pulses on the lip under it.
6. **The whole AI flock poured into the centre star at the whistle.** Every idle
   AI aimed at `0.6 ×` its own position, so all four slid into the middle and sat
   in a traffic jam. Idle AI now holds a **station on the mid ring, a quarter turn
   apart, drifting along it** — the round opens as a sumo circle with real
   manoeuvring.
7. **The score never moved.** Hit power thresholds (0.42 / 0.75 on `jn/13`) were
   tuned for the old fast car; almost nothing qualified, so a whole round scored 0
   and the "one more go" hook did not exist. Power is now `jn/9.5` with thresholds
   0.34 / 0.58 — big hits, BONKs and points actually land.
8. **Being knocked out was invisible.** The round just carried on. There is now a
   persistent **"YOU'RE OUT — watching the last car · ENTER to skip"** chip, and the
   camera commits to the surviving leader (wider lean, 20% punch-in) instead of
   hovering over an empty floor.
9. **The end panels had no numbers.** The lose panel showed no score at all; the
   win panel said "score 0 · new best!" glued into the subtitle. Both panels now
   carry a proper **score / knockouts / all-time best** row (greyed stars on a
   loss), and a second **CUP SELECT** button next to the main one, so there is
   always somewhere to go.
10. **The camera was too far out.** `CAM_FIT` 0.87 → 0.905: the toys are ~25%
    bigger and the googly eyes finally read, with the whole lip still measured
    inside the frame. FOV kick retuned for the new speed range.

Everything above re-tested clean: **no console errors** on menu / play / win / lose,
**60 fps** reported throughout, `#all`, `#play`, `#end`, `#lose` hashes still work.

## Still weak (honest list for round 6)

- **The floor is still a big empty cream disc.** The biggest remaining art problem.
  The sunburst is washed out, there are no persistent marks where the fighting has
  been, and the middle third is dead space. It wants baked scuff/impact decals that
  accumulate during a round, deeper panel contrast, and something in the middle.
- **The sea is quiet.** One flat blue with slow diagonal streaks; the crowd rafts
  barely move and never react to a KO. Needs travelling swell, a foam collar where
  the platform meets the water, and spectators that jump when someone lands.
- **The teeter is still tuned by guesswork** (1.12 out, −0.34 y, the 45% AI panic
  roll, the 5.2 hard-launch threshold). It reads much better now but nobody has
  played a full cup with a human at the wheel.
- **Score attack is still unbalanced by measurement** — 60 s, 3 lives, AI respawns
  every 1.5 s. It may be an easy farm or a wall; needs a real session and probably
  a respawn ramp.
- **The AI still has one tactic** (line up centre-side, shove outward). The idle
  stations help the opening, but personalities differ only by error and boost
  frequency, not by plan.
- **No difficulty options**, no way to jump to round 3 of a cup you are stuck on.
- **Power-ups still do not make you plan a route** — five crates + goo, all of
  them optional grabs on the way past.
- **Sound has no variety and no music bed**; the engine hum is the only continuous
  layer and nothing has been checked by ear.
- **No touch / gamepad input.**
- **Bloom is still nearly invisible**, so on the bright floor the cars read a bit
  flat at a distance.
- **The `#end`/`#lose` QA hashes fake the KO counters**, so the panels show 0
  knockouts — cosmetic in QA only, but it hides real end-panel bugs.

## Older rounds (summary)

- **Round 4** — climbable teeter lip (EDGE!/SCRAPE!/clutch save), SCORE ATTACK mode
  with lives + respawn, score/combo/KO points and bests in the brawl, camera no
  longer dives after a fall, four tellable toys, knockback scaled by floor, oil
  reworked, nearest-the-middle cue, floor contrast.
- **Round 3** — beach ball, launch pads, real ballistic Y, SHIELD/NITRO/GOO crates,
  cup 5 MAYHEM PIER, sudden death, KO tally, AI edge-braking rewrite.
- **Round 2** — full art pass: sky/sea/clouds, ink outlines, googly eyes, printed
  floor with a live danger stripe, key/fill/rim lighting, sticker HUD, pop-up
  avoidance, bloom + grade, measured `fitDistance()` camera.
- **Round 1** — camera fitted to the action; sea/crowd/toys; drift, pause, camera
  toggle, clutch save; AI targeting rewrite; cups with stars, unlocks and a save;
  KO toast, confetti, slow-mo and hit-stop.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions
  and an aggressor bonus, three AI personalities, power-ups, hazards, a shrinking
  crumbling arena with instanced debris, comic BONK pop-ups, Web Audio only.
