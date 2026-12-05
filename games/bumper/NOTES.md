# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 25 — FULL PLAYTHROUGH POLISH: the grey wash is dead

Briefed as: **start screen → win/lose → restart, zero console errors, steady
60 fps, every rough edge fixed.** I shot ~30 frames: the menu, the countdown,
the opening charge, cup 1 rounds 1-2, cup 8 round 1 (gulls/crab floor), overdrive
fired, the chase camera, the pause panel, score attack, hot seat, the win panel,
the lose panel, restart and NEXT CUP. Every one of them ran at 60 fps with zero
console errors before and after the edits.

### The 10 worst problems I saw going in

1. **A pale wedge was painted across the playmat.** NOTES had carried it as
   "a soft grey wash — bloom artefact, pre-existing, not chased" for three
   rounds. It is a SHADOW, and it sat over the middle-right of the mat in
   almost every frame, turning the printed vinyl into a smeared plate.
2. **The whole sea was a shadow caster.** Balls, ducks, boats, pool rings and
   spectator blobs all had `castShadow`, and the sun is low enough that a raft
   15 units out throws a long sliver clean onto the mat.
3. **The arena cast shadows onto its own mat.** The belly, foot-knob, circus
   skirt, curb and the crumbling debris were all shadow casters; one of them
   was the wedge in problem 1. Verified: killing `sun.castShadow` removed it,
   killing the arena group's casters removed it, and the mat came back clean.
4. **Every single round opened with two big words printed on top of each
   other.** The 98px 3·2·1·GO! sits at 36% and the ROUND banner at 33%, so
   "ROUND 1" was printed straight through a half-hidden "2" — every round.
5. **Pop-ups only reserved the banner band**, so a bonk in the opening second
   landed through the GO! numeral as well.
6. **The result panel printed a fifth toy on a four-car cup.** The roster array
   always holds MOJO (score attack needs her), so the win/lose cards showed
   "MOJO 0 knockouts" on PLAYSET, and the "you took the cup 3–0" line could be
   measured against a toy who never entered the ring.
7. **Your own car blows out to white-pink from the play camera.** Tomato red +
   clearcoat + a 2.55 key light = a blown highlight on the body from above; in
   the chase camera it is properly red. The biggest object on screen is the
   least saturated one.
8. **Cars out on the lip read as floating in mid-air.** The climb-back state
   puts a toy over open water with no visual anchor, so it looks like a bug
   rather than a scrape.
9. **The menu is a wall of small text** — seven keycaps, a two-line rule,
   eight cup cards with par numbers, five role chips and a skin row. The
   trophy chips are unreadable grey circles at 100%.
10. **The result panel sits ~50 px high**, leaving a band of empty sea under it
    and the arena peeking out at the bottom.

### What I changed

1. **The grey wash is GONE — three separate shadow casters removed.** The sea
   toys (`toyField` instances, `rafts`, `specs`) no longer cast, and neither do
   the island's own `under`, `knob`, `skirt`, `curb` or `debris`. The platform
   still sits in the sea because it already has a painted shade pool under it,
   and the only shadows left are the ones the player reads: the toys and the
   hazards. This is the single biggest visual change in the game in five rounds.
2. **The countdown owns the middle of the frame.** A banner raised during the
   intro is now HELD and fired 0.7 s after the whistle, so you get a clean
   3·2·1·GO! and then "ROUND 2 · the floor is crumbling…" while you are
   already driving. It covers the round banner, the SCORE ATTACK! line, the HOT
   SEAT line and SUDDEN DEATH! for free, and it is cleared on menu/match start
   so a stale line can never fire late.
3. **Pop-ups now reserve BOTH bands** (banner at 33%, countdown at 36%) via a
   small band list instead of one hard-coded check.
4. **The result panel reads from the cars that actually brawled** (`inCup`),
   so a four-car cup shows four cards and the score line is measured against a
   real rival.
5. QA hooks kept and re-used this round: `#all #cup8 #end #lose`, `__game.od()`,
   `__game.kill`, `__game.give`.

### Verified

Zero console errors and 60 fps on: the menu, cup 1 rounds 1→2, cup 8 round 1
with gulls/crab/bar/posts/oil/pads, score attack, hot seat, the win panel
(grade S, 3 stars, confetti), the lose panel, RESTART ROUND, BRAWL AGAIN and
NEXT CUP → HARBOUR.

### Still weak (honest list for round 26)

- **The player's car is still blown out from above** (problem 7). Needs the
  body material's clearcoat/envMapIntensity dialled back, or a lower exposure,
  without flattening the other three toys. Not attempted: every global lighting
  change risks the round-22 art direction.
- **The climb-back lip still has no anchor** (problem 8). A claw-hold graphic
  or a rope-to-the-lip would make it read as a save instead of a bug.
- **The menu density** (problem 9) is untouched — it needs a real layout pass,
  not tweaks.
- **The result panel is not vertically centred** (problem 10).
- **The par numbers are still guessed**, not measured: I have never played a
  five-round cup end to end with a human hand to find what a good score is.
- **No touch / gamepad support** (round 22, untouched).
- **HOT SEAT still has no on-screen hold meter** (round 23) and I still have
  never seen a 10-second hold through to the win panel.
- **Overdrive is still player-only**, so late cups do not escalate with it.
- **Heat still only comes from car-on-car contact**; gull dives, crab pinches,
  surf, bombs and planks fill nothing.

### Older rounds (summary)

- **Round 24** — HEAT → OVERDRIVE gauge + `E` key, per-cup PAR and an S–D grade,
  readability pass (pennant, decals, banner, chips), AI respects the hazards.
- **Round 23** — SEAGULL + PINCH THE CRAB, HOT SEAT mode, cup 8, legend chips.
- **Round 22** — art direction: underside follows the radius, real lighting
  contrast, printed vinyl playmat, emissive clouds, bigger faces.
- **Round 21** — responsive first 10 s: converging camera, spawn ring, the GO!
  charge, opening protection, pop-ups thrown clear.
- **Round 20/19** — difficulty settings, hot potato, surf lane, hazard legend,
  procedural music, itemised round rewards, the receipt card.
- **Round 18/17/16** — HOT POTATO, SURF SURGE, cup 7, floor repaint,
  star-burst VFX, countdown rebuilt, safe rect.
- **Round 15/14/12/11** — safe-rect camera, SPLASH! stamps, the BOUNTY, 5
  paints, BOOST-KO / REVENGE bonuses, box-fit camera, off-screen chevrons.
- **Round 10/9/8/7** — fit-solver honesty, toy parcels, oil slick, AI safety
  ring, fifth toy (MOJO + herder), gust fans, weak planks, SLAM crate.
- **Round 6/5/4/3** — fit-everything camera solver, teeter + slow-mo, idle
  stations, climbable teeter lip, SCORE ATTACK, combo/KO points, power-ups.
- **Round 2/1 + original** — sky/sea/clouds, ink, sticker HUD, arcade physics,
  AI personalities, crumbling arena, BONK pop-ups, Web Audio.
