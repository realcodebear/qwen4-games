# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 26 — the toys got their paint back, the camera commits to a fall

Briefed as: **bugs, controls, camera and game feel — it has to feel responsive
and satisfying in the first 10 s.** ~45 screenshots: the menu, the countdown,
the opening charge, driving, boosting, the lip and the climb-back save, a KO,
the lose panel, plus ~20 forensic frames hunting one artefact (below).

### The 10 worst problems I saw going in

1. **YOUR OWN CAR WAS A WHITE-PINK BLOB.** Every body was clearcoat 1 /
   clearcoatRoughness 0.07 / envMapIntensity 0.85 under a 2.55 key light, so
   from the play camera — which looks straight down at the top deck — the
   biggest object on screen clipped to white and lost its paint. Fifth round
   running with this note.
2. **THE DEATH WAS OFF-STAGE.** Go over the lip and the fit solver kept
   framing the whole island, so your toy tumbled away into a screen corner at
   a third of the size. The most important half-second of the round happened
   at the edge of the frame, small.
3. **"NOBODY IS FALLING — GO SHOVE SOMEONE!" FIRED WHILE YOU WERE FALLING.**
   `out` is only set once the splash registers, and `edgeWarnOn` had already
   cleared, so the hint contradicted the frame one beat after you went over.
4. **The cup cards were unreadable** — 10px names, 7.5px sub-lines and an
   11px star row that read as a smear of grey. The one thing that tells you
   what you have earned was the least legible thing on the sheet.
5. **A pale wedge is painted across the playmat** (see the hunt below).
6. The player's "YOU" pennant and the roster cards overlap when you drive to
   the top of the arena.
7. The climb-back still has no visual anchor — a car over the lip reads as
   "bug" until the red bar appears.
8. Late cups do not escalate with overdrive (it is still player-only).
9. Heat still only comes from car-on-car contact.
10. No touch / gamepad support.

### What I changed

1. **THE BLOWN-OUT TOY IS FIXED.** `plastic()` is now clearcoat 0.55 /
   clearcoatRoughness 0.20 / envMapIntensity 0.46 / rougher base, and every
   body colour is darkened 12% before it is used. The highlight is still a
   crisp printed-plastic specular, but the tomato, sunny yellow, sky blue and
   mint now read as those colours from the play camera. Verified in ten
   frames: the red car is red, the yellow is yellow. This is the single
   biggest visual change since round 22.
2. **DEATH CAM.** When the player is teetering or falling more than 2 units
   from the middle, the camera commits: it leans 82% of the way onto the car,
   drops the look target to follow it down, clamps the distance to 0.92 R and
   flattens the pitch to 0.62 rad. It eases straight back out on the recovery.
3. **The "nobody is falling" hint** now also waits for every car to be on the
   floor (`cars.some(k => k.falling || !k.alive)`).
4. **Menu legibility pass:** cup names 10→11.5px, sub-lines 7.5→8.5px, the
   star row 11→14px with inked (not faded) empty stars, the how-to line
   11→12.5px — and the vertical budget reclaimed from six margins so START
   still fits a 720px window (it did NOT before the reclaim; I clipped the
   button and fixed it in the same round).

### The wedge — 20 frames of forensics, still unfixed. Evidence for round 27

A pale, hard-edged triangle sits on the mat: apex at the centre medallion,
opening to the rim, roughly 30° wide, on the +X side. It is in EVERY frame of
the game including the menu. What I ruled out, each with a screenshot:

- **Not a shadow.** `sun.castShadow=false` — still there. `floorMesh.
  receiveShadow=false` — still there. Round 25 removed every arena/sea
  caster and it is still there.
- **Not post-processing.** `__game.nofx(true)` (bloom + grade off) — still there.
- **Not DOM.** `document.elementsFromPoint()` at the wedge returns
  CANVAS/BODY/HTML only.
