# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR. Flatten X% of the
city before the clock dies **and clear the level's BONUS GOALS**. 13 levels, 3 skies, 4 skins, stars +
best scores in localStorage, `#all` unlocks everything, `#lv7` boots straight into level 7 (test aid).

## Rounds 1-7 (kept, summarised)
- **R1** camera solver, camera-relative WASD, variable jump, slam, monster rig, trample + topple + rubble,
  leading enemy shots + global fire gate, HUD chips + minimap + threat arrows, pause.
- **R2** art direction: per-instance facade UV patch, podiums, roof caps, AC units, contact-shadow decals,
  camera safety net, sky shader, asphalt + crosswalks, procedural hide, desaturated debris.
- **R3** ATOMIC BREATH (charge meter, beam cam), ROAR, artillery silos with ballistic shells, MECHA-GORILLA
  boss, 3 new levels + night sky, camera-in-wall fix, persistent rubble, level select.
- **R4** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows + lamps, killable
  gunships, adaptive score + ambience + heartbeat, levels 10-11, slow-mo, grid level select.
- **R5** camera rewritten as a line-of-sight solver, HUD consolidated, local tactical minimap, stars +
  end panels rebuilt, SOUND/BLOOM/SHAKE settings.
- **R6** camera re-graded (weighted sight lines), beam cam broadside, dust rebuilt, destruction slabs,
  objective arrows for MECH/SILO.
- **R7** film grade pass (split tone, vignette, grain, per-sky), city BOWL + framing towers, menu diorama
  that sinks blocking towers, sphere-swept tail, coloured minimap, `#endCard` result card, best-score fix,
  camera height re-graded, paved spawn plaza.

## Round 8 (this round) — NEW CONTENT + READABILITY
Reviewed with 15 shot.mjs passes: start, level select, L1/L3/L5/L7/L9/L12/L13, beam, roar, slam, win/lose.

### The 10 worst things found
1. **Popup spam.** Up to 22 floaters at once; on a chain the screen was a pile of overlapping
   "+$221 / GOAL +$5280 / SHOT DOWN! / OBJECTIVE COMPLETE", and the slot offset could push them UP into
   the boss bar (clamp happened before the slot term).
2. **Score inflation.** b.h*11 per building plus a x2.4 chain cap = $8.6k in the first 20 s of level 5.
3. **Facade wallpaper.** Every tower repeated the identical window tile at the identical world size —
   at street height the whole skyline read as one texture. No ground floor at all.
4. **No street level.** The camera lives at ~20 m but every building was blank wall from 0 to roof.
5. **No new content since R4** — 11 levels, 4 enemy types, nothing new to fight.
6. **The mech was a one-note damage sponge**: straight-line charge, one stomp, same speed and cooldown
   from 100% to 1% hp, no arrow until it was close, and it ran the player over from the moment it spawned.
7. **Popups for a kill were duplicated** ("DRONE DOWN!" + "DRONE +$380" from the same event).
8. **Level 13 was unsurvivable at the start**: a full army plus the mech converged on the spawn plaza
   within 15 s with no grace window.
9. **HUD text lied**: "Eleven cities", "Press 1-9", level cards never listed the new enemy.
10. **Boss bar / chain chip / popups all fought for the same 100 px** at the top centre.

### What changed
- **NEW ENEMY — HUNTER DRONES** (level 12, the mech's phase-2 escort, and the alert-level-2 escalation of
  *every* level). Icosahedral hull, spinning trim ring, twin cannon pods, cyan under-glow, red sensor eye.
  They orbit the kaiju at ~25-32 m and head height, bob, and fire 2-round bursts. Killable by BEATH,
  SLAM, ROAR; they spiral down, crash, scorch and leave rubble. `DRONE` objective type + arrow label.
- **Tuned so they are a threat, not a cheat**: they launch from 66-110 m out, only ONE may lock on at a
  time (`droneGate`), the eye flares for 0.55 s before a burst (dodgeable), 5 dmg a bolt, and
  `clearEntities` opens every level with a 6.5 s grace window.
- **Two new levels** (NL 11 → 13): **12. Drone Storm** (night, 5 drones, DRONE ×4 + CHAIN ×10) and
  **13. Final Rampage** (dusk, BOSS + 2 drones + 2 silos). Level cards list the drones; start screen and
  hint text updated.
- **Mech phase 2.** At 50% hp: OVERDRIVE — boss bar turns red and pulses, label reads
  "MECHA-GORILLA MK.II — OVERDRIVE", core flares, speed 8→15, shells every 1.7-2.4 s, stomp every 3.8 s,
  and it calls in 2 hunter drones. Phase reset on every respawn.
- **Facade variation.** Bay width (2.4-4.6 m), floor height (2.9-4.8 m) and a UV phase are now per
  building (`aUvw.z` added in the vertex patch), so no two towers share a window rhythm.
- **Shopfronts.** New instanced glazing band + coloured awning on the podium step of every tower over
  11 m (hidden on collapse / when the menu sinks a tower) — the street level finally has detail.
- **Popup system rebuilt.** Hard cap 10, only 6 small ones, tiny "+$42" floaters rate-limited to 10/s,
  big popups evict the oldest small one, kill rewards no longer print a second floater, and every
  pop-up is clamped back BELOW the HUD band after the slot offset.
- **Score rebalance**: building value 11→5 / metre, chain cap 2.4x→1.8x with a gentler 10% step,
  goal reward 600+200n → 350+120n.
- **Mech pacing**: holds at 58 m instead of charging from 34 m, contact damage 26→15/s.
- **Level select refit**: 13 cards overflowed the 720 px viewport and clipped the title; the whole
  screen got a compact typescale (and `#selScr` scrolls as a safety net).

Verified: start → select (13 cards) → L1/L3/L5/L7/L9/L12/L13, beam, roar, slam, boss bar, lose panel.
**Zero console errors** in every pass.

## Still weak (round 9 starts here)
- **No pedestrians / civilians.** Streets are still empty between wrecks; cars respawn instantly.
- **Level 13 is still brutal for a passive player** — a real player can fight the mech, but the opening
  20 s stacks drones + silos + jets on the spawn plaza. Needs a staged army rollout, not just a grace timer.
- **Drones have no telegraphed sound motif** and no minimap blip; at night they read as dark discs.
- **Camera still cranes up in the densest blocks** (L9/L10/L13). A "step the lens around the block"
  (3 low yaw offsets before any lift) is still not implemented.
- **No difficulty / assist option**, no touch or gamepad support.
- **Audio is still one ambience bed**: no per-sky music variation, no distinct drone/silo motifs.
- **Goals are static** — no procedural goals, no goal-rush timer, no combo that links goals together.
- **The grade is global**: a slam flash and a night street still get the same treatment (`uFlash` unwired).
- **No drones in levels 6-11** unless the alert escalates — the new enemy is easy to miss in a normal run.
- **Shopfronts are flat boxes**: no door, no signage, no per-building colour logic beyond the awning.
