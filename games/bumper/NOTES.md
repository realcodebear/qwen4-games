# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 21 — BUGS, CONTROLS, CAMERA, GAME FEEL (the first 10 seconds)

Briefed as: **it must feel responsive and satisfying in the first 10 seconds;
fix anything janky.** I shot the menu, ten separate opening runs, cup 2 round 2
with the bomb, cup 4 round 3 with the whole hazard set, the surf, `#all` and the
lose panel, and read every PNG.

### The 10 worst problems I saw going in

1. **The camera cropped your own car off the bottom of the frame exactly when
   you went over the lip.** The fit ring was `R*1.02` but a car can legally
   hang at `R+1.12` with a body 1.34 wide, so the solver fitted the mat and
   threw the teetering toy off screen. The single worst moment to lose sight of
   yourself, and it happened in most rounds.
2. **The fit solver never converged.** 10 iteration passes with the box changing
   fast (start of round, a car hitting the lip) ran out mid-convergence and left
   the plate at ~68% of the frame with a dead band of sea under it.
3. **The camera lagged the fight by ~80 ms.** Position smoothed at 12.5/s, look
   target at 18/s, while the fit was solved for the *current* frame.
4. **You spawned 3.5 units from the lip (0.66 R) and top speed is 8 u/s**, so
   half a second of throttle from disaster. Almost every round opened with the
   player already fighting the edge instead of playing.
5. **The whistle was dead air.** Four toys coasting at a standstill for two
   seconds while the player hunted for a rival. The first thing you saw was an
   empty floor and the first thing you *did* was nothing.
6. **The hot potato bomb sat on the driver's head.** At 1.85 scale it covered
   the googly eyes of the one car you must be able to read, and read as a black
   hole in a candy-coloured toy set.
7. **Pop-ups landed on top of the cars.** The 1.7×-size sideways throw was ~40 px,
   i.e. still dead centre on the toy and its bonk. "BONK!" and "WHACK!" sat on
   the two cars doing the bonking.
8. **The bottom 90 px was a three-message pile-up**: the red climb-back bar, a
   toast and a banner, so "HOLD A DRIVE KEY — CLIMB BACK" was the line you
   could not read. "NOBODY IS FALLING — GO SHOVE SOMEONE" also fired directly
   underneath it, which is both wrong and confusing.
9. **Surf told you the same thing three times** (chip + painted lane + toast),
   and the toast was the copy that landed on the climb-back bar.
10. **The safe rect reserved 68 px of empty sea all the time**, shrinking the
    plate ~8% for a message that is usually not on screen.

### What I changed

1. **CAMERA — the fit is honest and it converges.** 22 solver passes instead of
   10. The fit ring is `R*1.035` while everybody is on the mat and opens to
   `R+2.3` (plus a lean of zero) the instant any car is teetering or falling
   near the lip, so a hanging toy is always in shot; the per-car points still
   cover the body.
2. **ZOOM OUT INSTANTLY, ZOOM IN GENTLY.** A new `camD` snaps upward the frame
   the fit demands more room and eases back at 5.5/s afterwards. The push-back
   is now free; the return is a calm zoom-in. This alone kills the crop.
3. **Camera catch-up 12.5/s → 22/s** (look target already fast). The plate is
   where the solver said it would be.
4. **Safe rect bottom margin is earned by the message** (`edgeWarnOn || toastOn`),
   and the fit padding went 26/14 → 12/8. Combined with (1)-(3) the plate is
   ~25% bigger on screen than it was and the toys read at a glance.
5. **THE CHARGE.** At GO! every car is flung at the middle (5.4 u/s impulse,
   0.5 s of boost, a dust puff and a ring pulse each, whoosh SFX). Contact
   inside a second, a bonk inside two, score moving inside three.
6. **Spawn ring 0.66 R → 0.50 R.** Real runway to read the floor before the lip
   is a thing.
