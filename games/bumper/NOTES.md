# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 19 — FUN & DEPTH: difficulty, rewards, a real tell, a music bed

Briefed as: **fun and depth — difficulty curve, variety, goals, rewards, juice,
reasons to replay.** I shot the menu, ten seconds of driving, cup 5 round 4, the
surf warning, score attack, the champion panel and `#all`, and read every PNG.

### The 10 worst problems I saw going in

1. **No difficulty setting at all.** TSUNAMI TOYBOX at `ai 1.46` with five toys is
   genuinely brutal and there was no knob. A new player had one setting for both
   "too easy" and "impossible".
2. **The player had no agency in the first seconds.** Every round opened with the
   toys converging on you, so on the mean cups a round could be lost before you
   found the arrow keys — and on easy the toys still ganked you at the lip while
   you were trying to climb back, which is the single most unfair moment in the
   game.
3. **The wide camera cropped the arena out of frame.** It multiplied the *solved*
   distance by 0.93–0.95 to "lean in" on a falling or spectated car, but the fit
   solver already fits the box exactly, so the punch-in cut the plate off the top
   of the screen. Unfixed since round 16.
4. **The surf was still unreadable.** A wave crosses the plate and the only tell
   is a small chip far from the action. Nothing on the floor said *where* or
   *which way*. Round 18's note, still true.
5. **Seven loose white stickers down the right edge** read as debug text, not
   design, and sat right under the trophy shelf.
6. **No music.** Nineteen rounds of pure SFX: the game is silent the whole time
   you are actually driving. Round 14's note, still true.
7. **The hot potato only passed on a *solid* bump** (power > 0.20), so a toy
   scraping along the lip with a live bomb could be physically unable to get rid
   of it. Round 18's note, still true.
8. **Winning a round was a flat +300.** No receipt, no reason to go for the KO,
   no reason to keep your wheels on the floor. The five-round grind had no
   texture, so there was nothing to chase inside a cup.
9. **Pop-ups and banners landed on the HUD.** A "KO!" over the far lip floated up
   into the round-win cards, and a two-line banner ("NEAREST THE MIDDLE WINS!")
   covered the whole top bar.
10. **The bomb had no off-screen pin** (the crown does), so losing sight of the
    carrier meant losing the round.

### What I changed

1. **DIFFICULTY — three settings, saved, on the menu.** 🧸 EASY / 🏁 NORMAL /
   🔥 HARD sit on the trophy-shelf line (so they cost the sheet **zero** extra
   height — it was already at 97 vh with seven cups). Each one scales four things
   independently: `aiMul` (toy skill), `aggro` (how hungrily they pick on *you*),
   `pImp` (how hard they shove *you* — your own shoves are never weakened, so
   easy feels fair without feeling dead) and your boost recharge (1.5× / 1× /
   0.86×). Hard also runs the tune 7% faster and louder.
2. **Rewards for replaying: HARD is a badge.** Clearing a cup on hard writes
   `save.hard[i]` and the cup card grows a red 🔥hard chip next to its stars.
   That is a real reason to go back and beat a cup you have already won.
3. **AI fairness pass.** (a) OPENING GRACE — on easy/normal the player is not
   worth hunting for the first 3.6 s of a round; (b) on easy nobody targets a
   player who is already hanging over the lip (−4.5 to their score); (c) the
   shove you *receive* is scaled by `pImp`. Verified: an idle player now survives
   the opening of cup 7 round 5 instead of being flushed in four seconds.
4. **CAMERA HONESTY.** The wide camera no longer shrinks the solved distance
   (`dScale` is 1 everywhere; the falling-car punch-in now comes from the pitch
   and the pivot). The whole plate is in frame during spectate, falls and the
   end-game island.
5. **SURF LANE PAINT — the wave finally has a tell.** A printed chevron corridor
   is laid flat on the playmat for the whole warning *and* stays painted for a
   beat after the crest has passed, aligned to the travel direction, sized to the
   real ±2.1 shove band, pulsing and shoving forward along its own axis. The
   warning is also longer (2.0 → 2.7 s) because 2 s was not enough to read a lane,
   cross the arena and get out of it.
