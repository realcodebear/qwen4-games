# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast at a marked target, watch the shadow
approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron, chum your own line. Land it -> it thrashes
in the net while the weigh-in card pays out. 21 trips, 15 species, 5 lures, endless session.

## Rounds 1-15 (compressed)
- **R1 feel:** rod with a real reel + bend, per-state camera, readable fight, line durability,
  guaranteed biter, slow-mo catch. **R2 art:** procedural sky, water, bloom/grade, instanced
  trees, per-species models. **R3 content:** trips incl. ENDLESS, the HERON, WEED snags, trophy
  shelf, touch input. **R4 fun:** hookset graded PERFECT/GOOD/LATE, combo, THE RUN, deep-water
  casts pay, real silhouettes, personal bests.
- **R5-6:** the duel became a real duel, hard camera cut per state, click-while-waiting is a
  TWITCH, a SHADOW meter, 3 lines per trip. **R7 art:** water shader, golden-hour sun + rim
  light, glare pass, cabin/campfire/shrubs/mist, pier props. **R8:** camera snap on hook,
  difficulty pass, lure choices, HUD console.
- **R9:** fight heading from the camera, lane clamped off the pier, the catch became a scene,
  surge telegraph, heron framing, music pad. **R10:** fight pacing, cast target made real,
  STRIKE camera, fight console with red zone, popup stacking, level-select polish.
- **R11 bugs/camera:** fish kept out of the pier/lens, hookset ring, LINES row, surges take line
  even when released. **R12 art direction:** water shader rewritten, all palettes repainted,
  fish rebuilt with painted skin maps + fin membranes + eyes, hairline line, forest wall.
- **R13 content:** Mirror Carp DIVES, Mud Lurker AMBUSHES, Glass Darter, CHUM (E), RISING WATER
  bonus, the DIVE that inverts the duel, `set` goal type, trips 18-21.
- **R14 goals/readability:** BONUS objective on every trip (+400, saved), visible rises, duel
  camera re-centred, angler repainted rust, level select rebuilt, HUD spacing.
- **R15 polish:** angler rebuilt as a person (arms/legs/hat/face), the fight camera became a
  FIXED anchor so the angler is never lost, the tension gauge was rewritten (scale on the
  TRACK + needle + live number), the level-select grid got the spare pixels, the trophy
  close-up moved side-on, `#demo` actually plays, ENTER works on every panel.

## Round 16 (this round) — BUGS, CONTROLS, CAMERA, GAME FEEL
### The 10 worst problems, seen in screenshots (title, select, ready, aim, charge, cast,
### wait x4, bite, fight x4, run, land-leap, trophy flop x3, weigh-in card, trip 16, 40 s bot runs)
1. **A hard crash during every fight.** My own R16 edit introduced `S.size` inside
   `updateFish` where only `SPECIES[f.sp]` exists: `ReferenceError: S is not defined` fired
   every frame from the moment a fish was hooked, which froze the state machine, killed the
   HUD and stopped the camera. Found only because the bot run prints page errors.
2. **You could not see the fish you were dueling.** The hooked fish sat under an opaque water
   surface with a 0.38-opacity silhouette; at 8-12 m the duel was played entirely blind on a
   bar. There was no wake, no churn and no tell on the surface.
3. **The first ten seconds showed nothing to aim at.** The target ring, the arc dots and the
   metre label all appeared only AFTER the mouse went down. Before that: an empty lake, an
   angler with his back to you and no idea what the mouse was for.
4. **The ready camera stood 3.3 m behind the angler at chest height.** His back filled a third
   of the frame and hid the exact water you were about to cast into.
5. **Popup soup in the top right.** Combo chip + "NEW LAKE RECORD!" + "+190" + the weigh-in
   card + the LINES row all occupied the same 400x250 px, unreadable and fighting each other.
6. **The tension number was unreadable.** "46" and "81 !!" were bare dark text printed on top
   of a bright green-to-red gradient — the single most-read number in the game was invisible.
