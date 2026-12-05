# Kaiju! Toy City Rampage — marathon 22 (round 22)

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 19 levels, 3 skies,
civilians, war blimps, barrage zones, worms + the SUBTERRA TITAN boss, MUTATORS, 4 skins, 3 difficulties,
RANKS + endless medals, stars + best scores, `#all` unlocks everything, `#lv7` boots level 7,
`#endless` boots ENDLESS RAMPAGE.

## Rounds 1-21 (kept, summarised — read older entries in git history)
- **R1-R3** camera solver + camera-relative WASD, jump/slam, monster rig, trample/topple/rubble,
  HUD chips + minimap + threat arrows, pause; art direction; ATOMIC BREATH, ROAR, artillery silos,
  MECHA-GORILLA boss, night sky, persistent rubble, level select.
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
  per-sky hero light, floater de-noise, RANKS + MEDALS, readable skin cards, `#msg` plates.
- **R21** camera solver re-weighted (height expensive), 85 deg flank bias, screen shock, ground dust
  rings outside the body, monster hero light, fairness (i-frames + damage arcs), end cameras.

## Round 22 (this round) — ART DIRECTION: THE CITY GOT COLOUR AND THE KAIJU GOT AN EDGE
### The 10 worst things I saw in the shots (start, walk, RUSH, ROAR, SLAM, breath, FURY, night, win)
1. **The sunny city was GREY.** R17's "sun-bleached sand and cream plaster" palette plus exposure
   1.20 and a near-white horizon pushed every facade past the ACES roll-off, so the whole skyline
   rendered as flat cream cardboard with no landmarks and no depth.
2. **The kaiju had no edge.** Lit by the same sun as the towers it stood in front of, it merged
   into the skyline: "green boxes in a street", not a character.
3. **The head was cut off and the monster filled the frame** on the dense night cities. The solver's
   dolly floor was 0.44 of a 38 m arm — 17 m for a 20 m creature at fov 60.
4. **The dorsal crest was a purple plastic comb**: seven small magenta cones that clashed with the
   hide, vanished against the city and read as a hairdo.
5. **FURY erased the monster.** 0.55 orange emissive on every body material + a huge additive
   bubble + a screen tint turned the kaiju into a featureless orange blob with no face.
6. **Dust read as pale bubbles.** `(1-d^2)^2` at 240/z with no size clamp made near particles big,
   soft and white, so ROAR/SLAM looked like fog.
7. **The ground shockwaves were invisible.** Additive rings on a sunlit street = nothing; ROAR and
   SLAM had no visible ground impact at all.
8. **The kaiju floated.** No ambient pool under the feet, and the soft sun shadow often fell behind
   a tower, so the heaviest thing in the game looked weightless.
9. **The belly was one cream rounded box** — a sticker on the chest, no front, no rhythm.
10. **The flank bias (1.48 rad) put the lens behind the shoulder**, so most shots were the tail end
    of the monster with the face turned away.

### What changed
- **LIGHT + GRADE, all three skies.** Sunny: exposure 1.20 -> 1.02, hemi 0.78 -> 0.60, fill 0.30 ->
  0.42, deeper sky top/hor, grade sat 1.14 -> 1.30 and contrast 1.06 -> 1.16, vignette up. Dusk and
  night got the same treatment (dusk exposure 1.34 -> 1.14, night 1.56 -> 1.34). The city has colour
  and value range again instead of a cream wash.
- **The sunny palette is a TOY palette**: eight curated families (sand / clay / butter / slate /
  coral / olive / teal / blue) inside one lightness band with 32% high-chroma accents, instead of
  sand-and-cream. Dusk and dusk accents were saturated to match.
- **INVERTED-HULL OUTLINE on the kaiju.** Every mesh over 1.25 m of bounding radius gets a dark
  back-side shell at 1.055 (built once per `buildKaiju`, shares geometry, `renderOrder -1`). The
  creature now has a drawn silhouette from every angle on every sky — the single biggest change
  of the round.
- **Crest rebuild**: 6 large swept blades (was 7 small ones) with dark root collars, colour moved
  from plastic purple to hot coral (`Sprout` spike 0x7b3fd0 -> 0xff5a2e, `Frostbyte` 0xffffff ->
  0xff4f8f). It reads as a crest, not a comb.
- **Belly scutes**: four overlapping shrinking plates instead of one box, so the torso has a front.
- **FURY is a rim now, not a repaint**: body emissive 0.55 -> 0.17, aura 15/23 m -> 10.5/16 m at
  0.30 opacity, screen tint 0.42 -> 0.26. The monster stays readable while glowing.
- **Dust shader rewritten**: size clamped to 2-64 px at 190/z, firm body with a darkened rim
  (`smoothstep(1,0.42)` squared) — puffs, not bubbles.
- **Shock rings are normal-blended** now, so ROAR / SLAM / FURY finally throw a visible ring on the
  ground in daylight.
- **CONTACT SHADOW**: a soft ambient pool under the kaiju that tracks yaw, shrinks and fades with
  altitude, and is halved at night.
- **CAMERA**: arm 38 -> 45 m, look point 14.6 -> 16.8, dolly floor raised from 0.44 to 0.66 with the
  last resort CLIMBING (3/6/9 m) instead of collapsing, plus a hard `camS.dist >= CAMD*0.62` floor.
  The whole silhouette plus the street now stay in frame on the tight night cities. Flank bias
  1.48 -> 1.30 rad so the face is more in shot.
- Verified with shot.mjs: menu, level 1 walk / RUSH / ROAR, night level 7 with a mutator, FURY, win
  card. **Zero console errors, 60 fps.**

## Still weak (round 23 starts here)
- **The flank is still rear-ish.** Measured `orb - camYaw` swings 100-260 deg because `camS.orbit`
  is compared against the SOLVER's angle, not the monster's `P.yaw`; when the body turns faster
  than `camYaw` you get the back again. A hard rule ("orbit = P.yaw + PI +- 75 deg, flip only on a
  >100 deg body turn") would finally fix it. Still the #1 visual complaint.
- **The kaiju is still a stack of rounded boxes** — the outline hides a lot of it, but there is no
  neck curve, the arms are sausages with claw cones, and the legs are two boxes each.
- **Facades are one repeated tile.** Every tower is the same window grid at a different tint; no
  roof furniture visible from the street, no signage, no colour blocking between floors.
- **The park / city edge is empty**: walk to a corner and you get a flat green plane and giant
  cones. Needs a treeline, a seawall or a real boundary read.
- **The head is small** for a 20 m monster and the jaw barely opens on ROAR (the roar pose is a
  tilt, not a gape), so the money shot has no face.
- **Dust is better but still light-coloured** on the sunny sky; the roar rings could be darker/warmer.
- **Civilians are capsules, cars are boxes** (R13 carry-over) — the last prototype-looking things.
- **Worms have no ground hole** and no slam telegraph (R18). **Mutators are fair, not fun.**
- **Level 1 is short** (~18 s of autopilot). Target or trample rate wants a tuning pass.
- **No touch/gamepad support.** **Sound is sparse on success.**
