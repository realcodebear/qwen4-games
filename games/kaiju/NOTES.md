# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR. Flatten X% of the
city before the clock dies **and clear the level's BONUS GOALS**. 11 levels, 3 skies, 2 boss levels' worth of
escalation, 4 skins, stars + best scores in localStorage, `#all` unlocks everything.

## Rounds 1-3 (kept, summarised)
- **R1** camera crane/orbit solver, camera-relative WASD, variable jump, slam dive, monster rig, trample +
  wobble/topple/rubble, leading enemy shots + global fire gate, HUD chips + minimap + threat arrows, pause.
- **R2** art direction: per-instance facade UV patch (128 px = one floor x one bay), podiums, roof caps, AC
  units, contact-shadow decals, camera safety net + menu hero camera, sky shader (sun disc / haze / hills),
  asphalt + crosswalks + sidewalks, procedural hide, desaturated debris.
- **R3** ATOMIC BREATH (charge meter, beam cam), ROAR (13 s cd), artillery silos with ballistic shells,
  MECHA-GORILLA boss, 3 new levels + night sky, camera-in-wall fix, persistent rubble, readable popups,
  compact level select.

## Round 4 (this round) — fun, depth, goals, juice
Reviewed with 16 shot.mjs passes (start, select, L1/L3/L4/L5/L6/L9/L10/L11, dash, breath, win, lose, boss).

### The 10 worst things found
1. **No objective variety**: all nine levels were "flatten X%"; silos, helis and the mech were optional set
   dressing you could ignore with no cost.
2. **No skill input**: walk + jump + two cooldown buttons. Nothing rewarded fast, aggressive play.
3. **Camera too high and far** (CAMH 20.5 / dist 40): the kaiju read as a small toy seen from an RTS height.
4. **Beam cam lost the monster entirely** — it parked behind/inside a wall and you watched a white wedge.
5. **Nothing glowed**: no post-processing, so the beam, the moon and the windows were flat paint.
6. **Night was flat**: no street lights, no lit-window emissive, city read as "grey boxes at dusk".
7. **The game was silent apart from SFX**: no ambience, no score, no escalation, no low-health tension.
8. **Helicopters were invulnerable** — a whole enemy type you could only dodge.
9. **Rewards were money-only**; stars ignored everything the player had actually achieved.
10. **Level select broke at 11 levels** (title clipped, grid overflowing the viewport).

### What changed
- **BONUS GOAL system (new depth layer).** Every level now carries 1-2 side goals — wreck the silos, shoot
  down the gunships, kill the tanks, reach chain x8, bring down the mech — shown as animated chips under the
  level name with live counters. Completing one pays $600+200n, +28 charge, a shockwave, a star sting and a
  banner; clearing **all** of them pays +$1500 and renames the win panel **PERFECT RAMPAGE**, and now also
  grants the middle star. Goals are listed on the level-select card, on the win panel and on the fail panel
  (✔/✘ per goal) so a failed run tells you exactly what you missed.
- **TRAMPLE RUSH (new mechanic, SHIFT).** A stamina-costed dash: 0.42 s at 48 u/s, 3x building damage,
  knocks tanks into cooldown, flattens cars, chips the mech, throws a dust/spark wake, FOV + speed-line
  overlay, hit-stop and a "RUSH!" pop. Stamina bar under the HP bar; regenerates faster on the ground.
  This is the missing "get across the city fast and hard" button and the reason to chain attacks.
- **Camera rework.** CAMH 20.5→15.5, distance 40→33, look-at lowered and pushed forward: the monster now
  fills a third of the frame. Occlusion ray-march went from 8 to 12 samples with a fatter radius. The
  **beam cam is now broadside** (orbit locked to ±1.42 rad of the monster's facing, chosen at fire time,
  distance 54, framed on the middle of the beam) instead of behind it — you finally see kaiju + beam in
  profile. Also fixed a real bug: the chase-yaw lerp and the beam-yaw lerp were fighting each other, so the
  beam camera settled at ~halfway between behind and broadside.
- **Post-processing.** EffectComposer + RenderPass + **UnrealBloomPass** + OutputPass, with per-sky strength
  / threshold (day 0.26 @ 0.94, dusk 0.38 @ 0.88, night 0.50 @ 0.86). Wrapped in try/catch with a
  `composer==null` fallback to direct rendering, and `window.DBG.fx(false)` to A/B it.
- **Night and dusk actually look like night.** New emissive twin of the facade tile (window rectangle only)
  wired through `emissiveMap` with the same per-instance UV patch (`vEmissiveMapUv = vMapUv`), intensity
  0.62 at night / 0.30 at dusk / 0 at noon; plus ~200 instanced street lamps with additive halo sprites in a
  group that only exists after dark. Day fog pushed back (240/620) so the palette stops washing out.
- **Killable gunships.** Helicopters have HP (70 x level hpMul), take breath / roar / slam damage, and die
  with a spinning, smoking, crashing wreck that explodes, scorches and leaves rubble. They are the target of
  three level goals now.
- **Audio.** Looping city ambience (filtered noise + 46 Hz drone) started with the audio context, an
  **adaptive score** — an 8th-note bass sequencer in a minor pentatonic whose tempo rises with the alert
  level and which adds a hi-hat and top-line stab once the army escalates — a low-health **heartbeat** under
  38 HP, and **M** to mute.
- **Two new levels**: 10 *Airspace Denial* (5 gunships, "clear the sky") and 11 *Silo Sweep* (4 silos +
  chain x10, night). Level 9's mech target dropped 30%→26% so the boss goal is the point of the level.
- **Two new monsters** would need more stars; skin unlock thresholds untouched. Save padded to 11 slots.
- Juice: slow-motion (0.34x for 1.1 s) on the mech kill, speed-line overlay on rush, goal-completion
  sparkle burst, `objpop` pulse on objective chips (renamed — the old `pop` class collided with the global
  floating-text style and was rendering goal chips as giant gold text off the left edge of the screen).
- Level select re-laid out as a 4x3 grid that fits 11 levels with the goals line visible.

Verified: all 11 levels start and run, fresh (non-`#all`) player flow works, zero console errors, 60 fps
with bloom on the heaviest level.

## Still weak (next round starts here)
- **No difficulty curve tuning pass.** Level targets/times/hpMul were inherited from round 3 and only
  level 9 was retouched; nobody has verified that level 6 is harder than level 5 in practice.
- **The mech is still a straight-line AI** with one stomp and no second phase or weak point; with the new
  goals it is now mandatory, which makes its crudeness more visible than before.
- **Camera still gets a rooftop in the bottom third of the frame** in dense districts — better, not fixed.
  There is no "keep the boss/objective in frame" bias at all.
- **No pedestrians, trees and props are still indestructible**, cars still respawn instantly.
- **The kaiju has no face read from the chase camera** most of the time (it reads beautifully in level 10's
  framing and terribly in others); no head look-at-target.
- **Goals are static**: no procedural/weekly goal, no combo between goals, no "goal rush" bonus timer.
- **Bloom is on by default with no quality setting**; on a weak GPU there is no way to turn it off in-game.
- **No touch / gamepad support**, and no settings screen (audio, camera distance, screen shake).