- **Not the env map.** `scene.environmentIntensity=0` + `envMapIntensity=0`
  on the mat — still there (and the toys went flat, so don't ship that).
- **Not mipmaps.** `generateMipmaps=false`, `minFilter=LinearFilter` — still there.
- **It DOES depend on the floor texture.** Replacing `floorMesh.material.map`
  with a solid magenta CanvasTexture makes it vanish; a flat white map makes
  it invisible (white on white). BUT reading the canvas back — `getImageData`
  at 24 angles at 4/7/9.5 units, and a 56×56 hue-classified dump of the whole
  canvas — shows a perfectly regular, symmetric playmat with no wedge at all.
- **It is not arena-group geometry.** With literally only `floorMesh`
  visible (every other scene child and sibling hidden) the wedge is still
  painted on the mat. Raycasts through it return the floor and nothing else.
- It does NOT rotate with the arena group (I rotated the wrong group first —
  the beach ball — so re-check that one).

So: a screen-anchored brightening over the mat that needs the floor's map to
be visible, yet is absent from the map's pixels. Next round, put a
`floorMesh.onAfterRender` / a debug `MeshBasicMaterial({map, color:0xff0000})`
swap on the floor, or screenshot the floor from a top-down orthographic camera
and diff it against `patCv` — that will localise it in one frame instead of
twenty.

### Verified this round

Zero console errors and 60 fps on: the menu, cup 1 rounds 1 (start → drive →
boost → lip → climb-back save → KO → combo chip), the lose panel, overdrive,
and every forensic frame above.

### Still weak (honest list for round 27)

- **THE WEDGE** (problem 5) — unfixed, evidence above.
- **The menu is still a wall of text.** I made it readable, not simpler. It
  needs a real layout pass: the seven keycaps and the three-line HEAT paragraph
  should become one line each, and the five role chips could move into a
  tooltip.
- **The pennant/roster overlap** (problem 6) is untouched.
- **The climb-back anchor** (problem 7) is untouched.
- **The par numbers are still guessed** — nobody has played a five-round cup
  end to end with a human hand.
- Overdrive is player-only; heat only comes from car-on-car contact; no touch
  or gamepad support.

### Older rounds (summary)

- **Round 25** — the grey wash traced to three shadow casters and removed;
  the countdown owns the middle of the frame; result panel reads the real roster.
- **Round 24** — HEAT → OVERDRIVE gauge + `E`, per-cup PAR and an S–D grade,
  readability pass, AI respects the hazards.
- **Round 23** — SEAGULL + PINCH THE CRAB, HOT SEAT mode, cup 8, legend chips.
- **Round 22** — art direction: underside follows the radius, real lighting
  contrast, printed vinyl playmat, emissive clouds, bigger faces.
- **Round 21** — responsive first 10 s: converging camera, spawn ring, the GO!
  charge, opening protection, pop-ups thrown clear.
- **Round 20/19** — difficulty settings, hot potato, surf lane, hazard legend,
  procedural music, itemised round rewards, the receipt card.
- **Round 18/17/16** — HOT POTATO, SURF SURGE, cup 7, floor repaint,
  star-burst VFX, countdown rebuilt, safe rect.
- **Round 15/14/12/11** — safe-rect camera, SPLASH! stamps, the BOUNTY, 5
  paints, BOOST-KO / REVENGE bonuses, box-fit camera, off-screen chevrons.
- **Round 10/9/8/7** — fit-solver honesty, toy parcels, oil slick, AI safety
  ring, fifth toy (MOJO + herder), gust fans, weak planks, SLAM crate.
- **Round 6/5/4/3** — fit-everything camera solver, teeter + slow-mo, idle
  stations, climbable teeter lip, SCORE ATTACK, combo/KO points, power-ups.
- **Round 2/1 + original** — sky/sea/clouds, ink, sticker HUD, arcade physics,
  AI personalities, crumbling arena, BONK pop-ups, Web Audio.
