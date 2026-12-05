# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 13 levels, 3 skies,
4 skins, 3 difficulty settings, stars + best scores in localStorage, `#all` unlocks everything,
`#lv7` boots straight into level 7.

## Rounds 1-9 (kept, summarised)
- **R1** camera solver, camera-relative WASD, variable jump, slam, monster rig, trample + topple + rubble,
  leading enemy shots, HUD chips + minimap + threat arrows, pause.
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
- **R8** HUNTER DRONES, levels 12-13, mech phase-2 OVERDRIVE, per-building facade variation + shopfronts,
  popup system rebuilt, score rebalance, compact level-select typescale.
- **R9** RAMPAGE meter + KAIJU FURY, three-wave armyrollout, difficulty setting, camera re-grade
  (CAMH 12.5→19), canyon escape tiers, audio motifs, drone minimap blips, popup clipping fixed.

## Round 10 — what happened
(kept the game working; this round's notes were folded into round 11 — no separate record.)

## Round 11 (this round) — BUGS, CONTROLS, CAMERA, GAME FEEL
Reviewed with 20+ shot.mjs passes: start, level select, L1/L2/L5/L7/L9/L13, walk, rush, leap,
slam, breath (day + dusk), roar, fury, pause, win card, fail card, plus DBG.cam()/probe() traces.

### The 10 worst things found
1. **The camera framed the monster's own back.** The look point was only 5 m ahead of the chest, so
   40 m of back-and-tail sat in the middle of the screen and the block you were walking into was
   hidden behind the head. Every screenshot was "green wall in the centre".
2. **The kaiju had no head.** The head sat on the shoulder humps, so from the chase camera (95% of
   play time) the silhouette was a green lump with a worm tail. No neck at all.
3. **The tail was as wide as the hips** (r 2.05 at the base) — it read as a second creature.
4. **TRAMPLE RUSH looked like walking.** The shockwave and dust all fired in the first 0.42 s and
   nothing persisted: no wake, no trail, no FOV punch. The signature mobility move had no identity.
5. **ATOMIC BREATH was a toothpick.** A 1.3 m core cylinder 60 m away is ~3 px wide, it ended in
   nothing (no impact flare, no scorch, no embers, no rumble), so the marquee attack looked like a
   laser pointer smear.
6. **FURY was invisible.** The meter emptied, a banner said KAIJU FURY and the monster looked
   *exactly* the same. Nothing on screen told you the 11 s was running.
7. **The SLAM left no mark** — no crater, no thrown slabs, no grit wall; the heaviest action in the
   game was the least visible one.
8. **Threat / objective arrows landed on top of the HUD** — DRONE and SILO labels were drawn behind
   the bottom hint bar and the RAMPAGE arrow ran off the right edge with half its text cut.
9. **Nothing in the world said where to rampage.** The minimap showed the dense district, the world
   showed nothing, so the first 10 s was "walk around until something breaks".
10. **On the tight levels a single tower swallowed the monster** (L13 opening: screen was rooftops,
   kaiju invisible) and the lens could end up hugging a wall face, which filled a third of frame.

### What changed
- **Camera re-framed**: look point now LEADS the run (`5 + speed*0.68`, +6 while dashing) and sits
  higher (CAMH 19→24, CAMD 41→52, look y 13.5), so the monster drops into the lower third and the
  street ahead is readable. FOV base 59→57 with a +8 dash kick.
- **NEW — the city parts for the kaiju in play** (`lensPart`): any standing tower that slides between
  the lens and the monster sinks out of the way and rises again, the same trick the menu diorama
  already used. The monster can no longer be hidden by a building.
- **Camera wall-hug fix**: the safety net now shoves the lens out sideways as well as up, so it
  never sits 2 m from a facade. Climb-out tiers cut from +22/30/40 m to +12/18/26 m (no more
  bird's-eye rooftops on L13 now that occlusion is solved properly).
- **Kaiju silhouette rebuilt**: real neck column (head lifted ~2 m clear of the shoulders), tapered
  tail (base radius 2.05→1.72, longer segments), tighter shoulder humps, breath mouth moved to the
  new jaw. It finally reads as a monster from behind.
- **ATOMIC BREATH re-built**: beam radius ~3x (core 2.6 / sheath 4.4), brighter sheath, a real impact
  flare that grows when it connects, continuous ember + steam at the impact point, scorch decals and
  shockwave rings dropped at the hit, and a continuous low rumble while it burns.
- **KAIJU FURY now has an identity**: molten emissive body + spines, a pulsing heat aura shell, a
  gold point light, an expanding scorch ring rolling out across the street every 0.34 s, heat rings
  of dust and embers, and a 0.55 s slow-mo on activation. Cleared on the result card.
- **TRAMPLE RUSH has a wake**: a rolling trail of shockwave rings + grit bursts + thrown sparks
  behind the heels for the whole dash, plus the FOV kick.
- **SLAM lands like a bomb**: crater scorch, a third shockwave ring, a 14-puff grit wall and 8 thrown
  slabs radiating from the impact, on top of the existing shake/hit-stop.
- **RAMPAGE BEACON**: a pulsing gold column + ground ring marks the district worth flattening (the
  minimap's target), plus a `RAMPAGE` off-screen arrow so the goal is findable from any angle.
- **Arrow keep-out zones**: arrows are pushed out of the hint bar, vitals card, top chips and
  minimap, then clamped inside the viewport so labels can never be cut.
- **Dusk re-graded**: stronger, cooler fill + hemi and lower exposure so the monster and the
  buildings separate instead of washing into one orange mass.

Verified: start → select → L1/L2/L5/L7/L9/L13, walk, dash, leap, slam, breath (day + dusk), roar,
fury, pause, win card, fail card. **Zero console errors** in every pass.

## Still weak (round 12 starts here)
- **The streets are still dead**: no pedestrians, cars respawn instantly, plazas are empty. Instanced
  fleeing civilians + a crowd bonus is still the loudest missing piece.
- **The dusk/night grade is better but still monochrome**; the beam at dusk blows out to white and
  the neon level needs its own bloom threshold.
- **The camera still climbs on the densest levels** — occlusion is solved, but the LOS solver's
  discrete angle search makes the orbit jump when it re-rolls every 0.22 s.
- **No touch or gamepad support.**
- **Waves are still "more of the same"** — no new idea per wave.
- **Shopfronts are still flat boxes** (no door, no signage); roofs are bare.
- **No combo that links goals together**, no goal-rush timer, no procedural goals.
- **The beacon can point at a district 90 m away** through a canyon; it needs line-of-sight or a
  closer fallback.
