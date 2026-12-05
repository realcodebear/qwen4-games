# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast (distance decides WHAT bites), watch the
shadow approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron. Land it → combo, records, stars.
13 trips, 10 species, endless Moonlight Session.

## Rounds 1-4 (compressed)
- **R1 feel/camera:** rod with a real reel + bend, per-state camera, readable fight
  (calm→warn→surge), line durability instead of insta-snap, guaranteed biter, slow-mo catch.
- **R2 art:** procedural sky shader, rewritten water (swell + reflection + fresnel), bloom/grade
  post, instanced trees, shoreline dressing, per-species fish models, instrument-panel HUD.
- **R3 content:** 5 new species incl. Old Boot junk, 7 new trips incl. an ENDLESS session, the
  HERON enemy, WEED snags, fish fought in a near lane, trophy shelf, touch input.
- **R4 fun/depth:** water recoloured (it was orange sludge), wait camera over the angler, sky seam
  fixed, hookset reaction graded PERFECT/GOOD/LATE, combo ×3 multiplier, THE RUN event + a tiring
  phase, deep-water casting pays, fish shadows are real silhouettes, personal bests, new audio ids.

## Round 5 (compressed) — camera snap on hook, difficulty pass, lure choices
See git history; the file carried those forward.

## Round 6 — BUGS, CONTROLS, CAMERA, GAME FEEL (this round)
### The 10 worst problems, harshly, from 25 screenshots
1. **The duel lasted 1.5 seconds.** `d0` was 4.5-8 m and the reel ran 4.8-8 m/s, so a bluegill was
   in the net before the first surge could even telegraph. There was no game, only a click.
2. **The fight camera threw the angler out of frame.** It stood at a hardcoded (3.9, 3.35, 52.4)
   and looked at a point 16 % toward the pier; the rod entered from the corner and the fish was a
   dark pixel 10-20 m away. The "over-the-angler" comment in the code was a lie.
3. **The hooked fish was invisible.** The water shader is ~90 % opaque and the fish sat at the
   surface line, so it was drawn under the surface and read as a smudge. You could not tell what
   you were fighting for the whole duel.
4. **The line ran to the BOBBER, not the fish.** During the fight the bobber sat beside the fish
   and the line ended 1 m away from the thing you are reeling in — the whole rig looked detached.
5. **A stray click while waiting threw your line away.** `pointerDown` in `wait` called `reelIn()`.
   Panic-click one frame after a missed strike and you lose the cast with no warning.
6. **The wait was dead time.** The biter could be 40 m away and swim in for 10 s; the shadow was
   ~0.22 opacity and invisible; nothing on screen told you anything was happening.
7. **Popups landed on top of the HUD.** "NEW LAKE RECORD" rendered through the LINES row at the
   top of the screen; the control legend at the bottom was unreadable and sat under the power bar.
8. **The catch card was a ghost.** 94 % transparent over a bright sky, top-right, gone in 2.6 s —
   the payoff of a 30-second trip was the least readable thing on screen.
9. **There was almost nothing to fail.** Only the clock could beat you; a snapped line cost time
   and nothing else, so mistakes had no weight for the first 12 trips.
10. **The endless ramp never fired.** `stage = floor(G.timeLeft/45)` but the endless level has
    `time:0` and never decrements, so "THE NIGHT DEEPENS" was dead code since R3.

### What I changed
- **The duel is a duel now.** Lane 8-13 m + species size (`d0`), reel speed cut to
  `1.45-size*0.20` m/s, tiredness up to ×2.9 late, holding through a surge peels 2.1-3.4 m/s back,
  land at 2.4 m. A bluegill takes ~8 s, a sturgeon ~25 s, and every fight has an arc.
- **Anchored duel camera.** Stands behind the angler's right shoulder ON THE PIER AXIS and looks at
  a point 30 % back toward the dock: angler + bent rod + line + fish are always in one frame, it
  pushes in as the fish comes, and **every state change is now a hard cut** (pos, look and fov),
  so the first frame of a hookset is framed correctly instead of sliding.
- **The fish is legible.** It rides high at the surface, carries a pooled light sprite under it,
  glows in its own hue, and the line now runs to the FISH. The bobber is hidden once hooked.
- **Click while waiting = TWITCH**, not reel-in: a jerk of the lure with a pluck, ripples and a
  burst that pulls the biter in faster (and can spook it). Only **R** retrieves.
- **A biter always arrives.** If nothing suitable is within 24 m the lake spawns one 15-21 m out,
  so the shadow is always closing within a few seconds; the approach shadow is now bold, grows as
  it closes and throws spray.
- **SHADOW meter** under the LINES row: SHADOW ON THE WAY → SOMETHING IS COMING → IT IS AT THE
  LURE → STRIKE NOW!, so the wait has a goal you can watch fill.
- **Fail states everywhere:** 3 lines on every trip, a snapped line or a heron taking your fish
  costs one, running out ends the trip. HUD shows ♦♦♦ always.
- **HUD rebuilt:** hint text in a pill, popups clamped to a safe band (never over the chips),
  bigger tension/sub bars, the control legend only shows in the ready state, the card is opaque
  with a NEW RECORD banner and stays 3.4 s, the HUD hides behind the win/lose panel.
- **Casting reads:** reach 6-22 m (was 30 — the bobber was 8 px at full pull), the camera tilts up
  and back while charging so the wound-back rod never leaves the frame, the arc apex is flatter,
  the bobber is 30 % bigger.
- **Heron camera + night lighting:** it now uses the wait anchor pulled back and widened instead of
  aiming at the bobber/bird midpoint (which pushed the line off the bottom of the screen and
  cropped the bird); its feathers get an emissive lift so it is not a black blob at night.
- **Endless ramp fixed** with a real elapsed clock.

Verified: zero console errors; start → select → charge → cast → wait → strike → hookset → duel →
land → card → win panel all shot and read; 75 s of the autoplay bot won trip 3 clean.

## Still weak (start next round here)
- **The fight is still visually monotonous** — the fish thrashes in place; there is no dive, no
  head-shake, no moment where it bolts across the frame. The bar tells you more than the water does.
- **No lure/bait loadout and no unlocks** beyond stars. The meta is still thin.
- **The catch is a UI card, not a spectacle.** The leap is 1.4 s and then a panel; no netting
  moment, no close-up, no photo.
- **Star thresholds are badly tuned** — trip 3 was won at 1082 for 1 star out of [700,1150,1600].
  Several late trips are probably unwinnable at 3 stars; nobody has traced them.
- **The heron is still a paper bird** with no landing animation, and the weed snag prop is a
  handful of planes that reads as a green smudge.
- **The lake bed is a flat dark disc**; no god rays, no submerged logs, no shallows gradient.
- **Audio has no music and no per-palette bed**; the ambient loop is one noise file for everything.
- **The angler has no idle animation** beyond a bob, and the dock deck is 4 canvas stripes.
