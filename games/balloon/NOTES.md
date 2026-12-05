# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**SEVENTEEN** paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the
thermals, scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion
crows / kiln fireballs / dust devils / cinder rain / THE BACKDRAFT, grab the caged lanterns, and
light the beacon. **Every canyon carries THREE BOUNTIES**; 3 stars + a letter rank + a best score
per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.

## Old rounds, summarised
- **R1-R6** — unplayable demo -> a real game (flight model, camera, menus, juice, HUD, skins),
  then content (geysers, mills, gates, wisps), a beat-based course generator, a colour pass,
  real 3D instanced buttes.
- **R7** — art direction: stone fBm texture, cool accent light rig, 3-layer aerial perspective,
  the balloon rebuilt (lathe profile, gores, crown, cables, burner, flame), sky de-striped.
- **R8** — crows, kiln statues + fireballs, dust devils; 4 new canyons; THE DRIFT; deaths name
  themselves; hazard voices; fairer openings.
- **R9** — readability + juice: readable rings, `#floorshade`, toasts out of the play area,
  one consolidated HUD panel, best-score chip, combo drain bar, loss panel names the killer.
- **R10** — bloom + a custom grade pass, lethal stone as the brightest warm thing with an ink
  outline, the cloud deck rebuilt as a ceiling, mill sails / gate halo / summit beacon rebuilt,
  fog pulled back, UI de-cluttered.
- **R11** — the near shoulder layer was inside the flight lane; pushed back, hazed cooler;
  camera lead and vertical framing re-tuned.
- **R12** — ART DIRECTION round: bedded `stoneTexture()`, real butte `wallTexture()`, the painted
  far range deleted, the sky re-graded, dune relief + a dry wash + scree fans, the cool accent
  moved into the LIGHT RIG, night is night again, thermal shafts moved behind the lane, every UI
  panel recut from fired clay.
- **R13** — cinder rain, THE BACKDRAFT, caged lantern charms (AEGIS / MEND), 2 new canyons,
  2 new skins, 5 new course beats.
- **R14** — FUN AND DEPTH: three named bounties per canyon that tick off live and become the
  stars, banked badges on the level-select card, risk-pays shaving, chain milestones, slow-mo on
  the beacon catch, and the colour reset (cool accent out of the albedo, terracotta rock).

## Round 16 (this round) — BUGS, CONTROLS, CAMERA AND GAME FEEL

### The 10 worst problems (screenshotted first, judged harshly)
1. **The burner died six seconds into your first hold.** `HEAT_BURN` was 6.0, so the one thing a
   new player does — hold SPACE — killed the engine inside the first ten seconds and threw a
   "BURNER COOLING — LET IT RECHARGE" toast at them, then dropped them out of the sky.
2. **The first ten seconds had nothing in them.** One ember at x=22 at launch height: a player
   who holds SPACE climbs straight over it. Screenshotted runs sat at SCORE 0 / 0 EMBERS for
   6 s — no reward, no sound, no reason to keep pressing.
3. **The camera could hide the player's own balloon behind the HUD.** The old vertical framing
   averaged altitude with a slice of the corridor and clamped it; in one shot the basket was
   literally clipped by the flight-path bar.
4. **The top 40% of every shot was dead cloud.** The camera rode up with the balloon and framed
   the decorative billows *above* the collision ceiling — bright cream fog with no gameplay in it.
5. **The bottom 40% was bright empty dune** and the whole lower band was the same value as the
   play area, so the frame had no foreground and no hierarchy.
6. **The balloon cast no shadow at all** — in a game about altitude there was nothing under it to
   read height from.
7. **"PULL UP" was invisible**: 24 px grey-red text at 150 px from the bottom over lit dune, with
   a 120 px inset glow. It never once registered in a screenshot.
8. **The bottom UI was a black slab** — an opaque progress bar, an opaque label and an opaque
   control strip stacked across the bottom, all at ~0.85 alpha.
9. **The loss panel was wrong and useless**: it printed another canyon's tip ("short taps of the
   burner…" on THE BACKDRAFT), a meaningless "FIRST ATTEMPT", and hid the bounties completely, so
   a failed run told you nothing about what to chase.