7. **OPENING PROTECTION — first 2.4 s of a round nobody can be lost**: no
   `teeterHard`, and every AI scores the player −5 so nobody hunts you. The
   scrum at the lip is now a scrum, not an execution.
8. **THE BOMB READS.** Scale 1.85 → 1.25, height 3.1 → 3.75, and it is offset
   away from the camera so the carrier's face stays visible; the pulsing floor
   ring and glow under the carrier do the "this one has it" job.
9. **POP-UPS OFF THE CARS.** Sideways throw 1.7× → 3.1× size and the word is
   dropped 0.9× size below the impact, so the bonk and the car are both readable.
10. **ONE MESSAGE AT THE BOTTOM.** `toast()` now holds any message raised while
    the climb-back bar is up and plays it once you are back on the mat;
    "nobody is falling" no longer fires while the edge bar is up or you are out;
    the redundant surf toast is gone (the chip and the painted lane say it).

### Verified

Zero console errors on every run: the menu and `#all` (seven cups, the difficulty
picker), ten opening runs on PLAYSET round 1, STORM BAY round 2 with the bomb,
MAYHEM PIER round 3 with the full hazard set, the surf warning, the teeter
push-back and the lose panel.

### Still weak (honest list for round 22)

- **The player still ends up at the lip a lot.** The opening is fixed but by
  second 8-10 a passive player is usually hugging the rim with the bully next
  to them. There is no *lip assist* at all: no rail, no outward-damping when you
  are slow and near the edge. That is the biggest remaining feel gap and the
  most likely next win (a gentle inward pull that only applies below a speed
  threshold, so a real shove still kills).
- **The plate is cropped through the bottom skirt.** The mat is always fully in
  frame but the platform wall runs off the bottom edge. Harmless, but it makes
  the arena read as "bigger than the screen" instead of "a floating island".
- **Composition is still solver-led, not art-directed.** When the fight sits in
  one quadrant the plate slides off-centre and half the frame is empty sea. A
  bias that keeps the plate's *centre* near the frame centre and only leans the
  toys would look better.
- **The clouds read as white smears** across the sea in the corners, especially
  during the surf. They need a softer, rounder, further-below treatment.
- **Hazard hierarchy is still flat.** Bar, posts, pads, ball, oil, fans and
  planks all sit at the same visual weight; nothing tells you what is about to
  hurt you in the next second except the spinning bar.
- **The AI still deletes each other** in an unattended run (round 19's note,
  still true) and there is still no comeback once you are out.
- **Round rewards are printed but not shown** — no between-round receipt card
  (round 19's note, still true).
- **The music is a loop, not a score**: no build as the floor shrinks, no duck
  under a banner (round 19's note, still true).
- **No touch / gamepad support.** Skins still only recolour.

### Older rounds (summary)

- **Round 19** — difficulty settings (easy/normal/hard + a 🔥 hard badge),
  opening grace, camera honesty, surf lane paint, hazard legend card, procedural
  music bed, itemised round rewards, hot potato passes on any contact, pop/banner
  clamps, a bomb pin.
- **Round 18** — HOT POTATO (bomb, pass-by-ram, detonation), SURF SURGE (the
  first moving hazard), cup 7 TSUNAMI TOYBOX, menu refit, island size, bomb reads.
- **Round 17/16** — floor repaint, GO! colour, hazard trim; hit ramp retune,
  star-burst VFX, countdown rebuilt, pitch 0.80, safe rect, HUD shrunk.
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
- **Round 4/3** — climbable teeter lip, SCORE ATTACK, combo/KO points; beach
  ball, launch pads, ballistic Y, SHIELD/NITRO/GOO, sudden death.
- **Round 2/1 + original** — sky/sea/clouds, ink, googly eyes, sticker HUD;
  camera fitted to the action, drift, pause, cups + stars; arcade physics, AI
  personalities, power-ups, hazards, crumbling arena, BONK pop-ups, Web Audio.
