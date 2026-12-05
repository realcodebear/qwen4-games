# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 9 — the camera was lying, and the rounds were 6 seconds long

Briefed as **fun and depth: difficulty curve, variety, goals, rewards, juice.** I shot
the menu, brawl round 1 (played and idle), Gale Dock round 5, score attack, the win
panel and the lose panel, and read every PNG like a harsh reviewer. I also added a
`LOG:`-style probe (scratch/pb.mjs) plus `eval:` runs of `window.__st` so I could
*measure* the game instead of guessing.

### The 10 worst problems I could see, and what I did

1. **THE CAMERA WAS THE WHOLE PROBLEM AND NOBODY HAD FOUND IT.** The "fit-everything"
   solver demanded that *every point of the lip ring* stay on screen. A 3/4 view turns
   the disc into a very tall ellipse in NDC, so the **near** lip always bound: the
   solver ran the camera out to ~3.2 x the arena radius, the toys were 50 px tall in a
   720 px window and half the frame was empty sea. Measured: `cam = [0, 20.9, 26]` with
   `r = 10.4`. **Rewrote it as a box-fitting camera** (`frameSolve`): measure the
   projected *bounding box* of the points that matter, scale the distance so the box
   fills the frame, and slide the pivot along the camera's own right/up axes so the box
   is centred. Six passes, a small downward bias so the top HUD never sits on a car.
   Arena now fills ~90% of the width instead of 46%. This is the single biggest change
   in the game's life.
2. **The framing changed every frame**, because the solver re-fitted a radius that
   depended on where the cars happened to be. The new solver centres a box and the
   pivot is clamped to ±0.30 R, so the shot is calm and consistent now.
3. **A round lasted six seconds and the player lost it without touching a key.**
   Logged `window.__st.alive` once a second on PLAYSET round 1: 4 → 3 at 5 s, → 2 at
   7 s, → 0 at 9 s. The AIs cruised to 0.85 R, got nudged, and sailed over the lip.
   Fixed in three places: the AI safety ring is now 3.0 units wide instead of 1.7 with
   a much bigger bubble when already heading outward, the pull-in blends hard from 2.8
   units out instead of 1.4, and braking starts at R−4.6 instead of R−3.4.
4. **Going over the lip was a death sentence.** `TEETER_T` was 1.15 s and 45% of AI
   teeters were flagged unrecoverable. Now 1.95 s, hard-launch threshold 7.6 instead of
   5.2, and only 24% of AI teeters are hopeless — every near-edge moment is a struggle
   you can win, which is the whole point of the mechanic.
5. **The AI went maniacal before the player had found the arrow keys.** The aggression
   ramp started at 4.5 s and the "nobody is falling, get impatient" rush started at 7 s
   of quiet. Now 7.5 s and 14 s. Round 1 is a warm-up again; the mean floors are still
   mean because they scale off `CUPS[].ai`.
6. **The gust fans were a death trap.** The blow force was 30 units/s² and on Gale Dock
   round 5 the player was in the sea inside 6 s every time, before they could react to
   the charge tell. Cut to 17 — the fans are now a hazard you can read and drive out of.
7. **Spectating punched through the windscreen.** With one car left on a half-sunk
   floor the fit box was one toy, so the camera ended up 6 units away looking at a car
   the size of a building. Added a floor: the fit ring is never smaller than a 7-unit
   disc and the distance never drops below 13.5.
8. **The menu framed the arena into the wrong half of the screen** once the solver
   changed: the disc hung off the right edge. Menu goals are now 0.58 x 0.86 so the
   whole platform sits in the space right of the sheet.
9. **No QA hook for the camera.** There was no way to see what distance the solver had
   actually chosen, which is why problem 1 survived eight rounds. Added
   `window.__st.dbgD` (turns on a per-frame distance log) — use it before you tune the
   camera again.
10. **`shot.mjs` cannot pass a URL hash**, so every "test round 5" run was silently
    testing round 1. Not a game bug, but it means the notes from earlier rounds about
    Gale Dock were probably never looking at Gale Dock. `node shot.mjs "games/bumper/index.html#all-cup6-round5"` (quoted) works.

