# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES with perfect releases, fill the SKY FLOW meter
for a x2 score, beat par for 3 stars. WASD move, SPACE jump, Q/E turn camera, P pause, M music.
**12 skies** (three named challenges each) + an ENDLESS "SKY RUN".

## Round history (compressed)
- **R0–R3**: 6 levels → pendulum rope → star saves / level select → art pass → pads, wisps,
  updrafts, drifting isles, ENDLESS mode.
- **R4–R5**: 10 sky palettes, camera rewrite, score/flow, web-audio music, landing prediction,
  the correct PERFECT rule (bottom of the swing, not the top).
- **R6–R7**: generated 7–14-isle S-curved courses; sky shader + shader sun + grade pass.
- **R8**: SKY GATES, STORM MINES, skies 11–12.
- **R9**: perf (island baking, ~800 → ~60 draw calls), SKY FLOW meter, gate pillars + edge
  arrow, mine telegraph, 3 named challenges per sky.
- **R10**: far-isle "mesa" rewrite, glow tune-down, rope/player readability, HUD declutter,
  a real pause card, score retune.

## R11 — BUGS, CONTROLS, CAMERA, GAME FEEL. The 10 worst things I saw (shot.mjs, 24 shots)
1. **THE HOOKED CAMERA WAS BROKEN — the single worst thing in the game.** While hooked the
   camera lerped toward a point *behind the anchor*, which regularly parked it 2 m from the
   torus (a 500 px yellow donut filling the right half of the frame) or under the swing with
   the rope leaving the top of the frame and **the ring you were hanging from nowhere on
   screen**. The core mechanic was unreadable in half of all swings.
2. **CRUMBLE ISLES RENDERED AS BLACK CONES.** Real bug, present since R5: `c = mix3(RUST_A,
   RUST_B, u) * (0.85 + n*0.3)` multiplies an ARRAY by a number → **NaN vertex colours** →
   unlit black. Every sky from 5 up had two or three black holes floating over the course and
   eleven rounds of notes had all blamed haze, saturation or the far-isle system.
