# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 19 levels, 3 skies,
civilians to panic, war blimps, barrage zones, subterra worms + the SUBTERRA TITAN boss, MUTATORS,
4 skins, 3 difficulties, RANKS + endless medals (R20), stars + best scores,
`#all` unlocks everything, `#lv7` boots into level 7, **`#endless` boots ENDLESS RAMPAGE**.

## Rounds 1-16 (kept, summarised)
- **R1-R3** camera solver + camera-relative WASD, jump/slam, monster rig, trample/topple/rubble,
  HUD chips + minimap + threat arrows, pause; art direction (facade UV patch, podiums, roof caps,
  contact shadows, sky shader, asphalt, procedural hide, desaturated debris); ATOMIC BREATH, ROAR,
  artillery silos with ballistic shells, MECHA-GORILLA boss, night sky, persistent rubble, level select.
- **R4-R6** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows, killable gunships,
  adaptive score + ambience + heartbeat, slow-mo, grid level select; camera rewritten as a line-of-sight
  solver, HUD consolidated, local tactical minimap, stars + end panels; camera re-graded, beam cam
  broadside, dust rebuilt, destruction slabs, objective arrows.
- **R7-R9** film grade pass (split tone, vignette, grain), city BOWL, menu diorama, sphere-swept tail,
  coloured minimap, result card, paved spawn plaza; HUNTER DRONES, levels 12-13, mech OVERDRIVE,
  facade variation + shopfronts, popup system rebuilt; RAMPAGE meter + KAIJU FURY, three-wave army,
  difficulty setting, audio motifs, drone blips.
- **R10-R11** game-feel round: camera leads the run, `lensPart` (towers sink out of the way), neck +
  tapered tail, ATOMIC BREATH rebuilt (fat beam, flare, embers, scorch), FURY identity, RUSH wake,
  SLAM crater, RAMPAGE BEACON + arrow.
- **R12-R14** art direction (street-level chase framing, corridor widening, facade tiles, kaiju skull,
  dorsal fins); content: 170-citizen civilian system with panic goal, WAR BLIMP, OFF-MAP BARRAGE zones,
  cities 14-16, DBG autopilot + probes; ENDLESS RAMPAGE mode (wave director, self-rebuilding city),
  start poster, `DBG.st()/endless()/rebuild()/give()/end()` test hooks.
- **R15-R16** vitals slimmed, 5-column level select, hint pill, minimap plates; fixed floating
  `shopMesh`/`awnMesh`, one low spring arm, opaque laser, `sinkSet`, ENDLESS made winnable.

## Rounds 17-19 (kept, summarised)
- **R17** art direction: per-sky `PALETTES`, neutral value ramp for glass, rim/back light, scale-pattern
  hide, chunky crest, unlit tinted clouds, instrument-frame minimap.
- **R18** content: SUBTERRA WORMS (burrow -> rear -> slam -> sink), the SUBTERRA TITAN boss, cities
  17-19, worms in endless, paved spawn plaza, hazard-hatched barrage zones, ring muzzle.
- **R19** MUTATORS (six rule changes, campaign + endless director), ATOMIC BREATH starts at 34%,
  HERO LIGHT, ROAR rebuilt as a physical event, CRITICAL HEALTH read, `#msg` shrunk, camera
  "three-quarter bias" (which turned out not to work — see below).

## Round 20 (this round) — THE MONSTER IS FINALLY IN SHOT
### The 10 worst problems I saw this round
1. **You still could not see the monster's face.** R19 measured camY and declared victory, but
   the camera sat 7 m ABOVE the look point — i.e. level with the TOP of a 23 m skull — so every
   frame looked DOWN on the crown of the head. Measured orb minus (camYaw+PI) was +0.32 rad,
   not the intended 1.05: the solver's candidate list reached 180 deg, so whenever a tower
   blocked the flank it swung all the way round to a dead-behind shot and STAYED there.
2. **Kill floaters were 32 px slabs with background plates.** Five of them stacked over the
   middle-right of the frame during a silo chain and hid the fight completely.
3. **"CRITICAL — BREAK AWAY" dissolved into the sunset.** The vignette and the pill shared one
   element, so pulsing the vignette pulsed the pill; it also had no solid plate.
4. **The night cities rendered the kaiju as a black cut-out.** The R19 hero light was a flat
   26 cd for all three skies — right for noon, useless at midnight.
5. **The result card showed the monster standing at ease, healthy and bored**, whether you had
   just flattened a city or bled out in the street. The camera also drifted to whatever angle
   happened to be clear, which on the card usually meant the BACK of the skull.
6. **On a loss the collapsed monster was framed as empty sky**, then hidden entirely behind the
   card once the camera pulled back (the lateral offset was a fraction of R, so pulling back
   moved the hero toward the middle — under the panel).
