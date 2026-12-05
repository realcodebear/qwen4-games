# Kaiju! Toy City Rampage — marathon 26 (round 26)

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH (hold), **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 22 levels, 3 skies,
civilians, war blimps, barrage zones, worms + the SUBTERRA TITAN, MUTATORS, WAR HAULERS, 4 skins,
3 difficulties, RANKS + endless medals, stars + best scores, `#all` unlocks everything, `#lv7` boots
level 7, `#endless` boots ENDLESS RAMPAGE.

## Rounds 1-25 (kept, summarised — read older entries in git history)
- **R1-R3** camera solver + camera-relative WASD, jump/slam, monster rig, trample/topple/rubble,
  HUD chips + minimap + threat arrows, pause; ATOMIC BREATH, ROAR, artillery silos, MECHA-GORILLA
  boss, night sky, persistent rubble, level select.
- **R4-R6** BONUS GOAL system, TRAMPLE RUSH dash, bloom, killable gunships, adaptive score, slow-mo,
  line-of-sight camera solver, local minimap, stars + end panels, objective arrows.
- **R7-R9** film grade, city BOWL, menu diorama, sphere-swept tail, HUNTER DRONES, levels 12-13,
  mech OVERDRIVE, facade variation, RAMPAGE meter + KAIJU FURY, three-wave army, difficulty, audio.
- **R10-R11** game feel: camera lead, `lensPart` (towers sink out of the way), neck + tail, breath
  rebuilt, FURY identity, RUSH wake, SLAM crater, RAMPAGE BEACON.
- **R12-R14** street-level chase framing, 170-citizen panic system, WAR BLIMP, barrage zones,
  cities 14-16, ENDLESS RAMPAGE + wave director, `DBG` hooks.
- **R15-R16** HUD slimming, 5-column level select, hint pill, fixed floating meshes, one spring arm.
- **R17** art direction: per-sky PALETTES, neutral glass ramp, rim/back light, scale-pattern hide,
  unlit clouds, instrument-frame minimap.
- **R18** SUBTERRA WORMS, the SUBTERRA TITAN, cities 17-19, paved spawn plaza, hazard barrage zones.
- **R19** MUTATORS, breath starts at 34%, HERO LIGHT, ROAR as a physical event, CRITICAL HEALTH.
- **R20** chase camera re-graded around the head, enforced flank bias, lead collapse, END POSES,
  per-sky hero light, RANKS + MEDALS, readable skin cards, `#msg` plates.
- **R21** camera solver re-weighted, 85 deg flank bias, screen shock, ground dust rings, monster
  hero light, fairness (i-frames + damage arcs), end cameras.
- **R22** ART DIRECTION: toy palette per sky + exposure/grade cut, inverted-hull OUTLINE on the
  whole kaiju, coral crest blades, belly scutes, dust shader rewritten, contact shadow.
- **R23** camera anchored to `bodyYaw` at a fixed 2.02 rad, the WAR HAULER land dreadnought,
  the `carrier` objective, cities 20-22, hauler as a camera obstacle.
- **R24** PACE PASS (targets ~doubled, clocks stretched), star ceiling, hauler beacon + armour bar,
  breath broadside camera, FURY call-to-action pill, collapse dust columns.
- **R25** ONE CLICK TO PLAY, beam rebuilt as a tapered tube, FURY stops bleaching the skin,
  star-tiered win fanfare.

## Round 26 (this round) — BUGS, CONTROLS, CAMERA, GAME FEEL
### The 10 worst things I saw in the shots (22 screenshots: menu, drop-in frames, walk, rush,
### leap, slam, breath x6, roar, fury, pause, a full autopilot clear + the result card)
1. **THE ATOMIC BREATH WAS STILL A HAIRLINE.** R25 "fixed" the beam but left
   `THREE.AdditiveBlending` on all three layers. Additive blue over a bright daylight sky is
   *invisible*: the signature attack rendered as a 4 px white streak laid across the clouds,
   with a soft blue haze where the halo used to be. Three rounds of "the beam is broken" and
   the cause was never actually removed.
2. **THE BEAM NEVER HIT ANYTHING.** It fired dead ahead at a fixed 6.5 m drop over 96 m, so it
   sailed over the rooftops and burned nothing. Half of every breath was a sky painting.
3. **The muzzle was below the jaw.** The origin was `P.y+16.4`, 7.4 m forward — inside the neck —
   so the muzzle ring floated over the face and the jet looked like it came out of the shoulder.
4. **THE TAIL WAS A BROKEN STICK.** A 2.05 m root tapering to 0.22 m over 13 m, hanging nearly
   level: in every single screenshot it read as a detached plank stuck through the monster's back.
5. **THE RAMPAGE OBJECTIVE ARROW LANDED ON THE MINIMAP.** The keep-out boxes were drawn to the
   exact pixel edge of the HUD, and the label is 60 px wide and hangs *below* the arrow, so the
   gold "RAMPAGE" badge sat squarely on the corner of the minimap and read as a stray widget.
6. **BIG POPUPS WERE TELEPORTED.** "ROAR!" appeared 500 px to the right of the monster with
   nothing between the two — the anti-hero push moved a floater to the far edge of a 19%-wide
   box instead of nudging it clear.
