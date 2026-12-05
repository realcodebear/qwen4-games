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
- **R18**: THE TEMPEST PACK — ARC LANCES, CHRONO SHARDS, skies 16-18, 3 more mutators.
- **R19**: the clock finally bites, the chain became a draining live meter, per-sky TARGET,
  an S/A/B/C rank, float text pushed out of the aim corridor, pooled screen flash.
- **R20**: fixed the win-panel TypeError (the game never ended), the end shot, the white-wall
  beacon beam, the white gate panes, bloom threshold, hard cloud-deck edge, sky-select legibility.

## R21 — THE CAMERA, THE ROPE AND THE FIRST TEN SECONDS
### The 10 worst things I saw (start, select, sky 1 x6, sky 3, sky 10, sky 14, win, lose)
1. **THE COURIER WAS A 250 px BLOB DEAD CENTRE**, standing on top of the ring chain and the rope.
   R20 answered "40 px speck" with 5.9 m of camera; at 49° a 1.9 m man fills a third of the frame
   and hides the three things the game is about. Every mid-run frame was him and cloud.
2. **AND AT THE LAUNCH HE WAS IN THE BOTTOM-LEFT CORNER**, half cut off by the hint pill, with the
   ring chain in the top fifth. The opening frame — the one that decides whether the game looks
   finished — was the worst frame in the game.
3. **THE HAD BEEN DEAD FOR A FRAME, THEN EVERY FRAME.** `$('tbarF')` was a child of `#time`, and
   `$('time').textContent = ...` wiped it on the first HUD tick. Every frame threw at line 3633,
   so the whole HUD tail never ran: the hint pill never faded, the float-text clamp never ran, and
   nothing after the crash point existed. Nobody had read the console on a play frame.
4. **THE ROPE WAS INVISIBLE.** 0.055 m radius, 0.8 emissive, at 10 m — a hairline. Two rounds of
   notes said "the rope does not read" and every answer was a compromise between lightsaber and
   nothing.
5. **A PALE CREAM BUBBLE WRAPPED THE COURIER ALL RUN LONG.** `perfectGlow` decayed at 1.1/s and a
   chained run re-set it every 0.5 s, so the "release window" cue was a permanent halo — the most
   debug-overlay thing in the frame.
6. **FIVE OVERLAPPING FAINT CIRCLES AROUND THE PLAYER.** Every latch, release, landing and orb
   punched a camera-facing shock ring; five or six were alive at once and together they read as a
   rendering artefact rather than an effect.
7. **THE HUD WAS 13 SLABS AND TWO OF THEM LIED BY DUPLICATION.** A TIME bar repeated the clock
   chip 500 px away, a CROSSING bar repeated the distance chip directly below it, and TARGET
   printed `246 / 71 200` as a bare fraction with no bar — it read as a second score, not a goal.
8. **"SKY FLOW MAX — SCORE x2" WAS WELDED UNDER THE TIMER.** It re-fired every time the meter
   topped up (every couple of seconds at full flow) and sat in the exact centre column all run.
9. **THE WIN PANEL SCOLDING YOU AFTER A PERFECT RUN.** "MISSED BY 115 051" printed on the same
   panel as "PERFECT CLEAR" and three stars — because the target formula paid 6000 per ring, so
   sky 1 asked for 71 200 and only the autopilot (which chains x8 for 20 s) ever saw it.
10. **THE COURIER'S MANTLE WAS A RED PLANK.** A 0.66 x 0.82 flared rectangle seen from behind at
    speed read as a red heart/plank across his chest — the first thing you look at, wrong.

### R21 — what I changed
- **A FRAMING LOCK, NOT ANOTHER GUESS.** Ten rounds argued about where to put the camera. `camPan()`
  now projects the courier and pans the whole rig in its own right/up basis by an exact amount until
  he sits on a chosen point of the screen (one analytic step, no iteration, no per-frame alloc).
  Base distance 5.9 -> 10.4 m growing to 14.6 m with speed, so the frame OPENS UP when you are fast.
  He is ~120 px, always in the bottom third, and the course owns the top two thirds.
- **ROUTE BIAS.** Dead centre still left half of every frame empty cloud, so the horizontal mark
  slides away from where the next three rings are: the empty half is always the side you have
  already flown past.
- **THE ROPE IS TWO ROPES.** A 0.055 m lit core for weight plus a 0.20 m additive amber sheath on
  the same instance matrices. It reads at any distance and any sky without being a solid bar.
- **HUD CUT TO 8 ELEMENTS.** Both duplicate bars are gone; the clock keeps a 3 px strip on the chip
  itself; TARGET is now a fill bar under the chip that closes as you approach the goal.
- **TARGET IS REACHABLE.** Weights cut to roughly what a clean human run banks (sky 1: 71 200 ->
  35 200). The win panel now reports the gap as a percentage and never pairs "short" with
  "PERFECT CLEAR" again.
- **SHOCK RINGS ARE A PUNCH, NOT A HALO** — max two alive, `t^3` fade at 0.55, and dropped entirely
  inside 5.5 m of the lens. `perfectGlow` decays at 3.2/s: a 0.3 s pulse on every PERFECT.
- **FLOAT TEXT** trails its event by 46 px and is only pushed when it would land on HUD furniture.
  The milestone banner moved to the left gutter under the level chips and cannot repeat in 6 s.
- **ONE BOTTOM PILL.** The contextual prompt no longer stacks on top of the level tip.
- **MANTLE** is 0.52 x 0.64 with a swallowtail hem, sitting closer to the body.

## Verified with shot.mjs (zero console errors in every run)
Start · select (18 cards + 5 suits legible) · sky 1 launch, mid-chain, beacon, WIN panel
(S rank, NEW BEST, "TARGET BEATEN BY") · `#win` on sky 16 · `#lose` · sky 3 · sky 10 (ice) ·
sky 14 (glass reef) · manual hold/release with the real mouse.

## Still weak (honest — R22 starts here)
- **THE WORLD IS STILL A FIELD OF IDENTICAL CONES.** Every isle is the same silhouette, the same
  stone, the same single cone-tree. Carried since R17 and still the biggest art gap.
- **THE COURSE IS A TIGHT VERTICAL COLUMN.** Rings sit 20-25 m apart directly above each other, so
  the route projects as a ladder in the middle of the frame and half the screen is always cloud.
  A wider S-curve (more lateral spread) would use the frame the camera now gives us.
- **THE FAR ISLES ARE STILL NEAR-WHITE PAPER SCRAPS** and the mid-distance sea stacks are bright
  against a bright sky. They should be haze-tinted silhouettes; R21 did not touch them.
- **NO TOUCH CONTROLS**, and the bot still never touches a well, a runway, an ice isle, a lance or
  a shard — R13/R14/R18 content remains unproven live.
- **NO FPS COUNTER / NO PERF PROOF.** The rope glow, the extra InstancedMesh and the per-frame
  projection have never been measured.
- **THE COURIER IS STILL A TOY.** 12 parts, no face, no animation beyond a bob and a cape wave.
- **SKY 1 IS STILL TUNED BY ARITHMETIC** (bot: 14 s of a 45 s budget). No human first-attempt data.