10. **The win panel printed the OLD best score next to a bigger new one** ("SCORE 4970 … BEST
    SCORE NEW! 4070"), and the embers bounty read "GATHER 8 OF 9" while ticked.

### What changed
- **Burner retune.** `HEAT_BURN 6 -> 11`, `HEAT_REFILL 3.2 -> 1.9`, `COLD_THRUST 0.34 -> 0.58`,
  and canyon 1 is a tutorial: its burner floors at 16% and can never go cold. Holding the button
  is now safe for eleven seconds and recovery is quick.
- **EMBER MAGNETISM.** An ember within nine metres eases into the basket instead of slipping
  away, and the catch radius went 2.70 -> 3.15. Scooping is the whole reward loop; making the
  ember come to you is worth more than any particle.
- **A four-ember opening comb on every canyon** (x 14/21/28/35, at launch height, +6, +11, +7) so
  both a player who HOLDS and a player who lets it sink run into one inside two seconds. Verified:
  a passive run and a holding run both hit SCORE 215-375 and a x2/x3 chain by t=2.6 s.
- **CAMERA REWRITE.** The balloon is now the anchor. Its centre is held at 56% down the frame
  (hard band 34%-60%, never lower than 60% even when you are scraping the floor), the frame is
  lifted when you are low so the cloud deck stays on the top edge, and it is never allowed to
  frame more than five metres of dead cloud above the deck. The balloon is 10 units tall in a
  23-unit corridor, so the band is measured against crown-to-basket, not the centre point.
- **Cast shadow.** A soft radial ellipse on the valley floor, displaced downwind, widening and
  fading with height (hidden in the menu and while popping). Altitude is now readable at a glance.
- **Low flight is loud.** The warning is 30 px / weight 900 with a pulsing scale, appears from 16%
  proximity instead of 28%, and `#lowg` is now a full-height red gradient plus the inset glow.
- **HUD de-cluttered.** Progress bar 0.85 -> 0.58 alpha, label 0.46 -> 0.30, control strip
  0.50 -> 0.26 and 12 px, the warning moved up to clear it.
- **Cloud deck darkened** — the two upper billow rows were lerped up to 86% toward the crown
  colour; now 0.34-0.58, so the deck reads as a mass instead of a wash.
- **Toast bug.** The canyon-1 bounty toast printed the literal text `&mdash;` (toast() escapes
  `&`); it is a real middot now.
- **End panels.** The bounty breakdown shows on a LOSS too, the tip is the level's own tip plus
  "press R to fly it again", and BEST SCORE prints the new value when you beat it.

### Verified this round
Start screen, canyon 1 passive and holding (both score inside 3 s), THERMALS, THE MILLS,
THE BACKDRAFT under the autopilot, a full **WIN** on canyon 1 (3 stars, S rank, bounty breakdown)
and a **LOSS** panel. **Zero console errors** on every run.

### Still weak (start the next round here — be blunt)
- **THE CLOUD DECK STILL DOES NOT READ AS A CEILING.** On 'amber'/'warm' themes it renders as a
  faint pink haze band halfway down the frame, not a lit mass at the top. The deck plane is at
  z=-17 with parallax 0.86, so perspective pulls it toward the frame centre — it needs to be at
  the lane depth (z~0) or the billows need a bright, hard under-edge that survives the grade.
- **The bottom third is still dune-heavy.** The floor shade helps but the near valley plane is
  bright; it wants a stronger foreground gradient or the ground plane pulled back.
- **THE BACKDRAFT autopilot still loses** (0 hearts at 17% on canyon 17) and reads as a flame
  COLUMN, not a WALL (flagged R13, still true). It wants a scrolling noise front face plus embers
  rolling along the ground ahead of it.
- **THE DRIFT is still not endless** (1150 m, generated once) and still has no bounties.
- **Bounties are hand-authored, not level-aware** (`bountyFor()` only inspects hoops / charms /
  rains / chase) and the embers bounty can print a stale count ("GATHER 8 OF 9" while ticked at
  9/9) — `bountyText` is only re-rendered when its key changes.
- **A lost bounty can show a green tick with the word LOST** in the HUD row (`syncBounty` icon
  logic vs the `gone` class). Cosmetic, unfixed.
- **No difficulty tuning data**; the autopilot wins most canyons with 3 hearts, a human does not.
- **Dust devils still read as translucent plastic and crows still read as bats.**
- **No music variation**, and nothing musical for the two newest hazards.
- **~140 lines of dead `if(false&&idx===N)` legacy layout code** are still in the file.
