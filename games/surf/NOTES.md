# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
thread RIBBON GATES, ride DOLPHINS out of the trough, skim hazards for CLOSE CALLS that fill
FEVER, ride SET WAVE windows for x2, fight out of RIP CURRENTS and grab the rare PEARL.
**13 beaches + an endless Score Attack**, 1-3 stars, boards + wetsuits unlock, PRO mode,
localStorage saves. `?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts,
`?auto` autoplays (the shot tool can only pass a query string — the fragment never arrives).

## Rounds 1-13 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead Space
  launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2-R3** art direction (ripple normals, form shading, low side sun, procedural sand); camera
  re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; beaches 8-9.
- **R4-R6** CLOSE CALLS + FEVER; wave/curl rebuilt so the camera is never inside it; palette +
  light rebuild; solid white lip; bloom tamed; LOW BOARD CAM; night foam glow.
- **R7-R8** ocean palette, streaming foam trail, instanced 3-tone clouds, radial blur;
  RIBBON GATES, DOLPHINS, KELP, TRICK CHAIN.
- **R9-R10** RUN SECTIONS (4-7 per ride, own multiplier + objective + banner), PRO mode, live HUD;
  content density; section envelopes drive the water; results panel stats.
- **R11** THREE-QUARTER SURF CAM, faceFpAt() camera-height fix, WH_SCALE 0.62 -> 1.0, the lip
  always throws, board and rider proportions, spray doubled, wipeout rig.
- **R12** ART DIRECTION round: face palette rebuilt, fog pushed and tinted, shells as ribbed
  scallops, foam as churn, wake ribbon rewritten, four layered horizon landmasses, sea-glass HUD.
- **R13** RIP CURRENT hazard + PEARL pickup/PEARL RUSH, THE CHANNEL section, beaches 12-13,
  menu rebuilt to fit 720 px, `?all/?lvl/?play/?auto` debug switches.

## Round 14 (this round) — READABILITY, VERDICT, SOUND
### The 10 worst problems in the frames at the start of the round
1. **Score pops printed on top of each other.** "STOMPED SP360 265" was two pops at the same
   random x offset — unreadable exactly when the run was peaking.
2. **The combo was invisible.** x6 paid double but nothing showed how long you had before it
   expired, so there was no reason to rush the next trick.
3. **A run ended on a spreadsheet.** Twelve equal number boxes, no verdict, no "what next".
4. **A wipeout told you nothing about how close you were.** Just the cause string.
5. **The level grid was thirteen identical cream boxes.** No difficulty information at all, so
   the curve down the grid was invisible and there was no reason to pick beach 7 over beach 5.
6. **The rip churn was 78 boxes.** Down the line they read as foam, up close they were boxes.
7. **The rip drag could still delete a player in ~2 s** (the R13 easing was never applied).
8. **Every structural beat was silent.** Sections, set waves, rips, pearls, chains and stomps
   all had visuals only, which is why a 90 s ride felt like it never changed.
9. **The results panel sat on top of the level grid**, with the menu's own RIDE button glowing
   through the panel behind it.
10. **The results panel showed 14 stats**, six of which (shells/gates/rips/pearls/stomps/
    sections) are collection counters, not ride quality — they drowned the eight that matter.

### What I changed
- **POP COLUMN REWRITTEN.** Pops are now inserted into a reverse-flow stack, so a burst of events
  pushes the older ones up instead of overprinting them. Three size tiers (the big ones are
  auto-detected from the text: chains, stomps, barrels, pearls, sections, rips, dolphins), a
  punch-in keyframe, and a cap of five on screen.
- **COMBO FUSE BAR.** The combo chip now carries a draining bar that turns red under 30 %, so
  the multiplier has a visible deadline and "one more trick before it drops" is a real decision.
- **JUDGE GRADE (new meta reward).** Every run is scored 0-100 % from score vs target (46 %),
  sections cleared (18 %) and STYLE (36 %: stomps, close calls, best chain, pearls, best combo)
  and graded **S/A/B/C/D** on a coloured badge. The panel leads with the grade and a coaching
  line that names the weakest third of your score. This is the number to beat on a re-ride.
- **UNLOCK CALLOUT.** The panel now names anything the new stars just opened (board, kit or
  beach), computed from the lock state captured before the save was written.
- **FAIL PANEL TELLS YOU THE GAP.** "made it 62 % of the way · 2 tricks short · 31 % short on
  score" instead of just the cause.
- **RESULTS PANEL TIGHTENED.** Eight grade-relevant stats stay big; the six collection counters
  drop to one quiet line. The level grid behind the panel is now hidden.
- **LEVEL GRID RATED.** Each beach gets a coloured top stripe and five difficulty pips, computed
  from wave size, hazard count, curl, gates, dolphins, night and length — then **ranked into
  quintiles** so the spread is always visible (beach 1 reads easy, 12-13 read red).
- **RIP CHURN IS NOW WATER.** 96 camera-facing soft puffs (THREE.Points + a painted radial foam
  sprite) replace the boxes, in the same unit-face coordinates and given the group's transform
  each frame (it lives outside the scaled group so the puffs stay round), with one draw call.
- **RIP RE-BALANCED.** The pull eases in over the first second (0.18 -> 0.46), the speed bite is
  0.42/s instead of 0.55, the close-out wall only starts climbing once you have had time to read
  it, and the "dragged under" floor moved to fp 0.09 after 1.9 s.
- **SOUND FOR EVERY BEAT.** New `sfx.sting(kind)` with seven cues: section (rising fifth +
  impact), rip (descending alarm), rip-out (bright relief), pearl (five-note shimmer), chain,
  set (low roll), stomp, level-up. Wired into enterSection, rip enter/exit, grabPearl, the trick
  chain, SET WAVE and STOMPED.

### Verified with shot.mjs (zero console errors on every run)
Menu with the rated grid, beach 1 at 2/4/5 s, an aerial off the lip over the beach, the rip band
approaching and being fought on Rip Channel, a wipeout, the win panel and the fail panel.

### Still weak — start the next round here (be honest)
- **The grade is untested against real play.** `__surf.win()` and a 4 s autopilot were the only
  ways to reach the panel this round; nobody has finished a beach legitimately, so the S/A/B/C
  thresholds are guesses and "sections cleared" may be unreachable on some beaches.
- **The frame still changes very little over a ride.** Sections, sets and rips are all announced
  by HUD + sound, but the WATER, the light and the camera look the same at 10 s and 80 s. The
  single biggest remaining win is a visible world event (the swell actually standing up, the sun
  dropping, a squall line crossing the cove) tied to the section envelope.
- **Hazards are still small dark specks** until they are 40 m away. They need a bright water
  ring or a silhouette scale-up so the telegraph and the object agree.
- **The trick readout on the left wraps and clips** at 720 px ("SPIN · FLIP · HOLD SPACE TO GRAB"
  breaks over two lines against the screen edge).
- **The rip chip and the banner collide** at the top-left when a section clears inside a rip.
- **PRO mode is still only a multiplier + a star**, and the pearls still have no telegraph before
  they spawn.
- **Composition is still face-heavy** on the small-wave beaches; the curved reef line (lip x as a
  function of z) from R11 is still not done.
- **No daily / streak mode.** The grade gives a number to beat per beach but nothing links the
  beaches together beyond stars.