7. **There was no landing net in the reward shot.** The prop existed but was a 34 cm hoop 60 cm
   behind the angler, at the wrong world position; the fish landed on bare planks in front of
   a blown-out sun glare, which is why every trophy shot read as "green banana on decking".
8. **Ripples blew out into a 300 px white crescent.** `fishWake` was a pure-white ADDITIVE
   ring at 0.55 opacity growing to 1.18x its radius; one cast splash painted a hard white
   hook shape across the lower right of the frame.
9. **The fight camera still lost the angler.** A 32 % pier blend at fov 48 pushed him off the
   LEFT edge of most duels, so half the fights were framed on an empty pier again.
10. **The wind-up rod was a flagpole.** With the wider camera, ROD_BACK 0.55 rad stood the
    2.3 m rod almost vertical out of the top of the frame while charging.

### What I changed
- **Fixed the crash** (`SPECIES[f.sp]` in the hooked-fish wake) and added `window.DBG`
  (`auto/st/cast/hook/levels`) so shot.mjs can drive a real trip: `auto:<ms>,<level>,<every>`
  now walks a level end to end and prints the state every 1.5 s. That is how the crash was caught.
- **The fight is now readable.** A hooked fish emits a foam wake 16x/s, its surface silhouette
  is forced to 0.60 opacity and 1.5x scale for the whole duel, and it rides at +0.17 instead of
  +0.30 so its belly stays wet instead of hovering.
- **The aim guide is always on.** In `ready` a dim ghost target ring sits on the water 15 m out
  and slides with the mouse; charging tightens it (4 m annulus instead of a 9 m smudge),
  brightens it to 0.85-1.0 and adds the arc + metre label.
- **Ready/charge camera** pulled back over the right shoulder (3.05, 3.05, 52.2 / fov 58) —
  the angler now sits on the left third and the whole casting lane is open.
- **Popups** are capped at two and moved to a fixed lane on the LEFT third (x 190-470), clear
  of the top chips, the card and the console.
- **Gauge number** now rides in a dark pill with an amber border; the bar is 2 px taller.
- **A real landing net** on the deck at the exact world point the fish lands: rubber rim,
  a nearly transparent mesh bag (an opaque one HID the fish), a shaft and a grip lying back
  along the planks. Both trophy cameras raised and eased back (fov 38).
- **Ripples** are soft blue-white at 0.30 opacity growing 0.82x, and the fight churn is tinted.
- **Fight camera** looks 44 % at the pier at fov 53: angler, rod, line and fish in one frame.
- **ROD_BACK 0.55 -> 0.30.** The ghost ring also had to be lifted 0.34 m off the mean water
  surface and warmed to cream — at the mean level the 0.3 m swell swallowed it completely
  when you aimed straight down the lake, which is the DEFAULT aim.

### Still weak (start next round here)
- **The leap camera is the worst shot in the game.** The landed fish arcs over the angler's
  HEAD as a blown-out white blob against the sun. It needs its own framing that keeps the sun
  behind the lens and the pier in the bottom of the frame.
- **The trophy fish is still washed out.** Facing the low sun it renders as a silver pancake;
  the species colour is gone. Needs a fill light or a less specular skin on the net shot.
- **The wait is still one button.** No wind drift, no way to steer the lure toward a rise;
  5-8 s of nothing with a 6 px bobber in the middle of the frame.
- **The hint line goes stale.** "DEEP WATER — trophy species bite out here" survives from the
  charge into the wait, because `update._deepHint` is only written in the charge branch.
- **No per-species fight personalities.** Every fish runs the same surge/run/dive script.
- **The HUD top row is still four disconnected chips** with dead space in the timer.
- **The level-select cards are cramped** and the last visible row is cut mid-card.
- **Star thresholds have never been traced** for trips 18-21 and the +400 bonus shifts them.
- **No records/stats screen**; the rise leaper is still a dark ellipsoid.