Re-tested clean: **zero console errors, 60 fps** on the menu, brawl round 1 (idle and
driving), Gale Dock round 5 through to the round-end, score attack, the win panel and
the lose panel.

### Still weak (honest list for round 10)

- **I fixed the camera and the pace but NOT the fun curve on paper.** Round lengths are
  better (20-40 s observed) but nobody has played a whole 5-round cup start to finish
  with the new numbers. The AI edge margin may now be *too* safe: the AIs hang around
  0.6 R and the middle of the floor is a slow shove-fest. Measure round length per cup
  before tuning further.
- **The round-5 Gale Dock floor is still a junk drawer** — bar + 2 posts + ball + oil +
  2 fans + 2 planks on a 7.8 disc. It reads better now that the camera is closer, but
  old hazards should be switched OFF as the new ones arrive.
- **The weak planks are still grey.** They read as a concrete patch or a stain, not
  wood, and the "cracking" tell is still only a wobble and a yellow rim. Needs warm wood
  + grain + a growing crack pattern + a countdown ring.
- **The fan wind streaks are still pale grey smears** over a saturated blue sea, and the
  fans themselves still read as striped lollipops on stalks rather than windmills.
- **Power-up crates are still plain white boxes with a letter** (round 7 complaint,
  untouched). They are the least polished thing in the game now.
- **No music bed, no difficulty options, no touch/gamepad.** Score gained still has no
  floating "+50 KO" number and the combo chip does not pulse.
- **The win/lose panel has no celebration behind it** — no confetti, no camera punch,
  the arena is barely in shot. It is a grey rectangle over a grey rectangle.
- **The camera has a permanent downward bias of −0.05** which leaves a little dead sea
  at the bottom of the frame. It is deliberate (clears the top HUD) but it could be
  better: bias against the HUD height instead of a constant.
- **Menu attract mode still piles the four toys into one clump** at the start of the
  shot; the idle stations only kick in once a target is chosen.
- **No new mode.** Score attack and brawl are the only two; nothing uses the new hazards
  as the *goal* (a shrinking safe zone, a king-of-the-hill ring, a delivery round).

## Older rounds (summary)

- **Round 8** — fifth toy (MOJO + herder brain), gust fans, weak planks, the SLAM crate,
  cup 6 GALE DOCK, compacted menu, hazard chips moved to a column, QA pop-ups gated.
- **Round 7** — art direction pass: two-value toy cars, printed playmat, rebuilt battle
  decals and lip, deeper sea with foam rings, key/rim lighting, bloom threshold fixed,
  keycap HUD, menu dead keys fixed.
- **Round 6** — camera fit-everything solver, cars 12% bigger, cups ~10% smaller, slower
  top speed, 1.15 s teeter window + slow-mo dip, battle decal layer, speed streaks.
- **Round 5** — speed/steering retune, "YOU" pennant, danger vignette, AI idle stations,
  real KO scoring, "you're out" chip + spectate camera.
- **Round 4** — climbable teeter lip (EDGE!/SCRAPE!/clutch save), SCORE ATTACK mode with
  lives + respawn, score/combo/KO points and bests, four tellable toys.
- **Round 3** — beach ball, launch pads, ballistic Y, SHIELD/NITRO/GOO crates, cup 5
  MAYHEM PIER, sudden death, KO tally, AI edge-braking rewrite.
- **Round 2** — sky/sea/clouds, ink outlines, googly eyes, printed floor with a live
  danger stripe, lighting, sticker HUD, pop-up avoidance, bloom + grade.
- **Round 1** — camera fitted to the action, sea/crowd/toys, drift, pause, camera toggle,
  clutch save, AI targeting rewrite, cups with stars, unlocks and a save.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions and an
  aggressor bonus, three AI personalities, power-ups, hazards, a crumbling arena with
  instanced debris, comic BONK pop-ups, Web Audio only.