3. **THE FAR ISLES + MID SPIRES WERE FLAT, UNLIT COLOUR CUT-OUTS.** `MeshBasicMaterial`, one
   baked tint, no shading at all, and at `scale = D*0.050…0.112` they spanned **12 degrees**
   (R10's note claimed 3–7° — it was wrong). They were the largest objects in every frame.
4. **FALLING WAS A 3–5 SECOND DEAD WAIT.** Below the course every ring is out of `MAXLEN`, so
   there is nothing to press, and the camera stares at empty sky until `y < killY` (26 m down).
5. **The level-start camera looked straight DOWN onto the launch isle**: a flat green plate, a
   35 px figure on it, and no idea what the course even was. No establishing shot at all.
6. **The reticle was a solid 56 px gold ring, concentric with the gold RING and its glow**, so
   aiming at a ring turned it into one white donut and you could no longer see the hole you
   had to fly through — the one thing you judge the swing by.
7. **The HUD centre column (timer + 2 bars + "TO BEACON") sat exactly where the next ring is.**
8. **Ring distance labels stacked on top of each other** (the clash box was 80×30 px, so two
   labels 36 px apart both printed) and sat on the reticle.
9. **"RELEASE NOW!" measured the CAMERA heading**, which chases your own velocity, so it lit up
   most of the time and meant nothing.
10. **Sky 1 got a 71 s clock with a -5 s fall penalty and a checkpoint rewind you triggered by
    falling 4 m under an island you had just left.** A first-timer lost before learning the
    swing. Plus the gate pass flash was +0.5 additive opacity *on the player*, whiting out the
    frame at the moment you cross it.

## R11 — what I changed
- **CAMERA REWRITE.** The "camera behind the anchor" lerp is gone. The camera keeps a stable
  third-person base (9.4 back / 3.5 up / 2.3 side, was 11.6/4.9/3.0 — the figure is now ~70 px
  instead of 35 px) and a **framing guarantee** runs every frame: project the player and the
  anchor into the camera basis and push the camera back along its own view axis until both sit
  inside a 0.78 safe box, with a hard 6 m minimum distance from the ring. While hooked the yaw
  eases toward the **down-course bearing** (`courseBearing()` = nearest ring ahead, else the
  beacon) instead of the swing velocity, so the arc reads as one clean motion.
- **CRUMBLE NaN FIXED** (`cpalMul(mix3(...), k)`). The black cones are rusty rock now.
- **SCENERY REWRITE, for real.** Far isles: `scale = D*0.019…0.043` (4–8° wide), pushed to
  y ≤ -120, and a **faceted normal-based shade baked into the vertex colours** so they are lit
  rock instead of a silhouette. Mid spires: 11 → 6, pushed to 105–225 m lateral and 64–104 m
  below the course, green cap replaced with an inset ROCK cap + boulders, same facet shading.
  New `farHaze()` mixes toward a **lifted** haze — hazing toward the dark fog colour is what
  turned distant rock into black holes on AURORA RIFT / CYRN VOID.
- **SKY RESCUE.** Falling more than 6 m under the local course with no ring in range reels you
  back in 0.32 s with a "RESCUING…" prompt. The dead wait is gone.
- **RESCUE REWIND.** A short fall lands you on the nearest island you can still see for **-2/-3 s**;
  only losing the course entirely rewinds to the checkpoint for -6 s.
- **ESTABLISHING SHOT.** Every level (and SKY RUN) now opens on a 1.5 s wide pull-back that
  shows the isle chain against the sunset, then eases into the play camera. The clock does not
  run during it.
- **CLOCK RETUNE.** `par * 3.5 + 22` for skies 1–4, `*3.0+22` for 5–8, `*2.6+22` after. Sky 1 is
  1:52 instead of 1:10.
- **HUD LAYOUT.** The bars and "TO BEACON" moved into the LEFT column under the level chip; the
  centre of the sky is now one small timer chip. Ring labels moved BELOW the ring, clash box
  130×54 px, reticle is a no-go zone, and only the two HUD corners suppress them.
- **RETICLE** is four corner brackets with a clear hole; the ring's swirl/glow sprites are now
  *inside* the torus (2.05 / 2.5 vs the old 2.7 / 3.4) so you can see through it.
- **PERFECT RULE** measures velocity against the down-course unit vector shared with the prompt,
  so the prompt can never lie.
- **Gate pass flash** cut from +0.50 to +0.16 glow opacity and the burst/shock moved off the
  player. Wisp and mine materials lit (they were 0x2e1a3c / 0x2a2230 — black holes).
- Launch isle 7.5 m → 5.4 m radius so its flat top is not the bottom 45 % of the start frame.
- Added `window.DBG.pick(x,y)` (screen-space raycast with vertex-colour readout) — that is how
  the crumble NaN was found.

## Verified with shot.mjs (zero console errors in every run)
Start card · sky select (`#all`, all 12) · establishing shot · hooked swing with the anchor in
frame · gate thread · win panel (3 stars, NEXT loads sky 2) · lose · PAUSED card · SKY RUN
endless · autopilot beats sky 1 in 15 s · skies 5 / 10 / 12.

## Still weak (honest — R12 starts here)
- **The player is still the least readable thing in a busy frame.** Bigger and better lit, but
  with no outline pass. A backface/silhouette outline is still the right fix and nobody has done it.
- **Sky 1 is still a 15-second sprint for anyone who knows what they are doing.** The course
  length is fine for a beginner and trivial for a good one; there is no difficulty *within* a sky.
- **Difficulty is still "more traps of the same kind".** No sky changes the RULES (one ring only,
  no glide, a moving beacon, a headwind the whole way). That is the biggest content gap left.
- **The void frames are still dark and empty.** When you are off the course the bottom two
  thirds of the frame is a flat blue-brown wash; the cloud sea is still 46 flat sprites.
- **No touch controls**; aim assist is mouse-only.
- **Endless SKY RUN has no unlock ladder** — the ranks are printed but nothing is saved per rank.
- **The autopilot is still a weak test proxy**: it 3-stars sky 1 without ever missing, so it
  proves the levels are beatable and nothing about whether they are fun.
- **Sound is thin.** There are ~20 one-shot tones but no swing whoosh tied to speed, no music
  duck on the win panel, and the wind bed never changes character between skies.
