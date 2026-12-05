# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast at a marked target, watch the shadow
approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron, chum your own line. Land it -> it thrashes
in the net while the weigh-in card pays out. 21 trips, 15 species, 5 lures, endless session.

## Rounds 1-14 (compressed)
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
- **R14 goals/readability:** BONUS objective on every trip (+400, saved), visible rises
  (slick + big ring + leaping fish), duel camera re-centred, angler repainted rust, level
  select rebuilt as a scrolling flex column, HUD spacing.

## Round 15 (this round) — FULL PLAYTHROUGH POLISH
### The 10 worst problems, seen in screenshots (start, select, ready, charge, cast, wait,
### strike, fight x3, dive, snag, trophy close-up, win, lose, trip 21, 20 s bot run)
1. **The angler was the worst object in the game.** From the only camera you ever see him
   from (behind) he was a rust capsule with two olive slabs taped on: a flat back plate wider
   than his body, two horizontal strap slabs sticking out, no arms, no legs, egg head. He read
   as a pile of furniture and he is in EVERY frame of the fight.
2. **The duel camera lost the angler.** It was anchored to the lure direction, so every time
   the fish changed lane the camera swung and the angler left the frame entirely — half of the
   duels were framed on an empty pier.
3. **The power / tension gauge was unreadable.** The gradient was painted on the FILL, so at
   20 % it was green and at 90 % it was a full rainbow: the colour carried no information.
   There was no needle (the `#bartick` element existed but was never updated) and the value
   label sat outside a clipped container so it never rendered at all.
4. **Level select wasted the screen.** The grid got ~155 px of 720 because the lure row and
   the trophy shelf ate it; a card was always cut in half at the fold and the text was 8 px.
5. **The trophy close-up was a top-down blimp.** Camera 40° above the net, 2.5 m out: the fish
   filled a third of the frame as a featureless silver loaf, every fin hidden behind its own
   back, blown out by the sun.
6. **`#demo` did not demo anything.** It set `G.auto=true` but never started a trip, so the
   page just sat on the title screen. Any CI/harness run proved nothing.
7. **No keyboard entry point.** ENTER did nothing on the title, the select screen or the result
   panels, and the title screen never mentioned a key at all.
8. **The fight console's state word and the bar said the same thing twice** in two different
   colours with no visual link, and the surge/run/dive states recoloured the fill with inline
   styles that fought the gradient.
9. **Popups were dark plates with dark text** over dark trees ("GOOD HOOKSET +75" was nearly
   invisible at 20 m out).
10. **The start screen was a wall of prose** with no hint that a mouse, a space bar or any key
    would do anything.

### What I changed
- **Angler rebuilt as a person** (whole block rewritten): shoulders + collar, tapered flannel
  torso, wader bib and braces (two narrow strips instead of slabs — the crate is gone), belt +
  buckle, hip satchel, jointed arms (shoulder pivot -> upper arm -> elbow -> forearm -> cuff ->
  hand) that now actually reach the rod grip and pump while reeling, wader legs with knees,
  rounded boot toes, a neck, a shaped skull with a jaw, brows, nose and beard, and a brimmed
  hat with a band. `ARM_R_REST/ARM_L_REST` drive the reel pump.
- **Fight camera is now a FIXED anchor** on the right of the pier (px*3.55, y 3.05, z PIERZ+4.55,
  fov 48) looking at a 32 % blend of fish and pier. The angler, the bent rod, the line, the fish
  and the sunset are in every duel frame regardless of which lane the fish runs to.
- **Gauge rewritten:** the scale is painted on the TRACK (`#barscale`, always readable), the fill
  is a translucent wash that tints by verb (`hot` = surge, `cool` = run/dive), a glowing white
  **needle** tracks the value, and a live **number** is printed on the bar (`MAX` / `!!` at the
  red line). One `setBar(pct,hot)` writes all of it; the inline gradient overrides are gone.
- **Level select:** panel 860 -> 1000 px and shorter, the trophy shelf moved UNDER the Back
  button, cards 158 -> 215 px minimum (3 readable columns), goal text 8 -> 9 px, grid keeps
  every spare pixel (min-height 180).
- **Trophy close-up** is side-on at net height and pulled back (3.15 m, fov 40) — the fish reads
  as a fish, not a blimp, and the net and the deck are in shot.
- **`#demo` starts trip 1** so an unattended run actually plays.
- **ENTER** starts / advances from the title, the trip list, the win panel and the lose panel;
  SPACE on the title also casts off. A key legend line sits under CAST OFF.

Verified with shot.mjs: zero console errors on load, `#all`, trips 1 / 8 / 21, level select,
charge (needle), cast, wait + shadow meter, strike, fight, surge/run bar tint, trophy card,
win panel, lose panel, and a 20 s `#demo` bot run.

### Still weak (start next round here)
- **The weigh-in card is still text only** — no fish portrait, no size-vs-record bar. The
  3-D hero shot and the flat card do not talk to each other.
- **The wait is still one button.** No wind drift, no way to steer the lure toward a rise;
  the rises are visible now but you still cannot swim your lure to them.
- **No per-species fight personalities.** Every fish still runs the same surge/run/dive script
  with different numbers; a pike that only surges in bursts and a carp that feints are the
  obvious depth pass.
- **Star thresholds have never been traced** for trips 18-21 and the +400 bonus shifts them.
- **The rise leaper is still a dark ellipsoid**, not a fish shape.
- **Fish colour at distance** is still washed out for the darkest species (Mud Lurker).
- **No records/stats screen** (totals, best trip, completion %) outside the select shelf.
- **No music melody**; the pad is a drone shared by every trip.
- **The HUD top row is still four disconnected chips**; a single unified console would read
  better and free space for the bonus line.
