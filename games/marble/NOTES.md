# Marble Labyrinth — iteration notes

## Round 11 (game feel, the vise, and a bot that can finally win)

### The 10 worst things I could see at the start of the round
1. **The first ten seconds felt like pushing a piano.** Measured: after 300 ms of
   held D the marble was at 1.2 u/s and needed ~2 s to reach useful speed. Every
   board opened with two seconds of nothing happening.
2. **The score box was still an unexplained number** (open since round 9). It sat
   under the timer reading `SCORE 2,011` and ticked down with nothing on screen
   saying what it was or what drains it.
3. **The win panel dropped all three medals at once**, so the medal chase — the
   reason to press Replay — had no moment.
4. **The bench was frozen scenery.** A crash shook the camera and nothing else in
   the room acknowledged it; the pencil, rule and board stack stayed debris.
5. **No new mechanic since round 10's mirror**, and the catalogue stopped at 46.
6. **The mirror pane was the loudest thing on the plate** — full-saturation
   violet with a hard white horizon, fighting the cup for attention.
7. **`shot.mjs`'s BFS bot could not win a single board** in any round (7 drops,
   no cup, on board 1), so "every board is solvable" had never once been tested
   by anything other than argument.
8. **The bot floored the tilt at every waypoint**, so it sailed straight through
   holes — the drops were the bot's fault as much as the game's.
9. **With 48 boards a 1024 px window solved to a 56 px card** and the full-size
   name rule (`overflow-wrap:anywhere`) broke every title mid-word
   ("Quagmi/re", "Tursty/le").
10. **`ez = cellX(mv.az)`** in the mover builder — harmless while every ram in
    the game travelled horizontally, wrong the moment one ran vertically.

### What changed
**NEW MECHANIC — the vise** (`vices:[{x,z,dir,open,close,w,h,speed,phase}]`). A
ram wanders; a vise bites. Two iron jaws ride one brass screw down a lane and
clamp shut *together*, on one shared clock (`sync`), until nothing fits through.
Built on top of the mover system, so collision, the shove, shadows and the rail
all come for free. A jaw that snaps shut clanks, throws dust, shakes the camera
and rattles the bench. The trick in the design is the geometry: with a five-cell
gap and 1.0-wide jaws, `close:0.8` leaves a 0.6 gap (a 0.78 marble cannot pass)
and `open:1.9` leaves 3.2 — so the door is genuinely a door, on a timetable.

**Two new boards, both open from the grid (48 boards, no locks).**
- **47 The Vise** — two shelves, one jawed door in each, both gems in the band
  between them: wait, cross, collect, wait, cross.
- **48 Pressed Glass** — the same two doors, faster and out of phase, and the
  middle band is paved with mirror glass across the whole gap, so the room you
  are locked in is also the room with your hands reversed. Four corner gems,
  sealed cup.

**Physics re-tuned for response, not for speed.** Drive 38 → 57, rolling drag
0.55 → 0.95, tilt ramp 26 → 34. The *top* speed on every surface is within 13%
of what it was (wood 12.5 → 10.9; ice, mud, mirror and current drags all scaled
with the drive so their terminal speeds are unchanged) but the marble now hits
3.0 u/s in 300 ms instead of 1.2, and crosses the board in about the same time.
Measured on board 1 with `keydown:KeyD`: v = 3.0 / 5.4 / 7.2 at 0.3 / 0.7 / 1.1 s.

**The bench reacts.** `rattleDesk()` registers the pencil, the brass rule, the
spare-board stack and the marble rack; a fall, a heavy wall knock, a cup or a
vise bite sends a decaying ripple through all of them.

**Score explained.** The row is `RUN SCORE` now with the whole economy printed
under it: −16 per second · +220 a gem · −70 per drop · +450 no drops.

**Medals land one at a time** on the win panel (0.42 s, +0.26 s each) with a
click per medal, and the panel can no longer print `time 0.00 · best 0.00`.

**Level grid** now switches to the small-type layout for any card under 84 px, so
names wrap at spaces instead of mid-word. Re-shot at 1280x720 (4 rows, mech
labels) and 1024x700 (3 rows of 16, nothing clipped).

### Verified with shot.mjs
- `window.__M.sweep()` — **48 boards, 0 errors**; no console errors on any shot.
- **Board 47 autopilot-won in 18.09 s, 0 drops** — the first board any bot has
  ever finished in this game. That needed two `shot.mjs` fixes: the bot now
  coasts instead of flooring the tilt when it is already arriving fast, and it
  *waits* when wedged (a timed door needs patience, not shoving).
- Win panel, pause panel, boards 1 / 4 / 45 / 47 / 48 and the grid at two window
  sizes all screenshotted and looked at.

### Still weak (honest list for round 12)
- **The pane is still bright.** I desaturated the glass and gave it a brass lip,
  but the horizon line + glow still read as a white smear at full magnification.
  It should be *darker* than the wood with a lit edge, not lighter.
- **The vise jaws are mover blocks with a thin rod.** They read as machinery but
  not as a vise: no rack teeth, no screw thread, no shadow of a closing jaw on
  the plate. A jaw that casts a warning shadow before it bites would be fairer.
- **Board 48 has never been played start to finish.** The bot cannot take gems,
  and the cup is sealed, so it is argued-solvable only. A gem-seeking mode in the
  bot would fix that for every sealed-cup board (33, 36, 38, 40, 41, 43-46, 48).
- **The tray still does not move with the plate.** Only the playing surface tips;
  the brass frame stays level, so at full tilt a dark wedge opens between the
  plate and the near rail. I looked at parenting the tray to `boardGroup` and
  rejected it: pivoting a 22-unit tray on the bench puts a corner 2 units under
  the desk. It needs a proper rock-on-an-edge pivot, or it needs to stay as is.
- **The top-right box is still nine rounds old**: chips appear and disappear in
  no fixed order and nothing is labelled.
- **Board 1 still opens in the far corner** and the first shelf gap is still not
  announced on the board itself.
- **No audio identity for the pane** (entry uses `warn`; there is no sustained
  shimmer while you are on the glass) and no distinct sound for a vise bite
  beyond a clank.
- **Star times were not re-measured after the physics change** — the faster ramp
  probably made boards 1-20 a couple of seconds easier each.
- **The desk still has three props in the dark** and no lamp you can see.

---

## Earlier rounds (condensed)
- **R10** mirror glass zone (reversed tilt on a violet pane, HUD state + toast),
  brass instrument console, non-additive rolling dust, cup rim, boards 45-46.
- **R9** magnet coils (`coils`, pull/push, field diagrams, periods), three medals
  per board + pips on cards, live draining score, camera margins, boards 42-44.
- **R8** mortars (a fixed parabola that owns the marble), boards 39-41, quieter
  overlays, camera follows the marble.
- **R7** the goal became an inlaid rosette with a light shaft; hint folded into
  the objective plate; toast moved off the board.
- **R6** camera follow + counter-shift so the tilt reads; speed gauge shrunk;
  level grid became a centred wrapping flex row solved to fit the window.
- **R5** ice/mud/pit textures repainted at real opacity; steel rule → brass;
  board names allowed to wrap.
- **R4** pits, bridges, one-way gates, wardens, wreckers, conveyors; sealed cups.
- **R3** bumpers, spinners, movers, ice, mud, gems, combos, floating score, Web
  Audio roll/click/hum, skins.
- **R1-2** the toy itself: varnished plate, brass tray, PMREM room environment,
  hand-written tilt physics, holes and falls, level select, best times.
