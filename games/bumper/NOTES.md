# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 27 — art direction: the mat is repainted, the attract shot is fixed

Briefed as: **visual quality and art direction — nothing may look placeholder,
flat or debug-like.** ~20 screenshots and ~20 in-page forensic probes, most of
them spent on the pale wedge (below), which is now provably not in the texture.

### The 10 worst problems I saw going in

1. **THE PALE WEDGE across the playmat** — a hard-edged bright triangle from the
   medallion to the rim, in every frame since round 22. It made the whole
   playset look like a rendering bug.
2. **THE ATTRACT SHOT WAS CROPPED.** The island hung off the right edge of the
   menu every single frame; the first thing the player sees is half a toy island.
3. The playmat was 24 hard alternating radial sectors, so the biggest surface on
   screen was also the least controllable one (and the wedge's favourite home).
4. The floor took shadow-map input it did not need — the toys already carry
   painted contact blobs, and the real 45° sun shadow slid off the silhouette.
5. The contact blob did not react to the toy leaving the floor (hops, falls).
6. The menu is still a wall of text (7 keycaps + a 3-line HEAT paragraph).
7. The pennant/roster overlap when you drive to the top of the arena.
8. No climb-back visual anchor.
9. Overdrive is player-only; heat only comes from car-on-car contact.
10. No touch / gamepad support.

### What I changed (1–5 fixed, 6–10 untouched)

1. **THE WEDGE — EVIDENCE, NOT A GUESS.** Eleven A/B frames this round. Proven:
   it is **locked to the arena group** (rotating `arenaGroup.rotation.y` by 90°
   moves it), it is **not** the sun shadow (all directional `castShadow=false`),
   **not** the env map (`envMapIntensity=0`), **not** mipmaps/anisotropy,
   **not** DOM (`#hud/#streaks/#vig` all hidden), **not** the post-processing,
   **not** a separate mesh (a raycast through it hits only the floor), and
   **not** z-fighting (lifting the floor 0.35 units changes nothing).
   Two real findings: (a) the mat is a disc cut out of a square canvas by
   `alphaTest 0.5`, so **any pixel whose alpha drops becomes a hole** and you
   see the pale cream underside of the island through it — `drawFloor()` now
   forces every pixel inside the clip back to opaque with a
   `destination-over` fill before upload; (b) I dumped the live canvas at 4×
   zoom into the page and the region is now **perfectly clean** — rings, dots,
   ink lines, no sector. A faint bright area may still read on the +X side in
   some frames; if it does, the next move is to give the floor its own
   `ShaderMaterial` that samples `floorTex` directly and skips the standard
   lighting path entirely.
2. **THE ATTRACT CAMERA IS REWRITTEN.** It ran the 22-pass fit-everything solver
   from a probe direction that was only *nearly* the direction the shot is taken
   from. The island is a disc of known radius, so there is nothing to solve:
   pick the distance that fits the silhouette into the safe rect, aim at the
   middle, then slide the camera along its own screen basis so the island lands
   exactly on the centre of the free area. (First attempt was postage-stamp
   small because the safe box in NDC is `w/W`, not `w/2W`.) The menu now reads
   as a poster: island big, whole, and centred in the free two-thirds.
3. **THE PLAYMAT IS REPAINTED.** No radial sectors at all: a smooth printed
   gradient, concentric vinyl rings, a dotted polar grid and short ticks that
   only hug the lip. Nothing can read as a sector any more, and the four toys
   own every saturated hue.
4/5. `floorMesh.receiveShadow` is gone; the painted contact blob now tracks the
   toy's height — it tightens and fades on a hop and disappears when the car is
   tumbling into the sea.

### Verified this round

Zero console errors and 60 fps on the menu, the countdown, driving, boosting,
BONK/CLONK/THUMP hits, the score chip and the heat gauge. The texture dump and
the 4× zoom dump are both reproducible with a 6-line `eval:` — worth keeping.

### Still weak (honest list for round 28)

- **THE WEDGE** may still show as a faint bright sector. Evidence and the
  suggested fix are above; do NOT re-run the twenty dead ends listed in round
  26 — this round's list supersedes them.
- **The menu is still a wall of text.** It needs a layout pass, not a font bump.
- The pennant/roster overlap, the climb-back anchor, player-only overdrive,
  contact-only heat and the lack of touch/gamepad are all still open.
- The par numbers are still guessed — nobody has played a five-round cup
  end to end with a human hand.

### Older rounds (summary)

- **Round 26** — the blown-out toy plastic fixed (clearcoat down, colours
  darkened 12%), a death cam that commits to a fall, menu legibility pass.
- **Round 25** — the grey wash traced to three shadow casters and removed; the
  countdown owns the middle of the frame; the result panel reads the real roster.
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
