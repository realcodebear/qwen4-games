# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 18 — NEW CONTENT: HOT POTATO, SURF SURGE, a 7th cup

Briefed as: **add real content — new levels, obstacles, mechanics — everything
old must keep working.** I shot the menu, ten seconds of driving, the bomb on my
own car and a rival's, a surf crossing the plate, the end-game island, cup 7
round 5, the win panel and `#all`, and read every PNG.

### The 10 worst problems I saw going in

1. **The game had no new ideas since round 8.** Six cups, seven hazard chips and
   one power-up table, all of them *places to stand*. Nothing moved, nothing
   chased you, nothing had a timer on it. The core loop was "shove, wait for the
   AI to slip" for six hours.
2. **No mid-round goal other than the crown.** The bounty is a passive "KO this
   guy"; there was no moment where the player had to make a decision under
   pressure.
3. **The plate is static for the whole round.** Every hazard is a fixed obstacle
   you learn to walk around; after 20 seconds the floor is solved.
4. **A seventh cup did not fit on the menu.** Adding one row pushed START off the
   bottom of a 720 px window (I hit this while building — see below).
5. **The end-game island is smaller than the cars.** `SINK_MIN = 3.4` with
   1.34-radius toys means three cars cannot fit side by side; the camera zooms
   into a scribble and the "nearest the middle" phase is unreadable.
6. **The bomb/surf needed a way to be photographed** — there was no QA hook, so
   any new system would have been unverifiable.
7. **The role legend chips wrapped to two lines** and the sheet was already at
   its height limit, so any content addition broke the menu.
8. **The how-to-play line said nothing about the new rules** — a new mechanic no
   player will ever see is not content.
9. **The surf needed to be readable at a 0.80 rad pitch** — a flat translucent
   rectangle sliding across a round plate reads as a sheet of glass with two
   hard cut edges (I built it that way first and shot it).
10. **The bomb marker was car-sized and lived in the floating group**, so the
    target ring moved with the bobbing bomb and the whole thing was 20 px tall
    at gameplay zoom — invisible.

### What I changed (the content)

1. **HOT POTATO — a whole new mechanic.** A toy bomb lands on one car every
   so often with a 5 s fuse. Ram a rival and it hops onto them (a real bump
   above 0.20 power hands it over, with a 0.7 s anti-ping-pong cooldown);
   hold it too long and it **detonates**: a double shockwave ring, 66 sparks,
   16 stars, 30 rubber shrapnel + 22 smoke puffs, a floor splat decal, hit-stop
   0.13 s, shake 0.85, a new `sfxBoom()` (low sine sweep + filtered noise
   crack), and a radial impulse (`10 + 24f`, scaled by inverse mass) that
   launches the carrier straight up. Passing it pays **+150**. Every fuse tick
   is audible and the beeps double in rate under a second.
   - It ships in **5 of the 6 old cups** (HARBOUR from round 2, STORM BAY /
     TOYBOX PRO / MAYHEM PIER from round 2, GALE DOCK and sudden death from
     round 1) and in **every round of the new cup**. PLAYSET stays clean so the
     tutorial cup is still a tutorial.
2. **SURF SURGE — the first hazard that MOVES.** A wall of foam rolls clean
   across the plate every 9–15 s: 2.0 s warning with the crest parked on the
   lip and a pulsing chip, then it crosses at 8.2 u/s and shoves anything in a
   ±2.1 band by ~17 u/s² along its travel direction, with spray off the crest
   and droplets off every car it hits. Because it is a *timing* decision rather
   than a *place* to avoid, it changes how the middle of the plate is played.
   - Ships from round 2 in STORM BAY / MAYHEM PIER, round 1 in GALE DOCK, and
     from round 3 in TOYBOX PRO.
3. **A 7th cup: TSUNAMI TOYBOX** — 5 toys, hz `[3,4,5,6,6]`, surf **and** bomb
   from the whistle, ai 1.46. Trophy shelf is now /21 and reads dynamically.
4. **AI learned both new rules.** A car holding the bomb now hunts the rival
   nearest the middle and boosts to close (`c.wantBoost`, consumed by the
   existing boost gate); every AI slides sideways out of the surf corridor and
   boosts out when the crest is under 4.5 units.
5. **Two new HUD stickers** in the left column: a hot-red 💣 chip (who holds it
   and what to do) and a pulsing aqua 🌊 chip while a wave is coming.

### What I changed (the fixes)

6. **The menu fits again.** Short one-line role chips ("plays safe", not
   "hides, then shoves"), the redundant "PICK A CUP" label gone, 2–3 px taken
   off the title, keycaps, cup cards, roster, skins and button. START is fully
   on screen with seven cups.
