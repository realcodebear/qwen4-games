# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + HUD marker) -> fly it -> hover and SOP it for
several seconds -> manage the tank and your bucket charges -> chain blazes for a combo ->
beat the bonus objectives.

## Structure
**15 missions + ENDLESS (Night Siege)** + a WATCH AUTOPILOT demo. Level-select cards with
stars, best score, mechanic chips, 3 stars + localStorage, `#all` unlocks.
ESC pause, R restart, M mute, **G bucket drop** (or right mouse).

## Rounds 1-11 (summary)
- **R1** flight model + chase camera, fires, rooftop collision, water jet, HUD.
  **R2** dusk art direction, real asphalt/facade/roof textures, instanced traffic.
  **R3** minimap, burning cars, winch rescues, gas cylinders, fire spread, hull damage.
  **R4** water jet rebuilt, results screen, bonus objectives, marker de-stacking, FIRE SURGES.
  **R5** balance + water economy, autopilot as a test harness. **R6** blaze billboards, camera
  reframe. **R7** lighting/fog pass, incandescent fire heart, PLUME card, road tile rewrite.
  **R8** building COLLAPSE + rubble, the WATER TENDER refill route, EMBER STORMS, 2 missions,
  mission cards with mechanic chips, wider jet. **R9** polish. **R10** balance rebuilt (the game
  had been UNWINNABLE), fog/art pass, colour-grade ShaderPass, results card + orbit camera.
  **R11** jet rebuilt as droplets, fires resized to 14 m, point-size clamp killed a 70 px white
  ball, soak-bar overlap fixed, minimap contrast inverted, pause became a card.

## Round 12 — visual quality
Ground texture + 6-cell street skirt (the black void outside the city), real facades on the
outer ring, ambient cut in half, jet narrowed to a translucent sheet, lit smoke instead of
near-black, 6-light fire pool at 62 m, concrete kerbs, four roof families, real car/tree
props, sun dropped to y=58 for raking dusk shadows.

## Round 13 (this round) — focus: NEW CONTENT

### The 10 worst problems, as seen on screen
1. **The game had no new verb.** Twelve rounds of the same interaction: hover, hold F, watch a
   bar. Nothing to decide, nothing to spend.
2. **The camera was 21.5 m behind the airframe at every altitude** — the heli ate a third of
   the frame at spawn and on every approach, so you could not see the city you were flying
   through. This had been on the "still weak" list for three rounds.
3. **The drop-line aiming aid was a hard cyan WIRE** stapled from the belly to the street at
   0.13 additive opacity — the most obviously "debug" thing in the frame during every approach.
4. **Smoke banks did not exist**, so night/storm missions had no reason to use the tac map and
   the ember storm was still a pure scripted timer.
5. **Missions 14-16 did not exist**; the ladder stopped at Inferno and then Endless.
6. **The bonus list was three static objectives** (no losses / combo / early finish) on every
   mission, so replaying a mission you had already 3-starred had no new goal.
7. **The water tender was only a refill** — one interaction, no reason to route to it beyond
   the tank number.
8. **The water jet still read as a straight line from a distance** (the sheet is faint, the
   droplets are small, so at 40 m the core is the only thing you see).
9. **Smoke plumes were pale grey blobs** hugging the fire instead of rising columns.
10. **The streets were near-black** between the lamp pools, so the city read as floating lit
    boxes over a void at ground level.

### What I changed
- **NEW MECHANIC — HELI-TACK BUCKET DROP (G / right mouse).** Dumps 35% of the tank in one
  load: every live blaze under the heli inside 20 m takes +0.80 SOP and a big heat cut, with
  two shockwave rings, 120 slow water droplets, 70 steam puffs, hit-stop, shake and a
  `n BLAZES HIT` score pop. 2 charges per mission (3 on Bucket Brigade), **reloaded at the
  water tender** when the tank tops up. It is a TRIAGE button, not a better F: it costs a
  charge and half a tank, and it misses if nothing is underneath. HUD pips under the tank
  bar; the autopilot co-pilot uses it too.
- **NEW HAZARD — SMOKE BANKS.** Up to 4 drifting 6-card smoke clouds (15-24 m) cross the city
  on the wind. Flying into one fades the on-screen markers to 28%, closes the fog from
  190/690 m to 14/170 m, raises a soot veil over the frame and shows
  `SMOKE BANK — FLY THE TAC MAP`. The cards fade out as the camera enters so it is a veil,
  not a black wall. **The banks are drawn on the tac map** as dashed grey blobs, which makes
  "fly the tac map" a real instruction and gives the blind-drop bucket a use.
- **TWO NEW MISSIONS.** 14 *Smoke Hell* (4 banks + storm, teaches blind flying) and
  15 *Bucket Brigade* (11 fires, 3 charges, regen 0.42 — the tender is far and slow, so the
  bucket is the plan). Night Siege gained 2 banks. Storm Watch and Ember Rain gained 1-2.
- **NEW BONUS OBJECTIVE** `CLEAN SWEEP` — douse 3 blazes with a single bucket drop (700 pts),
  shown on every mission card and in the results panel.
- **CAMERA PULLED BACK**: distance 21.5 -> 26.0 m, height 8.4 -> 9.6, side 4.0 -> 5.2. The
  airframe is now roughly a sixth of the frame and the city around it is visible.
- **DROP LINE** 0.13 -> 0.055 (0.014 out of range) and its radius 0.6/0.35 — it is a hint
  now, not a wire.
- Chips: mission cards advertise `SMOKE BANK` and `BUCKET x3`; start screen and pause card
  list G; the in-mission hint is two lines instead of four.

### Still weak (start the next round here)
- **The bucket load is still not very readable.** The rings and the popup land, but the water
  itself is 120 small droplets that are on the roof 0.6 s later. It wants a real dump mesh —
  a wide translucent cone that lasts ~0.5 s and a splash crown on whatever it hits.
- **Smoke plumes are pale blobs, not columns.** They sit around the fire instead of rising and
  leaning with the wind. The plume card shader wants vertical stretch + a wind shear.
- **Streets are still near-black** between lamp pools; the ground plane past the city is still
  the weakest surface in the game.
- **Missions 2-13 have never been played end to end by a human.** Only 1, 14, 15 and Night
  Siege have been flown this round (all via `window.__firehawk`), and the night/storm palettes
  have not been re-checked since the R12 ambient cut.
- **Smoke banks are only a vision penalty.** No consequence, no reward for flying through one
  (a hidden blaze inside, a heat spike on the airframe, or a score multiplier for working
  blind would all make them more than a fog filter).
- **The water jet still reads as a line at distance** — the droplets need to be bigger and
  fewer, or the sheet needs a wider, softer silhouette.
- No heat shimmer, no rain-on-glass, no music. The lose screen still lists numbers instead of
  showing the city you failed to save.
