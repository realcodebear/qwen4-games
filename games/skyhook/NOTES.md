# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES, collapse VOID WELLS, skate the ICE RUNWAYS,
time the ARC LANCES, detour for CHRONO SHARDS, and survive skies that change the RULES.
WASD move, SPACE jump, Q/E turn camera, P pause.
**18 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.
Test hashes: `#all` unlocks every sky, `#lose` drops the clock, `#win` jumps to the win panel.

## Round history (compressed)
- **R0-R5**: 6 levels -> pendulum rope -> star saves / level select / skins -> art pass -> pads,
  wisps, updrafts, drifting isles, ENDLESS mode; camera rewrite, score/flow, web-audio music,
  landing prediction, the correct PERFECT rule (bottom of the swing).
- **R6-R8**: generated 9-14-isle S-curved courses; sky shader + shader sun; SKY GATES, STORM MINES.
- **R9-R10**: perf (~800 -> ~60 draw calls), SKY FLOW meter, gate pillars + edge arrow, mine
  telegraph, 3 named challenges per sky; far-isle "mesa" rewrite, HUD declutter.
- **R11-R12**: the hooked-camera rewrite, crumble NaN, sky-rescue reel-in, establishing shot,
  clock retune; then art direction — sky shader rewrite, lighting contrast, ink outline, grade.
- **R13-R14**: VOID WELLS, ICE SHELVES + ICE RUNWAYS, THE SKY LINE, cloud-deck rewrite, the first
  seven RULE MUTATORS, 6 new skies, endless escalation.
- **R15-R16**: beacon/gate de-white-walled, cloud sea as a floor, bead route, courses +30 %,
  HUD + start screen rebuilt; no dead clicks, chain system resurrected, scale +28 %, cape rebuilt.
- **R17**: THE LIGHT AND THE IMAGE — light rig restored, palette to stone, courier rebuilt
  (12 parts + riding light), cloud deck cooled, key-art start screen.
- **R18**: THE TEMPEST PACK — ARC LANCES (a TIMED hazard with a grounding counterplay),
  CHRONO SHARDS (+6 s off the line), skies 16-18, 3 more mutators, endless integration.

## R19 — THE SCORE, THE CLOCK AND THE HUD (fun + depth round)
### The 10 worst things I saw (start, select, sky 1 early/mid/late, sky 16, sky 18, endless, win, lose)
1. **THE CLOCK WAS DECORATION.** Sky 1 handed out 90 s for a crossing the bot did in 17 s and
   still showed 1:19 left at two thirds. The only fail condition in the game never once fired,
   so there was no tension and no "one more try".
2. **THE SCORE WAS INFLATION.** "PERFECT x58" chips against a score capped at x8 — the number on
   screen lied — and a 20-second tutorial ended at 116 893 points with no target, no rank and
   nothing to compare it to. Every sky's best score was noise.
3. **THE CHAIN NEVER ENDED.** It only ever counted up, so the optimal line was hook-hook-hook
   and a x58 chain cost nothing. No tempo, no risk, no skill.
4. **A 24 px "PERFECT x34 +1440" SLAB WAS FIRED FROM THE PLAYER'S OWN POSITION** — dead centre,
   on top of the ring you aim at, the timer and the milestone line. Two overlapping strings in
   the middle of the play area on literally every perfect.
5. **THE HUD WAS ELEVEN UNRELATED SLABS**, and the tallest, widest thing on screen was the
   STORM FRONT chip — a two-line paragraph explaining rules you already read on the card.
6. **THE WIN PANEL ENDED ON THREE TICKS AND A NUMBER.** No rank, no comparison to your best, no
   target while playing. Nothing told you to play the sky again.
7. **SEVENTEEN OF EIGHTEEN SELECT CARDS WERE A GREY SLAB READING "SKY n — SEALED".** A wall of
   locks with no promise behind any of them; the earned rank was invisible; the title was clipped.
8. **A LOSS WAS A DEAD END.** "0% of the crossing, orbs 0/10, try again" — no number to chase,
   no mention of the falls that cost you the run.
9. **NOTHING IN THE GAME HAD A FRAME-LEVEL EVENT.** Hit-stop, shake and particles on every
   action, but a x8 chain, a grounded lance and picking up an orb all looked the same weight.
