# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(~3500 lines, three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 4 — the lip became a fight, and the game got a second mode (this round)

Round 3 fixed the AI suicides and added toys. Round 4 was briefed as **fun and depth**:
difficulty curve, variety, goals, rewards, juice, reasons to replay. The two biggest
changes are (1) the crumbling lip is now climbable and (2) there is a whole second game
mode with a high score to chase.

**What changed**

1. **TEETER on the lip.** Driving over the edge is no longer an instant loss. The car
   hangs out over the sea for 0.85 s wobbling with an "EDGE!"/"WHOAH!" pop, a spark burst
   and a honk; hold a drive key (or let the AI steer home) and you **SCRAPE!** back on
   with a green ring, sparks and a boing. A hard launch (outward speed > 5.2) cannot be
   climbed back onto, and an AI only fights for it 55% of the time — so the lip is a
   struggle, not a coin flip, and near-edge moments are the most exciting part of a round
   instead of an anticlimax.
2. **SCORE ATTACK mode** — a second game on the same toys: one fixed floor, 60 seconds,
   three lives, knocked-out cars respawn after 1.5 s. Timer + lives + KO count in the
   round plaque, own result panel (score / knockouts / all-time best), best score per cup
   and an all-time best saved. Menu has a BRAWL / SCORE ATTACK toggle that rewrites the
   how-to line and the start button.
3. **Score, combos and rewards in the brawl too.** Big hits pay points, a KO pays
   150 × combo (chain within 4.5 s, up to x4, with a combo chip + hit-stop + flash at x3),
   a round won pays +300. The round plaque now carries a live SCORE line with the saved
   best, cup cards show `best N`, and the win panel quotes score + best. This is the
   "one more go" hook that was completely missing.
4. **The camera no longer dives after a falling car.** `camFollow` used to push the look
   target down to y −3.5, which threw the whole arena off the top of the frame and left
   you staring at the side of the platform for two seconds. It is now a small pan plus a
   10% punch-in.
5. **Camera framing.** `CAM_FIT` 0.98 → 0.87: the arena used to touch (and crop) the
   bottom of the frame with the HUD boxes on top of it. The whole ring plus margin now
   fits at every cup radius.
6. **The four toys are tellable apart.** BRUISER gets a ring of steel studs and an angry
   brow, WOBBLES a soap-bubble canopy and a white flag on the antenna, ZIGGY twin rocket
   tubes with glowing flames. `buildCar(hex, role)`.
7. **Knockback scales with the floor** (`kick × clamp(R/10.5, 0.58, 1.02)`), so a small
   late-round island stops being a one-hit KO generator.
8. **Oil slick reads as oil now** — milky petrol-grey puddle with rainbow sheen bands,
   white specular streaks, transparent, and a fatter yellow hazard rim. It was a black
   hole in the floor.
9. **Nearest-the-middle has a cue.** Every second of the 6 s countdown it toasts who is
   closest and pulses a ring under that car; beeps on the last three seconds.
10. **Floor contrast + clutter.** Sunburst panels are deeper cream/peach, guide rings are
    stronger. Sudden death dropped the ball + pads (bar/posts/oil only) — everything on a
    5-unit island was noise, not difficulty. Round plaque resets its sub-line between
    modes (sudden death used to leave "one ko wins it" on the next match).

**The 10 worst things I saw, and what I did** — 1 camera dives after a fall (4),
2 arena cropped at the bottom / HUD over the play area (5), 3 no numbers, no goal, no
reward (2,3), 4 one hit at the lip = instant loss, no drama (1), 5 all four cars look
identical (6), 6 oil = black hole (8), 7 knockback unchanged on tiny floors (7),
8 only one mode / no reason to replay (2,3), 9 centre-win rule invisible (9),
10 sudden death is chaos (9).

## Still weak (honest list for round 5)

- **The teeter is not tuned by play.** 0.85 s, 5.2 m/s hard-launch threshold and the
  AI's 45% panic roll are all guesses. It needs a session with a human driving to see
  whether the lip is now too safe (you may never lose a round you deserve to lose).
- **Score attack is untested for balance**: 60 s, 3 lives, one 10.2 floor with bar +
  posts + oil. The AI respawn every 1.5 s may make it a farm (easy 20 KO runs) or a
  wall. Needs a real play session and probably a respawn ramp.
- **No difficulty options / no way to pick rounds.** Best of 5 is fixed; no easy/normal.
- **Spectating after you are out is still passive** (floor sinks, ENTER fast-forwards).
  A "watch the leader" highlight or a quick-skip button would help.
- **Sound is still untested by ear** and there is no music; the engine hum is the only
  continuous layer. No honk variety, no crowd bed.
- **No touch / gamepad input**, no rebinding.
- **Power-ups are still mostly noise**: five good crates + goo, but nothing makes you
  plan a route for one. No crate that changes the arena.
- **The AI still has one idea** (line up centre-side, shove outward) for all three
  personalities; the differences are error and boost frequency, not tactics.
- **Bloom is nearly invisible** and shadows are short, so on the bright floor the cars
  read as flat blobs from a distance.
- **Pop-ups can still stack** into two or three overlapping words in a pile-up; the
  avoidance nudges but does not always separate them.
- **The sea is quiet** past the crowd rings (carried over from round 2).

## Older rounds (summary)

- **Round 3** — beach ball, launch pads, real ballistic Y, SHIELD/NITRO/GOO crates,
  cup 5 MAYHEM PIER, sudden death, nearest-the-middle rule, KO tally, AI edge-braking
  rewrite (the round used to end at t=3 s because BRUISER drove into the sea).
- **Round 2** — full art pass: sky/sea/clouds, cream-ringed toy cars with ink outlines
  and googly eyes, printed floor with a live danger stripe, key/fill/rim lighting,
  sticker HUD, pop-up avoidance, bloom + grade, measured `fitDistance()` camera.
- **Round 1** — camera fitted to the action; sea/crowd/toys; drift, pause, camera toggle,
  clutch save; AI targeting rewrite; four cups with stars, unlocks and a save; KO toast,
  confetti, slow-mo and hit-stop.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions and an
  aggressor bonus, three AI personalities, power-ups, hazards, a shrinking crumbling
  arena with instanced debris, comic BONK pop-ups, Web Audio only.
