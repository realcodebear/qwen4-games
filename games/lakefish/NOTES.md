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
Fight heading solved from the camera (fish shows its flank), fight lane clamped so the fish
never swims under the pier, the catch became a scene (leap + close-up + card), surge telegraph
moved onto the fish, heron framing, procedural music pad + tension drone, HUD goal words.

## Round 10 — full playthrough polish
Fight pacing rebuilt (fish lands in 5-8 s), fish colour pass #1, cast target made real (arc,
rings, distance label), STRIKE camera rebuilt on the pier, fight console redesigned with red
zone, popups collision-stacked, heron swoops low, storm/dawn grades fixed, forest density,
payoff framing (trophy camera holds, win looks over the lake), fish shadows clamped, level
select polish.

## Round 11 (this round) — bugs, camera and first-10-seconds feel
### The 10 worst problems seen this round (~25 screenshots through charge/cast/wait/strike/
### fight/catch/card/win)
1. **Wandering fish swam through the pier and past the camera** — a fish 2 m from the lens
   filled the whole screen mid-fight and mid-trophy. This was the ugliest bug in the game.
2. **The hooked fish was still a bleached ghost.** R10's emissive pass was not enough: in full
   sun a pale species colour + additive white glow pool + point light turned every fish into
   the same pale blob.
3. **The fight camera was too far away.** The fish was a 5 % smudge on the right of a wall of
   pier; the angler hid behind the lamp.
4. **The fight was visually static.** The fish barely moved unless you reeled; letting go made
   the water look dead, and a surge did not even take line if you released.
5. **The STRIKE prompt sat at the top of the screen**, far from the tiny bobber it referred to,
   and there was no visible timer for the hookset window.
6. **The water had a purple stain** — the mid-distance sky reflection painted a magenta band
   across the whole lake at day/dawn angles.
7. **The trophy/close-up moments could be blocked by the same wandering-fish bug** (a grey ball
   on the rod tip was a fish nose-first in front of the trophy camera).
8. **The "LINES ♦♦♦" HUD row was unreadable** — small red diamonds nobody can parse at a glance.
9. **Popups washed out** against the bright horizon ("GOOD HOOKSET +35" was near-invisible).
10. **The charge rod wind-up (ROD_BACK 0.95) speared straight through the HUD chips**, and the
    aim dots were desaturated grey-white bubbles.

### What I changed
- **Fish keep out of the dock and the lens** (wander now steers away within 10 m of the pier
  and 7 m of the camera). This single fix removed the giant-fish-in-your-face bug everywhere.
- **Hooked-fish colour fixed for real**: hook multiplies every material colour by 0.55 (restored
  on land AND on snap), emissive = darkened species hue at 0.35, hook light cut to a third, and
  the additive white glow pool became a **dark shadow pool** under the fish (red-hot during the
  wind-up telegraph) — the fish now reads as a silhouette against bright water.
- **Fight camera punched in** (back 4.6->3.35, fov 44->39, look 86 % on the fish) with a subtle
  reel vibration in the lens while reeling. The fish is now the subject of the frame.
- **Fight motion**: wider side arcs + thrash wobble while reeling; **a surge now takes line even
  if you let go** (the old code only lost line while holding or running).
- **Strike is now a shape you watch**: a ring on the water shrinks onto the bobber and blinks
  red in the last third of the window, and the STRIKE! label is projected next to the bobber
  instead of parked at the top of the screen. The bite camera also punches in closer.
- **Water**: sky reflection is bled 45 % toward the deep water colour, cool-tinted, and the
  mirror term is capped at 0.44 (was 0.66) — the purple band is gone; the lake stays a lake.
- **LINES LEFT** now shows 🎣 icons (filled/dimmed) instead of red diamonds.
- **Popup plates** are near-opaque with an amber border; hookset popups are readable anywhere.
- **Rod wind-up clamped** (ROD_BACK 0.95->0.55, no HUD skewer), aim dots are warm amber.
- Hooked-fish duel scale 1.5->1.28 and the leap animation matches, so the fish stops being a
  screen-filling blob at the catch.

Verified: zero console errors on load, #all load, a bot autoplay through cast/strike/fight/
catch/card/win, charge, strike, fight, trophy and win panel all screenshotted and reviewed.

## Still weak (start next round here)
- **The wait phase is still the driest beat.** The shadow closes and the SHADOW meter fills,
  but there is no wind, no drifting rises to twitch toward, no shrinking bite window on late
  trips. This is now the single biggest fun gap.
- **No trip introduces a genuinely NEW mechanic** — heron/weeds/driftwood/frenzy are switches on
  the same loop, not new verbs. No gear, no minigame, no species behaviour (pike should jerk).
- **Fish still read blue-grey in bright water.** Better, but the bellies are pale; a species-
  aware rim light or darker bellies would finish the job. Tail fins are flat grey paper.
- **The leap-to-the-net camera is very close and can crop the fish's head**; the flop reads as
  a blob for a few frames.
- **No music melody** — the pad is still a drone; no percussion, no per-trip theme.
- **No stats / records screen.** Personal bests exist in the journal but there is nothing to chase.
- **The angler is still static**: no cast recoil, no lean into a fight (arms pump only).
- **The weigh-in card is text only** — no portrait of the fish, no size comparison.
- **Star thresholds untuned** for trips 15-17; nobody has traced them for 3 stars.
- **Shore foam / beach water is still a big pale wash** at some angles (left of the pier).
