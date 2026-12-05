# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast at a marked target, watch the shadow
approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron, chum your own line. Land it -> it thrashes
in the net while the weigh-in card pays out. 21 trips, 15 species, 5 lures, endless session.

## Rounds 1-12 (compressed)
- **R1 feel:** rod with a real reel + bend, per-state camera, readable fight, line durability,
  guaranteed biter, slow-mo catch. **R2 art:** procedural sky, water, bloom/grade, instanced
  trees, per-species models. **R3 content:** 10 species incl. Old Boot, trips incl. ENDLESS,
  the HERON, WEED snags, trophy shelf, touch input.
- **R4 fun:** hookset graded PERFECT/GOOD/LATE, combo, THE RUN event, deep-water casting pays,
  real fish silhouettes, personal bests. **R5-6:** the duel became a real duel, hard camera
  cut per state, click-while-waiting is a TWITCH, a SHADOW meter, 3 lines per trip.
- **R7 art:** water shader, golden-hour sun + rim light, glare pass, cabin/campfire/shrubs/mist,
  pier props. **R8:** camera snap on hook, difficulty pass, lure choices, HUD console.
- **R9:** fight heading solved from the camera, fight lane clamped off the pier, the catch became
  a scene (leap + close-up + card), surge telegraph, heron framing, music pad.
- **R10 full playthrough polish:** fight pacing, cast target made real, STRIKE camera, fight
  console with red zone, popups collision-stacked, payoff framing, level-select polish.
- **R11 bugs/camera/first-10-seconds:** fish kept out of the pier/lens, hookset shrinking ring,
  LINES row restyled, rod wind-up clamped, surges take line even when released.
- **R12 art direction:** water shader rewritten (ripple normals, real sky reflection, glitter,
  sun pillar), all five palettes repainted as photographed light, fish rebuilt with painted skin
  maps + real fin membranes + eyes, hairline fishing line, duel camera punched in, dark lamp by
  day, a 150-tree forest wall, compact STRIKE plate.

## Round 13 (this round) — NEW CONTENT PASS
### The 10 worst problems I saw (screenshots: start, level select, R13 trips, wait, chum,
### lurker, dive, fight HUD, win, regression on trips 1 and 16)
1. **The wait phase was dead air** — you cast, you stare at a bobber, something arrives. The
   lake had no life on the surface and nothing for the player to READ.
2. **No trip had ever added a new verb.** Heron / weeds / driftwood / frenzy are switches on one
   loop; the duel had exactly two rules (release on surge, tap on weed).
3. **Every fish fought the same fight.** 12 species, one tension bar.
4. **No resource decisions.** Once a cast was out there was nothing to spend.
5. **The chum/bait idea the whole fantasy rests on was missing entirely.**
6. **Goals were only ever counts, species or points** — no compound objectives.
7. **Only 17 trips and the last three reused the same hazard mix.**
8. **The trophy shelf claimed 12 species and the game had 12 near-identical models.**
9. **Nothing on screen told you the water was alive** (no rises, no slicks, no silt).
10. **An ambush predator is the one fish behaviour every angler game has and this had none.**

### What I added (all of it new content; every old trip/species/mechanic still works)
- **3 NEW SPECIES with their own verbs.** `Mirror Carp` (armoured, **dives**), `Mud Lurker`
  (**ambush**: it is already under your bobber when it lands, dead still, half-size hookset
  window, spooked by twitching), `Glass Darter` (tiny, near-invisible, constant bites).
  New skin markings: bronze mirror patches for the carp, mud mottling for the lurker.
- **NEW MECHANIC · CHUM (key E, 2-3 charges per trip, HUD row of bait dots).** Throw it on your
  own line: bite rush x1.8, trophies turn, junk comes too, a heron comes faster. A warm speckled
  slick + a cloud of sinking bait particles + ripples sit on the water for 15 s and every fish
  within 18 m gets a big pull bonus in `pickBiter`.
- **NEW MECHANIC · RISING WATER.** Ten pooled surface rises spawn all over the bay: a faint ring
  swells, then the fish breaks with white rings, a spray column and a glub. Land your lure within
  3.4 m as it breaks -> **RISING WATER**: +25 pts, 4 s of fast bites, the nearest fish charges
  your lure, the meter reads "THEY ARE RISING HERE". Half of all casts land beside a rise so the
  player learns to read it.
- **NEW MECHANIC · THE DIVE (inverts the duel).** Carp wind up (cyan telegraph ring, "taking
  soundings" hint), then drop and anchor: now HOLDING is correct but the line shreds while you
  pump. Rod slams down, the fish pitches nose-down and sinks, cyan edge wash from below, its own
  bar label and bar colour. Runs, surges and weed snags are untouched.
- **NEW WAIT BEHAVIOUR · AMBUSH.** `lurk` fish state: motionless, silt drifting off its flank,
  bold shadow, strikes at point-blank after 1.5-3.8 s with a 0.62x window; two twitches scare it.
- **NEW GOAL TYPE · `set`.** "Land ONE of each: Pike, Carp, Lurker", +150 for the first of each.
- **4 NEW TRIPS (18-21)** appended after the endless so no save index moves:
  18 Rising Water (day, rises + 3 chum), 19 The Lurkers (fog, 3 Mud Lurkers),
  20 Deep Soundings (storm, 5200 pts, 4 diving carp + driftwood),
  21 The Iron Hour (dawn finale, the three-species goal with every hazard).
- Level select now tags RISES / CHUM xN / LURKERS / DIVING FISH; start screen and the tip bar
  teach E and the rises; trophy shelf is 15 species.
- Debug hooks: `__lf.chum() .rise() .dive() .lurk() .cdbg() .rdbg() .gtxt()`.

Verified: zero console errors on load, `#all`, trips 1 / 16 / 18 / 19 / 20 / 21, chum throw,
rise bonus, lurk plant + spook, dive fight, and a 25 s auto-bot run.

### Still weak (start next round here)
- **The DIVE is only on one species.** Two of the four new trips use it; the OLD SILAS fight does
  not. Give the boss a dive + surge combo, and put a diving fish in trips 11/14/17 too.
- **The chum slick is subtle** (a warm sprite over bright water at 20 m). It should also darken
  the water underneath and pull a visible ring of fish in.
- **The rises are still small on screen.** A rise 30 m out is a 10 px ring; the player mostly
  learns the bonus from the HUD text rather than from the lake.
- **The wait is better but still one button.** No wind drift, no re-aim, no reason to move the
  lure other than chum.
- **Fish colour at distance** is still the R11 problem: a hooked fish 12 m out is a grey pebble
  (see the bluegill fight shot). Needs a species-aware rim light.
- **The angler is still a capsule with a ball head** — no face from behind, no cast recoil, no
  lean into the fight.
- **The weigh-in card is text only** — no portrait, no size comparison against the last fish.
- **No music melody**; the pad is still a drone, and the new trips have no theme of their own.
- **Star thresholds for trips 18-21 are estimates** — nobody has traced them for 3 stars.
- **No stats / records screen** to chase between trips.
