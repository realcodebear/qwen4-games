# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 13 levels, 3 skies,
4 skins, 3 difficulty settings, stars + best scores in localStorage, `#all` unlocks everything,
`#lv7` boots straight into level 7.

## Rounds 1-8 (kept, summarised)
- **R1** camera solver, camera-relative WASD, variable jump, slam, monster rig, trample + topple + rubble,
  leading enemy shots + global fire gate, HUD chips + minimap + threat arrows, pause.
- **R2** art direction: per-instance facade UV patch, podiums, roof caps, AC units, contact shadows,
  sky shader, asphalt + crosswalks, procedural hide, desaturated debris.
- **R3** ATOMIC BREATH, ROAR, artillery silos with ballistic shells, MECHA-GORILLA boss, night sky,
  camera-in-wall fix, persistent rubble, level select.
- **R4** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows, killable gunships,
  adaptive score + ambience + heartbeat, slow-mo, grid level select.
- **R5** camera rewritten as a line-of-sight solver, HUD consolidated, local tactical minimap, stars +
  end panels rebuilt, SOUND/BLOOM/SHAKE settings.
- **R6** camera re-graded (weighted sight lines), beam cam broadside, dust rebuilt, destruction slabs,
  objective arrows for MECH/SILO.
- **R7** film grade pass (split tone, vignette, grain, per-sky), city BOWL, menu diorama, sphere-swept
  tail, coloured minimap, `#endCard` result card, paved spawn plaza.
- **R8** HUNTER DRONES (new enemy, level 12/13 + alert escalation), levels 12-13, mech phase-2 OVERDRIVE,
  per-building facade variation + shopfronts, popup system rebuilt (cap 10, clamped below the HUD band),
  score rebalance, compact level-select typescale.

## Round 9 (this round) — FUN, DEPTH, JUICE
Reviewed with 15 shot.mjs passes: start, level select, L1/L2/L5/L9/L12/L13, walk/rush, beam, roar,
slam, fury, waves, pause, win panel, fail panel.

### The 10 worst things found
1. **The camera sat BELOW the monster's head** (CAMH 12.5 vs a 38 m kaiju). Every shot was the back of
   the head filling the middle of the screen with the city hidden — you could not read the street ahead.
2. **No payoff for destroying things.** Wrecking gave money and charge but no escalating state; the loop
   was "press keys, watch numbers" with no climax and nothing to build towards inside a level.
3. **The whole army spawned in the first second.** Level 13 dumped mech + drones + silos + jets on the
   spawn plaza immediately; the first 20 s was unsurvivable and every later level started flat.
4. **Zero audio identity.** One ambience bed + generic beeps: no fury moment, no wave siren, no drone
   motif, no bolt sound — every event sounded like the last one.
5. **No difficulty setting.** A new player and a veteran got the same 95 s clock and the same damage.
6. **Drones had no minimap blip** — the newest enemy was invisible on the map and at night read as a
   dark disc, so the objective "SHOOT DOWN THE HUNTER DRONES" could not be hunted.
7. **Wide popups clipped off the left edge** ("DRONE DOWN!" was cut in half at x=0). The clamp used a
   fixed 110 px margin regardless of the popup's real width.
8. **The end card had 4 stat tiles in a flex row** that wrapped 4+1 as soon as a 5th was added.
9. **Stale UI text**: "Press 1-9 to jump straight in" with 13 levels; the start screen never mentioned
   the two mechanics that were actually the most fun.
10. **No camera escape from street canyons.** When every candidate was walled in the solver shoved the
    lens into the gap at 15 m with the monster half-hidden behind a tower face.

### What changed
- **NEW SYSTEM — RAMPAGE meter and KAIJU FURY (E).** Every wreck, car, tank, heli, drone, silo and the
  mech fills a gold meter (combo-scaled, slowly decays when idle). At 100% press **E**: 11 s of FURY —
  the monster swells and pulses, trample damage x2.4, breath is free, damage taken x0.4, speed +32%,
  gold screen tint, "KAIJU FURY!" banner, shockwave + spark column, hit-stop, flash, roar chord.
  Furies used are counted on the win card. This is the round's core hook: the meter turns "walk around
  smashing" into "build to a burst, then spend it".
- **NEW SYSTEM — THREE-WAVE ARMYROLLOUT.** Every level's tanks/helis/jets/silos/drones are now split
  50/30/20 across waves at 0%, 45% and 76% of the clock. Wave 2 and 3 announce themselves
  ("WAVE 2 — REINFORCEMENTS INBOUND"), fire the new siren, flash the screen and re-label the alert
  chip. Level 13 now opens with half the army and no instant mech (it lands at 9 s), so the opening is
  survivable, and the back half of every level escalates instead of going quiet.
- **Difficulty option** (SOUND / DIFFICULTY / BLOOM / SHAKE on the start and pause screens):
  CASUAL (1.3x clock, 0.6x damage), KAIJU (default), NIGHTMARE (0.8x clock, 1.45x damage, slower rage).
  Saved in localStorage; clock, damage and rage gain all read from it.
- **Camera re-graded for readability**: CAMH 12.5 -> 19, CAMD 35 -> 41, so the lens looks DOWN over the
  shoulders at the block instead of up the monster's back. Verified on levels 1/2/5/12 — the city, the
  goal ring and incoming threats are all readable now, and the monster still reads as huge.
- **Camera canyon escape**: a third fallback tier climbs the lens to +22/+30/+40 m at full distance when
  every ground-level candidate is still blocked, instead of jamming into the gap.
- **Audio identity**: new `fury`, `rageFull`, `wave`, `drone` (lock-on chirp), `bolt` and `star3`
  motifs; drone lock-on and every drone bolt now have their own sound.
- **Drone minimap blips** (cyan, white ring while a burst is charging) so the hunt is playable.
- **Popup clipping fixed** — each pop-up measures its own width once and clamps inside the viewport.
- **End card** stat grid is now an auto-fit grid (5 tiles lay out cleanly); FURIES UNLEASHED added.
- **UI text fixed**: level-select no longer says "Press 1-9"; start screen documents RAMPAGE/FURY and
  the wave system; the in-game hint bar lists E.

Verified: start -> select -> L1/L2/L5/L9/L12/L13, walk, rush, breath, roar, slam, fury, wave 2 spawn,
pause with difficulty, win card, fail card. **Zero console errors** in every pass.

## Still weak (round 10 starts here)
- **The streets are still dead.** No pedestrians, cars respawn instantly, big empty plazas. This is the
  loudest remaining "unfinished" tell — instanced fleeing civilians would fix it.
- **Dusk is monochrome.** Level 5-6/9/13 are an orange wash; bloom on the windows blows the highlights
  out and the palette loses its separation. Needs a per-sky bloom threshold / exposure re-grade.
- **FURY is currently a stat stick.** It should also change the feel: bigger stomp radius, a visible
  aura mesh, faster roar cooldown, and a short slow-mo on activation.
- **Objective arrows can land under the vitals card** (the SILO arrow was drawn behind KAIJU HP).
- **No pedestrians / no crowd bonus**, so "flatten the city" has no civilian stakes.
- **Waves are uniform.** A wave could bring a *new* idea instead of more of the same (a drone flight,
  a mech-lite walker, a bridge-collapse hazard).
- **No combo that links goals together**, no goal-rush timer, no procedural goals.
- **The grade is global** — `uFlash` is still unwired, so a slam flash and a night street get the same
  treatment.
- **No touch or gamepad support.**
- **Shopfronts are still flat boxes**: no door, no signage.
