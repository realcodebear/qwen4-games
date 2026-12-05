# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES, collapse VOID WELLS, skate the ICE RUNWAYS for
score, and survive skies that change the RULES. WASD move, SPACE jump, Q/E turn camera, P pause.
**15 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.

## Round history (compressed)
- **R0-R5**: 6 levels -> pendulum rope -> star saves / level select / skins -> art pass -> pads,
  wisps, updrafts, drifting isles, ENDLESS mode; camera rewrite, score/flow, web-audio music,
  landing prediction, the correct PERFECT rule (bottom of the swing).
- **R6-R8**: generated 9-14-isle S-curved courses; sky shader + shader sun; SKY GATES, STORM MINES.
- **R9-R10**: perf (~800 -> ~60 draw calls), SKY FLOW meter, gate pillars + edge arrow, mine
  telegraph, 3 named challenges per sky; far-isle "mesa" rewrite, glow tune-down, HUD declutter.
- **R11**: the hooked-camera rewrite, the crumble NaN, the sky-rescue reel-in, the establishing
  shot, the clock retune, HUD layout.
- **R12**: art direction — sky shader rewrite, lighting contrast, player ink outline, grade pass.
- **R13**: VOID WELLS, ICE SHELVES, the first four RULE MUTATORS (gale / short rope / heavy /
  no glide), 3 new skies, endless rule escalation, shock rings and cloud sea tuned down.

## R14 — READABILITY, RULES WITH GOALS, AND A SKY THAT PAYS FOR SPEED
### The 10 worst things I saw (shot.mjs, 16 shots: start, select, skies 1/10/13/14, endless, win)
1. **THE CLOUD SEA WAS STILL A MUD BLANKET.** Fine-grained fbm with no distance fade: the bottom
   60 % of every frame was one brown/grey smudge that stole the palette of every sky and made the
   isles look like they floated over nothing.
2. **THERE WAS NO ROUTE.** Nothing connected ring to ring, so you could not tell which ring was
   next or where the gaps were; the course read as a row of specks and the "TO BEACON" chip was
   the only guidance in the game.
3. **THE WELLS WERE STILL OPTIONAL DECOR.** R13 put them 10-14 m outside the swing line so a good
   player never felt one; no challenge referenced them and they were completely silent.
4. **ICE WAS PURE PUNISHMENT — AND THE GAME FOUGHT ITSELF.** Holding a direction clamped your
   speed back to 11 m/s even on glass, so "carry your speed" was impossible by construction.
5. **THE CLOCK WAS NOT A FAIL CONDITION.** The test bot finished sky 1 in 9.5 s of a 110 s budget
   and nothing in the last 15 s ever sounded, popped or pulled the vignette in.
6. **ONLY 3 OF 15 SKIES CHANGED A RULE.** Skies 1-12 were still "more traps of the same kind".
7. **THE FLOW BANNER WAS A 21 px BULLSEYE** parked over the middle of the frame for most of the
   level, colliding with every PERFECT / ORB float text.
8. **THE SKY RUN OPENING FRAME WAS A 6 m GREEN PLATE** filling the bottom half — the exact bug the
   campaign launch isle was fixed for in R11/R13, never applied to endless.
9. **NO WELL CHIP.** Wells had a win-panel line but no ticking HUD chip, so mid-level you had no
   idea how many were left.
10. **THE START SCREEN LIED**: "3 skies change the RULES" while the file already had 4.

### R14 — what I changed
- **CLOUD DECK REWRITE (sky shader).** Three coarse scales instead of one fine grain, every crest
  gets a lit rim over a deep gap, and the deck fades into the horizon haze with distance (aerial
  perspective). The far sky is clear air again, the near clouds are solid, and each sky keeps its
  own palette instead of a brown wash.
- **THE SKY LINE.** A new additive dashed line (ShaderMaterial, one LineSegments, pooled typed
  arrays, no per-frame allocation) bows from ring to ring along the arc you actually fly, and the
  NEXT ring gets a pulsing halo + brighter glow. In the shots the crossing finally reads as a route.
- **WELLS: PUZZLE + GOAL + SOUND.** The first well of a sky now sits 3-5 m off centre (inside its
  own pull radius) so the swing has to bend around it; a ticking `wells 0/2` HUD chip; the win
  panel's third challenge becomes "COLLAPSE ALL N WELLS" on well skies; and a sub-drone (saw +
  lowpass, gain by proximity) swells as one pulls you in. Music ducks to 14 % on every panel.
- **ICE RUNWAYS + SKATE.** One isle per ice sky is now an 8.5 m glass runway with five orbs down
  its middle. Glass no longer clamps speed (cap 11 -> 30 m/s) and carrying speed over it pays:
  SKATE +70 and flow every 0.5 s, with a longer ice spray. Speed in is now the reward.
- **THREE NEW MUTATORS** — MOON AIR (gravity x0.68, you hang and fly further), SLICK STONE (every
  isle is glass, grip a quarter), DOUBLE SKY (everything x2, no gates). **7 of 15 skies** now
  change a rule (3 MOON, 7 DOUBLE, 10 SLICK, 13 HEAVY, 14 SHORT ROPE, 15 GALE + NO GLIDE) and all
  seven join the endless "RULE CHANGE" pool.
- **THE CLOCK BITES.** Budgets tightened ~15 % (par x3.1/2.7/2.35 + 18); under 12 s the chip ticks,
  pops and the danger vignette closes in.
- **HUD/JUICE**: the flow banner is 16 px at 12.5 % (out of the float-text zone); the well chip
  shares the gate row; the endless launch plate is 3.6 m; start-screen copy corrected.

## Verified with shot.mjs (zero console errors in every run)
Start · level select (#all, rule badges) · sky 1 intro + mid-flight + WIN panel · sky 10 SLICK
chip · sky 13 VOID GARDEN (well on the line) · sky 14 GLASS REEF (runway + well chip) · SKY RUN.

## Still weak (honest — R15 starts here)
- **THE SKY LINE IS ONE PIXEL WIDE.** It reads in a still but is easy to miss in motion, and the
  passed segments are drawn at full brightness — a tail trails backwards off screen. It should be
  a ribbon of instanced motes that fades out behind you.
- **THE WORLD STILL READS SMALL.** Isles are 40-70 px at 7.8 m / 56 deg. The next step is not
  "closer" (that clips the swing arc) but BIGGER ISLES and a longer fog ramp.
- **THE PALETTES STILL BLEED.** Warm skies paint the deck peach, cool skies paint it indigo; the
  deck should take ~70 % of its colour from a neutral and 30 % from the sky.
- **MOON AIR CHANGES THE ARC, NOT THE LEVEL.** A floaty sky should also widen the gaps or raise
  the rings, or it is the same course in slow motion.
- **DOUBLE SKY IS UNTESTED BY A HUMAN** and the win panel never says the sky is a x2 sky.
- **No touch controls**; aim assist is mouse-only.
- **THE AUTOPILOT STILL 3-STARS SKY 1** and never touches a well, a runway or a SLICK isle, so it
  proves the courses are beatable but not that the new content is fun.
- **Sound is still thin outside the wells**: no real skate sound, no GALE wind that reacts to the
  mutator, no well/gate combo stinger.
