# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 14 — FUN AND DEPTH: the crown, the paints, the grudge book

Briefed as **fun and depth: difficulty curve, variety, goals, rewards, juice,
reasons to replay.** I shot the menu, the countdown, ten seconds of driving, the
bounty appearing, a scripted bounty KO (`#play-bkd`), score attack, the lose and
champion panels, and read every PNG as a harsh reviewer.

### The 10 problems, and what I changed

1. **NO MID-ROUND GOAL.** A round was "survive until the AI errs" — nothing to
   chase. Added the **BOUNTY**: a golden crown drops on whichever rival has the
   most knockouts+wins, a gold sticker chip says "👑 BOUNTY BRUISER · KO FOR
   +250", the crowned car gets a bobbing painted crown sprite plus a gold floor
   pulse every 1.15 s. KO the crown for +250×combo, confetti, cheer, flash; the
   crown hops to a new head after 18 s or when its owner splashes ("the crown
   moved on"). Works in brawl AND score attack, reset every round/sudden death.
2. **THE BOUNTY BONUS NEVER FIRED (bug found by shooting the QA hook).** The
   first implementation dropped the crown the instant its car *started* falling,
   so by the time the KO settled `victim === bounty` was false — the player got
   the normal 150 and no bonus. Verified via `#play-bkd` (score went 150 → 400
   after the fix). A falling car keeps its crown until the KO is settled.
3. **NO REASON TO REPLAY A WON CUP.** Added **5 unlockable paints** on the
   trophy shelf: tomato (0★), grape (3★), bubblegum (6★), turquoise (10★),
   midnight (15★). A swatch row on the menu rebuilds your actual toy car
   (materials, HUD card, roster face) and the choice is saved. Locked swatches
   show a 🔒N★ badge and refuse with a toast. `#all` unlocks them.
4. **KOs WERE ALL WORTH THE SAME.** Added two situational bonuses with their
   own green pop-ups: **BOOST KO +75** (you killed while boosting) and
   **REVENGE +75** (you killed the toy that KO'd you earlier this match; the
   grudge is remembered per-car and cleared each round).
5. **NO CAREER STATS.** The menu line is now "trophy shelf: X/18 ★ · best N ·
   M KOs thrown" — a lifetime KO counter (saved) and all-time best, so there is
   a number growing even between cups.
6. **THE MENU HAD NO "MY CAR" IDENTITY.** The skin row gave it one; the player
   face in the roster and HUD card now follows the paint.
7. **THE END PANEL LEAKED THE SKIN ROW** (my first fix only patched one of the
   two showEndScreen branches). Found by shooting `#lose`; both branches now
   hide the swatches.
8. **THE CROWN COULD HIDE UNDER THE ROSTER CARDS.** Accepted as-is for now —
   the chip + floor pulse keep the target findable; a "crown chevron" is the
   obvious next fix (see weak list).
9. **QA ROUNDS DIED FOR THE WRONG REASONS.** An idle test player gets shoved off
   within ~12 s, which made two early bounty tests read as bugs. Added the
   `#bkd` hash (keeps splashing the crowned toy and pins the idle player to the
   middle) so the reward path can be shot deterministically. Kept.
10. **LEFTOVER DEBUG NOISE.** Added a `#fitdbg` hash probe that prints the
    projected NDC of the arena lip (this is how I proved the "cropped arena" I
    thought I saw in two shots was actually the curb skirt — the rim fits at
    0.93 of the half-width, the vertical 1.04 overshoot is the intended bias).
    All other debug logging was removed before shipping.

### Verified (zero console errors, ~60 fps headless)

Menu with the paint row, skin click → purple toy in the parade and HUD, the
countdown, first seconds of driving with boost, the bounty appearing (chip +
crown + floor pulse), the scripted bounty KO (+400, "BOUNTY DOWN!"), the crown
moving on when an AI gets it, score attack with the bounty live, driving +
collisions, the lose panel (no leaked swatches) and the champion panel.

### Still weak (honest list for round 15)

- **The crown can sit behind the top roster cards** when the bountied toy is on
  the far lip. Needs a screen-edge chevron or a clamped on-screen crown.
- **The AI does not know about the crown.** A bully should maybe HUNT the
  bounty harder (and the coward should flee it) so the mechanic touches the
  fight, not just the scoreboard.
- **No music bed** — everything is SFX. A light 8-bar toy-band loop with an
  M-mute would carry the whole mood.
- **The combo chip reads "x2" after a single KO** (it shows the NEXT
  multiplier, which looks like a bug to a new player). Should show the active
  streak, not the projected one.
- **Skins only recolour.** A silhouette change per paint (different hat/fin)
  would make them feel earned rather than repainted.
- **Difficulty options still missing**; cups 1–2 may still be too soft for
  returning players (no hard mode, no time trials).
- The floor print is bold but the outer band is busy (round 12 note, unfixed).
- Teetering on the FAR lip is still partly occluded by the platform.
- No touch/gamepad support.

### Older rounds (summary)

- **Round 12** — art direction: rebuilt floor print (ivory/mango/coral wedges,
  real danger band), camera hang margin R+1.55, soft-lobed dust puffs, smaller
  sparks, bloom/grade contrast, sea depth ramp, printed YOU ring, readable HUD.
- **Round 11** — box-fit camera, player-weighted focus, off-screen chevrons,
  3·2·1·GO! countdown, climb-back bar, candy barber-pole batter, menu parade.
- **Round 10** — camera fit-solver honesty, toy parcels, warm planks, oil slick,
  gold/slate end panels.
- **Round 9** — box-fitting camera rewrite, AI safety ring, teeter window 1.95 s,
  aggression ramp, spectate floor, QA hooks.
- **Round 8** — fifth toy (MOJO + herder brain), gust fans, weak planks, SLAM
  crate, cup 6 GALE DOCK, hazard chips.
- **Round 7** — art direction: two-value cars, printed playmat, decals, deeper
  sea, key/rim lighting, bloom, sticker HUD.
- **Round 6** — camera fit-everything solver, cars 12 % bigger, teeter window +
  slow-mo, speed streaks.
- **Round 5** — speed retune, YOU pennant, danger vignette, AI idle stations,
  real KO scoring, spectate camera.
- **Round 4** — climbable teeter lip, SCORE ATTACK mode with lives, combo/KO points.
- **Round 3** — beach ball, launch pads, ballistic Y, SHIELD/NITRO/GOO crates,
  cup 5 MAYHEM PIER, sudden death, KO tally.
- **Round 2** — sky/sea/clouds, ink outlines, googly eyes, printed floor, sticker
  HUD, bloom + grade.
- **Round 1** — camera fitted to the action, sea/crowd/toys, drift, pause, cups
  with stars, unlocks and a save.
- **Original build** — arcade car physics, three AI personalities, power-ups,
  hazards, crumbling arena, BONK pop-ups, Web Audio only.
