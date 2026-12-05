# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast (distance decides WHAT bites), watch the
shadow approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron. Land it -> it thrashes in the net on the deck
while the weigh-in card pays out. 17 trips, 12 species, endless Moonlight Session.

## Rounds 1-6 (compressed)
- **R1 feel:** rod with a real reel + bend, per-state camera, readable fight (calm->warn->surge),
  line durability, guaranteed biter, slow-mo catch.
- **R2 art:** procedural sky, rewritten water, bloom/grade, instanced trees, per-species fish models.
- **R3 content:** 10 species incl. Old Boot junk, trips incl. ENDLESS, the HERON, WEED snags,
  trophy shelf, touch input.
- **R4 fun:** water recoloured, hookset graded PERFECT/GOOD/LATE, combo x3, THE RUN event,
  deep-water casting pays, fish shadows are real silhouettes, personal bests.
- **R5-6:** the duel became a real duel (near lane, slow reel, surges peel line back), a hard camera
  cut on every state change, the line runs to the FISH, click-while-waiting is a TWITCH, a SHADOW
  meter, 3 lines per trip.

## Round 7 — art direction (lighting, water, scenery, HUD)
Water shader rewritten (3-octave ripple normals, radial depth model, gated sunset reflection),
palettes re-based, real golden-hour sun + rim light, camera glare pass, cabin/campfire/shrubs/
mist added, pier dressed with a plank texture and props, fight readability (fish light, glow
dimmed), hills rebuilt, cameras pulled in.

## Round 8 — carried forward
Camera snap on hook, difficulty pass, lure choices, HUD console panel.

## Round 9 (this round) — READABILITY OF THE FIGHT, THE PAYOFF, AND A VOICE
### The 10 worst problems, harshly, from ~30 screenshots
1. **The hooked fish was a nose-on ball.** The heading was solved as "away from the pier", and the
   camera sits behind the angler looking out along that same axis — so every fight showed the
   fish's snout: a green or tan sphere with one eye. The core 20 seconds were unreadable.
2. **The fish swam under the pier.** `dist` clamped to 0, so as the fight was won the fish slid
   behind the deck and vanished; the last third of every fight happened inside geometry.
3. **The reward moment had no fish in it.** The leap arced into the sky, the LINE stayed tied to a
   bobber sitting in the water 10 m away, and then a card appeared over a close-up of the angler.
4. **The surge telegraph was a full-screen red wash.** At opacity 1 the red vignette turned the
   whole lake maroon — in the storm trip the entire frame read as a broken colour grade.
5. **The foreground water was milk.** `smoothstep(41,50,r)*0.55` mixed sandy bottom into every
   near-camera pixel, so the bottom 40 % of every frame was a pale grey-teal wash.
6. **The storm palette was grey ice.** Bright reflection colour + big whitecaps made the lake look
   like frozen concrete; nothing about it said "storm".
7. **The heron was a half-bird in the corner.** The camera blended only 28 % toward it, so the
   threat you must react to was cropped by the top-left edge.
8. **No music, no tension.** One noise loop for every palette; the fight had clicks and splashes
   but nothing that told you how close the line was to snapping.
9. **HUD gaps.** The control legend was clipped by the bottom edge; the goal chip showed only
   "0/3 fish" with no words, so a new player did not know what the trip wanted.
10. **The fish model's tail was detached** — the caudal pivot sat outside the body, so on the deck
    (and in slow fight frames) the tail floated as a separate triangle.

### What I changed
- **Fight heading solved from the CAMERA every frame**: the fish always presents its flank to the
  lens (+/-0.34-0.46 rad wag), 1.5x scale, riding 0.44 m high. The fight now reads as a fish.
- **Fight lane clamped to 4.6 m** and the landing fires at 4.7 m: the fish can never hide under
  the pier again; the camera was raised and pulled back to match.
- **The catch is now a scene, not a card.** The leap arcs into the LANDING NET on the deck, the
  line follows the fish, it hits the planks with a squash + spray + shake + hit-stop, then a
  1.15 s close-up camera holds on the fish thrashing while the card pays out, and the fish STAYS
  on the net for 3.4 s (cleared on the next cast). Gold confetti bursts on every clean catch.
- **Surge overlay is an edge-only vignette** (transparent to 68 %, alpha .34/.72) and the
  telegraph moved onto the FISH: a red ring ripples out under it and its pool of light and point
  light turn red during the wind-up.
- **Water:** the sand term is now a narrow mottled rim (44.5->49.6, 0.55 strength, noise-modulated)
  instead of a full-foreground wash, plus two octaves of large-scale colour patches so the sheet
  is not one flat gradient. Storm reflection darkened to 0x7f8b98 and the whitecaps reduced.
- **Heron framing:** the hunting camera swings 50 % toward the bird at 64 deg fov from higher up,
  and it hovers 4.2 m past the bobber instead of 5.5 — the bird and the SHOO banner share a frame.
- **Audio:** a procedural three-voice pad (detuned saw/triangle through a drifting lowpass,
  re-voiced on a chord every 7.5 s, dropped an octave at night) started per trip, plus a fight
  TENSION drone whose pitch, filter and level track line tension, killed on every state change.
- **HUD:** the goal chip now carries the goal in words under the counter; the control legend is a
  centred pill that no longer touches the screen edge.
- **Fish tail pivot moved onto the body.**

Verified: zero console errors on load, cast, wait, strike, fight, land, card, win, lose, heron,
storm and night trips; a 22 s autoplay run stayed in error-free play.

## Still weak (start next round here)
- **The cast is still a power bar with no target.** There is nothing to aim AT: no drifting rises,
  no weed gaps, no wind on the later trips. The wait phase is the least interactive 20 seconds of
  the loop — adding cast targets (a glowing ring that pays bonus + a guaranteed biter) is the
  single biggest remaining fun win.
- **Difficulty is still mostly the timer.** Species lists and flags change, but no trip introduces
  a genuinely NEW mechanic (wind, a spooked school, a moving boat, a shrinking bite window).
- **The water is better but still quiet**: no god rays, no submerged logs or visible weed beds, and
  the mid-distance still flattens to a uniform band at some angles.
- **The far shore is still a repeating cone picket fence** with one cabin + fire as the only
  focal points.
- **Progression is thin**: stars, lures and a species journal, but no per-trip medals, no stats
  screen, no "next unlock" progress on the level cards.
- **The angler has no idle animation** beyond a bob and an arm pump; no cast recoil, no lean into
  a fight, no reaction when the heron steals.
- **Star thresholds are still untuned** and nobody has traced the late trips for 3-star feasibility.
- **The music pad is a bare drone** — no melody, no percussion, no per-palette variation beyond
  transposition; it can get monotonous over a 3-minute trip.
- **Popups can land on top of the fish** (the RUN! banner sat over the fish in the last shot).
- **No records screen** — personal bests exist in the journal but there is no way to chase them.