10. **SCORE NUMBERS WERE UNGROUPED SIX-DIGIT STRINGS** ("116893") that read as a phone number.

### R19 — what I changed
- **THE CLOCK BITES.** The budget was `par * 2.3 + 16` — 5-6x the time a good line takes. It is
  now derived from the real path length at a metres-per-second a human manages (9.4 m/s on the
  first skies easing to 11.4 on the last), plus a 13 s start allowance. Par tightened to
  `clen/12.5+7`. Sky 1 is a ~50 s sky now; the bot finishes with a third of it left and a messy
  run dies in the last ten seconds. The existing red-pulse + tick + vignette under 12 s now
  actually happens.
- **THE CHAIN IS A LIVE METER.** Every perfect buys 4.6 s of multiplier; the bar under the chip
  drains and the chain collapses (with a sound, a shake and a "CHAIN LOST") if you miss the
  tempo. The chip advertises the multiplier that is actually PAID (capped x8) plus the raw run
  length, so the number stops lying. Tiers at x4 / x6 / x8 fire a chain call-out.
- **A TARGET AND A RANK.** Every sky computes a `target` from its own content (rings, orbs,
  gates, mines, wells, lances, shards). A HUD chip counts up to it and flips green with a burst
  the moment you pass it. The win panel ends on a big **S / A / B / C badge** built from the
  challenges met AND the score against the target, with a NEW BEST flag, and the rank is saved
  and shown on the select card.
- **THE HUD WAS CUT AND TIDIED.** One-line rule chip, the target chip in the right column, the
  chain as a meter, scores grouped with thousands separators everywhere.
- **FLOATING TEXT REBUILT.** 24 px -> 15 px, projected out of the centre aim corridor (clamped
  away from the top band and the sides), so a chain reads as a small list beside the courier.
- **A POOLED SCREEN FLASH** (`mix-blend-mode:screen`, 160 ms, tinted per event) on chain tiers,
  a beaten target and a grounded lance — the frame-level event the game never had.
- **LEVEL SELECT:** every card names its sky (locked ones dimmed, lock kept as the number),
  shows the earned rank badge, best time and score in k. The title is no longer clipped.
- **LOSE PANEL** now names the target you were chasing and the fall count.

## Verified with shot.mjs (zero console errors in every run)
Start screen · sky select with 18 named cards + rank badges · sky 1 early/mid/late (chain meter
draining, target chip counting, float text out of the corridor) · sky 16 TEMPEST SPIRE with the
one-line STORM FRONT chip · sky 18 THE ECLIPSE · ENDLESS SKY RUN (target chip correctly hidden)
· win panel with the S badge, TARGET line and NEW BEST · lose panel with target + falls.

## Still weak (honest — R20 starts here)
- **THE TARGET NUMBERS ARE TUNED BY ARITHMETIC, NOT BY EYE.** The formula (rings x6000 +
  orbs x1000 + extras) gives sky 1 a 71 200 target the bot beats by 68 %, and sky 18 a 137 200
  that has never been reached in a screenshot. Rank thresholds are guesswork until someone
  logs real scores for skies 1, 9 and 18.
- **THE CLOCK TIGHTENING IS UNPLAYTESTED BY A HUMAN.** The bot is a perfect player. A beginner
  who falls four times on a 50 s sky may find sky 1 unfair — the difficulty curve at the very
  bottom needs a real first-time player, or a wider margin on skies 1-3 only.
- **THE WORLD IS STILL A FIELD OF IDENTICAL CONES.** Every isle is the same silhouette in the
  same stone colour, and the bottom 60 % of every frame is empty cloud deck. This is still the
  single biggest art gap and it makes the game read harder than it is.
- **THE FALL PENALTY IS STILL SILENT ON THE CLOCK CHIP** and there is no escalating penalty for
  repeated falls — a player can bleed 20 s without the HUD ever saying so.
- **NO TOUCH CONTROLS**, and the test bot still never touches a well, a runway or an ice isle,
  so R13/R14 content remains unproven — as are R18's lances and shards, never shot live.
- **THE ECLIPSE IS DARKER, NOT DARK** (the cloud deck still lifts the lower frame to violet).
- **THE ROCK IS STILL FLAT** — no texture, no crevice AO. Carried over from R17.