7. **The how-to line now teaches the new rules**: "💣 holding the bomb? ram a
   rival to pass it · 🌊 surf shoves you — move sideways".
8. **The end-game island is playable**: `SINK_MIN` is now `3.15 + 0.42·nCars`
   (4.8 for four toys, 5.3 for five) instead of a flat 3.4, and sudden death
   follows the same rule.
9. **The bomb reads at gameplay zoom**: model 1.85×, bobbing above the driver,
   and the target ring + additive floor glow are now separate scene objects
   pinned to the car's XZ, so they stay on the floor while the bomb bobs. The
   ring goes red → amber as the fuse burns and pulses faster.
10. **The surf reads as surf, not glass**: the foam texture is faded to nothing
    at both ends (destination-in gradient), the plane is only as wide as the
    plate + 5 and is re-scaled every frame, and it is 4.4 tall so it stands up
    over the cars. Warning crest now parks *on* the lip so you can see the
    entry point, and throws spray when it launches.
11. **QA hooks + hashes** so every one of these can be photographed:
    `#pot`, `#surf`, `#tiny`, and `__game.pot(t) / .boom() / .surf()`.

### Verified

Zero console errors on every run: the menu with seven cups, ten seconds of
driving with boost on PLAYSET, the bomb on my own car and in Bruiser's hands
with a natural pass (+150 PASSED!), a surf crossing the middle and knocking
Wobbles into the sea, cup 7 round 5 with five toys, the shrinking island, the
champion panel and `#all`.

### Still weak (honest list for round 19)

- **The surf is still hard to read as a moving threat.** The wall is visible
  but at a glance it looks like weather; there is no arrow on the floor showing
  the travel direction, and the chip is small and far from the action. It needs
  a painted lane on the plate during the warning and a much louder tell.
- **The bomb only transfers on a *solid* bump** (power > 0.20). Gentle nudges
  do not pass it, which feels unfair — a player who is scraping along the lip
  with it can be unable to get rid of it. It should also pass on any contact
  above a much lower threshold, and on a boost ram always.
- **Nothing tells you where the bomb is if the carrier is off-screen.** The
  crown has a clamped pin; the bomb has none.
- **The AI is still too good in the last round of the mean cups**: on cup 7
  round 5 the field knocked out three of four rivals before I had a second
  go. No difficulty options exist at all.
- **The whole field still piles into one quadrant** and leaves the near half of
  the plate empty; the camera then leans into the pile-up and the fight is at
  the top of the frame under the roster cards.
- **The spectate camera after you are out is still too close** on the last car
  (round 16 note, unfixed) and two bottom chips can stack.
- **No music bed** (round 14 note, still unfixed) — everything is SFX.
- **No touch / gamepad support.** Skins only recolour; no silhouette change.
- The `#atk` (score attack) path was not re-shot this round; the bomb and surf
  are both explicitly disabled in that mode but I have not looked at it.

### Older rounds (summary)

- **Round 17/16** — floor repaint, GO! colour, hazard trim; hit ramp retune
  (bonks are loud again), star-burst VFX, countdown rebuilt, pitch 0.80, safe
  rect, HUD shrunk.
- **Round 15/14** — safe-rect camera framing, fit-the-fight box, SPLASH! stamps,
  crown pin; the BOUNTY, 5 paints, BOOST-KO / REVENGE bonuses, `#bkd` hook.
- **Round 12/11** — floor print + dust/bloom/grade art direction; box-fit
  camera, off-screen chevrons, 3·2·1·GO!, climb-back bar, candy batter.
- **Round 10/9** — fit-solver honesty, toy parcels, oil slick, panels; box-fit
  camera rewrite, AI safety ring, teeter window, aggression ramp.
- **Round 8/7** — fifth toy (MOJO + herder), gust fans, weak planks, SLAM crate,
  cup 6; two-value cars, printed playmat, decals, ink.
- **Round 6/5** — fit-everything camera solver, bigger cars, teeter + slow-mo;
  speed retune, YOU pennant, danger vignette, idle stations, KO scoring.
- **Round 4/3** — climbable teeter lip, SCORE ATTACK, combo/KO points; beach ball, launch pads, ballistic Y, SHIELD/NITRO/GOO, sudden death.
- **Round 2/1 + original** — sky/sea/clouds, ink, googly eyes, sticker HUD;
  camera fitted to the action, drift, pause, cups + stars; arcade physics, AI
  personalities, power-ups, hazards, crumbling arena, BONK pop-ups, Web Audio.