7. **THE SLAM PROMPT WAS AN UNLABELLED ORANGE PILL.** A bare 170x10 bar with a 14 px label
   floating above it that nobody could read against a bright sky. It looked like a bug.
8. **THE FIRST SECOND OF EVERY LEVEL WAS STANDING STILL.** The monster was placed on the ground
   and a title card appeared. Nothing happened for 2 s — the worst possible first impression.
9. **THE LEAP HAD NO WEIGHT.** No launch stretch, no ground ring, and the SLAM was an instant
   dive with no indication of where it would land.
10. **DUST WAS FOG.** Puffs grew to 13.5 world units and clamped at 64 px, so three or four of
    them greyed out half the frame on every rush and every beam impact.

### What changed
- **THE BEAM IS A WEAPON NOW (three passes).** (a) The sheath is `NormalBlending` — a solid,
  saturated blue tube with `0.30+0.95*|N.V|` shading so it has volume and keeps an edge on any
  sky; the hot core is a 30% additive whisper and the halo 13%; the old 34% additive halo is
  gone, which is what was bleaching it white. (b) `beamAim()` — the jet snaps onto the nearest
  tower / tank / gunship / drone / silo / hauler / blimp / worm / mech inside a 20 deg cone and
  ends ON it; `BEAM_SLOPE` is now the single source of truth for the vertical drop, so the heli,
  blimp and drone hit tests (which each kept a stale 3.2 m copy) finally agree with the picture.
  (c) Reach 96 -> 78 m, far radius 3 -> 6.2 m, and the jet leaves the MOUTH (`y+18.3`, 8.6 m
  forward) with a vertex-shader serpentine wobble. Impact now throws a steam column, a scorch,
  and the beam drags a **street wake**: every metre of path low enough to touch the road kicks
  dust and sparks.
- **DROP-IN.** The level starts with the monster 15 m up, falling. `introImpact()` lands it with
  a scorch, two dust rings, a shockwave, debris, shake, hit-stop and a slam — no crater, no free
  kills. The first thing a player sees is a 40 m monster arriving.
- **TAIL REBUILT.** Root 2.05 -> 2.85 m (as thick as the hip), tip 0.22 -> 0.50 m, and the curve
  is a real S (`TAILBEND` -0.52 .. +0.56): it drops off the hips, runs along the street and
  flicks up at the tip. It finally reads as a tail.
- **LAUNCH STRETCH + SLAM TELEGRAPH.** `P.squash` may now go negative (the decay used to clamp it
  to 0), so a leap stretches the whole rig tall and thin for 0.15 s and throws a ground ring.
  Pressing SLAM stamps a red impact marker on the street and strips dust off the shoulders.
- **HUD FURNITURE.** The slam pill is a 236x30 plate reading "SPACE = SLAM DOWN" with the charge
  fill behind the text. Threat arrows have padded keep-out boxes (hint bar, vitals, minimap,
  bottom strip). Big popups are lifted ABOVE the head instead of teleported sideways; small ones
  get a nudge and are kept off the minimap and the vitals card.
- **DUST.** Max point size 64 -> 46 px, puff size 2.4-5.4 -> 1.8-3.6, growth 1.5 -> 1.0, life
  0.8-1.7 -> 0.6-1.2. Grit, not fog.
- **WIN POSE.** The torso and neck were both thrown back (0.30 + 0.36 rad), folding the head onto
  the shoulders on the result card. Halved.
- Verified with shot.mjs: menu, drop-in frames, walk, rush, leap, slam, breath (x6), roar, fury,
  pause, a full autopilot clear of city 1 (51/45 in 47 s, 3 stars) and the result card —
  **zero console errors, 60 fps** throughout (`DBG.st()` reports fps 60 the whole run).

## Still weak (round 27 starts here)
- **The beam is good but still not finished.** The auto-aim cone is 20 deg and picks the nearest
  thing, which means it will happily burn a 6 m shed when a tower is 3 m further off-axis. It
  should score by *value* (tallest / armoured / objective first), and the sheath still has no
  heat shimmer or refraction — under heavy bloom the far third of the jet goes soft.
- **FURY still has no identity of its own.** R25 stopped it bleaching the skin, but the only
  cues left are a ground ring and gold spines. It needs an ember trail behind every step, a
  screen-edge heat vignette and buildings that burst into flame instead of dust.
- **The kaiju is still a stack of rounded boxes.** The tail and the outline help, but the neck is
  a straight cylinder and the legs are boxes; the result-card money shot is still lumpy.
- **No hit-stop or camera punch on a plain trample.** Only the SLAM has weight; walking through
  a tower is grind + dust with no impact beat.
- **Difficulty is still tuned on a bot.** The bot clears city 1 with 75 s left, so a human has
  room, but levels 5+ are unverified and there is still no per-level PAR readout.
- **The hauler beacon is a light column, not a silhouette**; facades are one repeated tile with
  no roof furniture; the city edge is a flat green plane; civilians are capsules and cars are
  boxes; worms still have no ground hole and no slam telegraph.