6. **HAZARD LEGEND rebuilt.** The seven stickers are now one printed "ON THE
   FLOOR" card with a blue header and small wrapped pills inside — a single tidy
   object on the right edge instead of a debug column.
7. **MUSIC BED.** A procedural toy-fair tune: oom-pah triangle bass, plucked
   square/sine arpeggio over a I–V–vi–IV change, a little melody every other bar
   and a shaker. Scheduled 350 ms ahead from a 40 ms timer so it never drifts with
   the frame rate; it sits under the SFX bus at 0.052 gain, thins to 30% on the
   menu and swells in play. `M` still mutes everything.
8. **ROUND REWARDS — a receipt.** Winning a round is no longer +300. You now get
   the round win **plus 70 per knockout you scored that round** plus a floor-work
   bonus (NOT A SCRAPE +200 if you never teetered, STEADY +90 if you teetered
   under three times), itemised in the banner and popped over your car, with a
   bigger confetti burst and a HAT-TRICK toast at 2+ KOs.
9. **HOT POTATO passes on ANY contact** (power > 0.035), and always on a boost
   ram. The "you physically cannot dump the bomb" trap is gone.
10. **HUD hygiene.** Pops now clamp to `safeRect + 78 px` so the whole upward rise
    stays clear of the cards; the banner moved to 33% and is capped at 92 vw, so
    a two-line banner can only use the empty sea. Added a 💣 **bomb pin**
    (clamped inside the safe rect, bobbing faster than the crown) so the carrier
    can never hide off-frame.

### Verified

Zero console errors on every run: the menu with the difficulty picker and seven
cups, ten seconds of driving on PLAYSET, HARBOUR round 1, TOYBOX PRO round 2 with
the surf lane painted, GALE DOCK round 4 with the island shrinking, TSUNAMI TOYBOX
round 5 with five toys and the full hazard card, score attack, the champion panel
and `#all`.

### Still weak (honest list for round 20)

- **The AI still deletes each other.** In most unattended runs two or three toys
  are in the sea inside ten seconds, so half the round is spent watching. They
  need to be *better* at staying on — a stronger predictive lip brake and a rule
  that nobody commits to a shove they cannot finish from their current speed.
- **The player is still eliminated too easily and there is no comeback.** Once
  you are out you watch. There is no "sponsor" mechanic, no way to influence the
  rest of the round, and the spectate camera still leans hard onto the last car.
- **The music is a loop, not a score.** It does not react to anything: no build
  as the floor shrinks, no duck under a banner, no separate round-win /
  sudden-death cue. It also has no bass drum, so it sits flat.
- **The lane tell is good but the wave itself is still weak.** The crest is a
  translucent sheet; at a glance it can still read as weather rather than as the
  thing that is about to hit you. It needs a lit foam lip and a shadow on the
  floor ahead of it.
- **Round rewards are printed but not *shown*.** There is no between-round card
  with the receipt on it — the banner flashes and is gone. A 2 s summary panel
  (KOs, floor work, total, cup standing) would make the loop feel earned.
- **Difficulty does not change the arena**, only the toys. Easy should probably
  also widen the floor a touch and slow the shrink.
- **No touch / gamepad support.** Skins still only recolour.
- The `#atk` path was re-shot but not deeply played this round.

### Older rounds (summary)

- **Round 18** — HOT POTATO (bomb, pass-by-ram, detonation), SURF SURGE (the first
  moving hazard), cup 7 TSUNAMI TOYBOX, menu refit, island size, bomb reads.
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
- **Round 4/3** — climbable teeter lip, SCORE ATTACK, combo/KO points; beach ball,
  launch pads, ballistic Y, SHIELD/NITRO/GOO, sudden death.
- **Round 2/1 + original** — sky/sea/clouds, ink, googly eyes, sticker HUD;
  camera fitted to the action, drift, pause, cups + stars; arcade physics, AI
  personalities, power-ups, hazards, crumbling arena, BONK pop-ups, Web Audio.