7. **The flank camera parked inside doorways.** The sideways anti-clip shove then landed the
   lens flat against a facade: on level 7 the middle of the frame was one wall with the kaiju
   cut off in the bottom corner.
8. **When the arm was forced to shorten, the forward LEAD stayed at full length**, so the lead
   threw the kaiju into the corner of the frame and a tower filled the centre.
9. **The skin row was four anonymous coloured dots** — no names, no prices, no idea which one
   you had picked or what the next costs.
10. **No progression past stars.** 19 cities, 3 difficulties and an endless mode, and the only
    reward was a number. No "who am I", nothing to chase after the last city.

### What changed
- **CHASE CAMERA rebuilt around the head, not the roof.** `CAMH 7.0 -> 1.6`, `CAMD 43 -> 46`,
  look point `12.6 -> 15.6`. The lens now sits at chest height and looks slightly UP at the
  monster: the jaw is in profile, the towers loom, and the kaiju's whole body is in frame.
- **The flank bias is now real and enforced.** `SIDE 0.62 -> 1.05` (60 deg) plus two slow
  harmonics (63 s and 17 s) so the arm drifts round the shoulder over a run instead of holding
  one angle, and the solver's candidate list was cut to +-24 deg — **if the flank is blocked the
  arm DOLLIES IN, it never abandons the three-quarter.** That single change is the difference
  between "back of a green box" and a kaiju shot.
- **Lead collapse + wall-hug repair.** The forward lead now scales down as the arm closes in, and
  a last-resort loop climbs the arm (capped at +20 m) if the finished camera position is inside
  or hugging a block, instead of letting the sideways shove park the lens against a facade.
- **END POSES.** The monster holds a pose for the whole result card: a chest-out, jaw-flapping
  victory roar on a win, a folded collapse on a loss. Both the menu and the card cameras now
  settle onto a front three-quarter of the monster's own heading (`lerpAngle` toward
  `P.yaw+0.72`) so the face is always what the card is talking about. Card framing is win/loss
  aware (loss pulls back to 68 m and drops the look point to 7.5) and uses a FIXED 22 m lateral
  offset so the hero always clears the panel.
- **HERO LIGHT is per-sky**: 26 / 42 / 60 cd for sunny / dusk / night, riding lower and closer so
  it washes the whole body. The kaiju is readable at midnight.
- **Floaters de-noised**: 32 px -> 17 px (22 px "big"), plates removed, cap 10 -> 7, small cap
  6 -> 4, five spread slots instead of four.
- **CRITICAL is now a solid card** that pulses on its own and never fades with the wash.
- **NEW PROGRESSION: RANKS + MEDALS.** Seven rank titles from HATCHLING to GOD OF THE RUINS, the
  start screen leads with your rank and the exact number of stars to the next one, and ENDLESS
  pays BRONZE / SILVER / GOLD / PLATINUM per wave bracket (shown on the endless tile and the
  start meta).
- **Skin select is readable**: each swatch is a card with the monster's name and its star price.
- **`#msg` banners** got a solid plate and a stronger border so "KAIJU FURY!" survives a bright sky.

Verified with shot.mjs: start screen (rank line), level select (named skins), level 1 chase cam in
profile, RUSH, ATOMIC BREATH, ROAR, FURY, a full 30 s autopilot win of level 1 (3 stars, "PERFECT
RAMPAGE", 60 fps), the win card with the roar pose, the loss card with the collapse pose, level 7
at night on autopilot (60 fps, no wall-hug), and ENDLESS wave 1. **Zero console errors.**

## Still weak (round 21 starts here)
- **The kaiju is still a stack of rounded boxes.** The head and jaw read now, but the torso is a
  box with humps, the belly is a cream bib, the arms are green sausages and the tail is a ribbed
  worm. It needs a real neck curve, a longer snout, an inverted-hull outline and hands that read
  at distance. This is the biggest remaining gap.
- **Civilians are capsules, cars are boxes** (R13 carry-over) — the two most prototype-looking
  things left at street level. Cars want wheels, a windscreen and lights.
- **Worms still have no ground hole** and **no counter-play telegraph** on the slam (R18).
- **Mutators are fair, not fun** — none of them hands you a toy (free breath, infinite rush, a
  golden worm that drops a bonus city).
- **The sunny city is still low-contrast beige** in the middle distance; districts do not read apart.
- **No hit cam** on a big collapse, and the orbit never deliberately snaps to broadside on a slam.
- **The result card stats grid orphans its last box** (5 boxes in a 2-column grid).
- **No touch/gamepad support.**
- **Sound is sparse on success**: a chain of 10 collapses still plays the same two-note blip.
- **The camera still swings round the back** during long sharp turns — the hysteresis keeps the
  angle but `sideSgn` flips once the monster really turns, and the first half-second is behind.
