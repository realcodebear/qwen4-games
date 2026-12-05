# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast at a marked target, watch the shadow
approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron. Land it -> it thrashes in the net on the
deck while the weigh-in card pays out. 17 trips, 12 species, endless Moonlight Session.

## Rounds 1-6 (compressed)
- **R1 feel:** rod with a real reel + bend, per-state camera, readable fight, line durability,
  guaranteed biter, slow-mo catch.
- **R2 art:** procedural sky, rewritten water, bloom/grade, instanced trees, per-species models.
- **R3 content:** 10 species incl. Old Boot junk, trips incl. ENDLESS, the HERON, WEED snags,
  trophy shelf, touch input.
- **R4 fun:** hookset graded PERFECT/GOOD/LATE, combo x3, THE RUN event, deep-water casting pays,
  real fish silhouettes, personal bests.
- **R5-6:** the duel became a real duel, hard camera cut on every state change, click-while-waiting
  is a TWITCH, a SHADOW meter, 3 lines per trip.

## Round 7 — art direction
Water shader rewritten, real golden-hour sun + rim light, camera glare pass, cabin/campfire/
shrubs/mist, pier dressed with planks and props, cameras pulled in.

## Round 8 — carried forward
Camera snap on hook, difficulty pass, lure choices, HUD console panel.

## Round 9 — readability of the fight
Fight heading solved from the camera (fish always shows its flank), fight lane clamped so the fish
never swims under the pier, the catch became a scene (leap into the net + close-up + card), surge
telegraph moved onto the fish, water sand rim narrowed, heron framing, procedural music pad +
tension drone, HUD goal words, fish tail pivot fixed.

## Round 10 (this round) — FULL PLAYTHROUGH POLISH
### The 10 worst problems, from ~35 screenshots of a whole trip
1. **The fights were 20-40 seconds long and the reel barely moved.** Reel speed was 1.45 m/s
   against a 8-13 m lane, so holding the button for the whole calm phase moved the bar half way.
   Trip 1 (90 s, 3 fish) was only winnable by a frame-perfect bot; a human lost every time.
2. **The hooked fish was bleached white.** emissive = species colour at 0.30 + a 1.3-2.1 intensity
   point light + a bright glow pool turned every species into the same pale ghost shark.
3. **The cast had a target you could not see.** The aim preview was a chain of fat opaque cream
   balls that lofted off the top of the screen, and the landing ring was a faint 1.5 m ellipse
   that dissolved into bright water. Nothing told you how far away you were throwing.
4. **The STRIKE camera stood next to the lure on the water.** It ended up beside the pier lamp:
   no angler, no rod, no pier — three quarters empty water and a floating "!".
5. **The fight console was a black rectangle** with an empty tension strip (no red zone, no
   numbers) and two 10 px bars. It covered the pier and told you almost nothing.
6. **Popups landed on the fish and on each other.** "RUN!" printed in dim grey over the fish;
   "NEW LAKE RECORD!" and "+247" printed on top of one another as unreadable mush.
7. **The heron was still a cropped speck.** It swooped in from 38 m out at 13 m altitude for four
   seconds with no camera reaction, so the threat you must click was a grey pixel in the corner.
8. **Storm and Dawn were broken grades.** Storm showed a white sun disc in a grey sky and drew the
   rain as long white lens scratches over near-black water; Dawn fogged the entire far forest into
   white paper trees.
9. **The far shore was a picket fence** of identically sized fir cones in a uniform ring.
10. **No payoff framing.** The win panel sat on top of the angler, the trophy close-up camera cut
    away the instant the fish hit the net, and the level cards clipped their titles under the lock.

### What I changed
- **Fight pacing rebuilt**: reel 1.45 -> 2.85 m/s, lane 8-13 m -> 6.5-10 m, surge peel and run peel
  cut, calm drift cut. A fish now lands in ~5-8 s; trip 1 is comfortably winnable and the bot
  finishes it with time to spare.
- **Fish colour restored**: emissive 0.30 -> 0.07, fight light 1.3+0.8/size -> 0.42+0.22/size, glow
  pool opacity cut by a third, and the fish rides 0.30 m instead of 0.44 m so it sits IN the water.
- **Cast target is now a real target**: 16 small additive pucks on a clamped low arc, a painted
  hard-edged ring (dark stroke + bright annulus + ticks) that scales with power, a second pulsing
  deep-water ring, and a distance label ("21 m") pinned over the landing point.
- **STRIKE camera rebuilt** on the same shoulder anchor as the wait, punched in — angler, rod,
  line and plunging bobber with the "!" are all in one frame.
- **Fight console redesigned**: narrower, labelled LINE TENSION gauge with a hatched red danger
  zone at 78-100 %, minimum fill so the bar is never "empty", REEL/LINE bars with % readouts and a
  landing marker.
- **Popups**: opaque plate, brighter type, pushed clear of the centre lane, and collision-tested
  so they stack downward instead of overprinting. Max 3 on screen.
- **Heron**: swoops in low (24 m -> 9 m, 7.5 m -> 3.4 m altitude) in 3.2 s, is 1.55x bigger, and
  the hunting camera now reacts to the approach, not just the hover.
- **Storm**: no visible sun disc (new per-weather `uSunDisc` uniform), rain 260 short blue-grey
  streaks that shorten near the lens, water lifted out of asphalt black. **Dawn**: warmer palette,
  fog pushed BEHIND the treeline so the forest is green again.
- **Trees**: grove/clearing density field plus a 34 % broadleaf crown variant — the shore is a
  forest, not a fence.
- **Payoff**: the trophy close-up camera HOLDS while the fish thrashes on the net, the win fires
  three waves of confetti + shake, and win/lose get their own camera that looks out over the lake
  with the panel pushed to one side so the angler stays in shot. `endLevel` now clears the other
  panel and any stale popups.
- **Fish shadows** are size-clamped, opacity-capped and faded within 7 m of the lens — the feeding
  frenzy used to paint the foreground with five-metre brown blobs.
- **Level select**: titles no longer run under the lock icon, and the next trip shows what it
  unlocks and how many stars it costs.

Verified: zero console errors loading all 17 trips, casting, striking, fighting, landing, the
card, frenzies, weed/log snags, the heron and every palette; 60 fps measured in play; a full
autoplay of trip 1 wins with ~50 s left.

## Still weak (start next round here)
- **The wait phase is still the driest 5-10 seconds.** Casting finally has a target, but nothing
  else happens while you watch the bobber: no wind, no drifting rises to twitch toward, no
  shrinking bite window on the late trips.
- **No trip introduces a genuinely NEW mechanic** — the flags (heron/weeds/driftwood/frenzy) are
  switches on the same loop, not new verbs.
- **The fight is still one verb.** Hold / let go / tap. No reel-speed gear, no rod-pressure
  minigame, no fish-type behaviour (a pike should jerk, a sturgeon should dredge).
- **Hooked fish still read pale in bright water.** Better, but a bluegill is still lighter than it
  should be; the fix is a species-aware rim light or a darkening water patch under the fish.
- **The water mid-distance still flattens** to a uniform band at some angles, and the storm has a
  hard-edged pale smear where the horizon reflection meets the body colour.
- **No music melody** — the pad is still a drone; no percussion, no per-trip theme.
- **No stats / records screen.** Personal bests exist in the journal but there is nothing to chase.
- **The angler is still static**: no cast recoil, no lean into a fight, no reaction to a steal.
- **The weigh-in card is text only** — no portrait of the fish, no size comparison.
- **Star thresholds are still untuned** for the late trips; nobody has traced 15-17 for 3 stars.
