# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. Now **8 floors**, **5 wisp species**, an **endless Vigil mode**, combos,
3 hearts, 1-3 stars per floor, best scores saved.

## Round 0 (original build)
WASD + drag-look + click-snap, seeded floors, chandeliers, portraits, particle pool, Web Audio,
level select with stars/locks, `#all`.

## Round 1 — bugs, controls, camera, game feel
Fixed inverted W/S, black room, egg-shaped wisps, aim feedback (lock-on brackets, ring, hit
marker, MISS), pointer lock + sensitivity + sprint + spirit sense + pause, damage telegraph /
knockback, smoother camera, start grace, per-level disposal, `__dbg()` / `__aim()` hooks.

## Round 2 — art direction pass
Rebuilt the spectre (hood + face cavity + vapour shader), fixed a black-screen grade bug (missing
`OutputPass`, reversed smoothstep), added a film grade pass, a real volumetric beam cone, a much
richer room (parquet, rugs, pillars, bookcases, fireplace, moonlit windows), a warm/cool palette,
real chandeliers, a viewfinder HUD and a captured-polaroid filmstrip.

## Round 3 — NEW CONTENT (this round)
The brief was "add real content". Shot the game first (menu, floors, play, sense, win, lose, each
new species) and then rebuilt the enemy system around species instead of two hard-coded types.

1. **A real species table (`SPEC`)** replaces the old `type: 0|1`. Every species has its own
   colour set, silhouette, hit points, speed, score and behaviour, and the lock-on ring now reads
   `16 m · SPLITTER ●●` instead of the old (wrong) "SPLITTER" label on sprinters.
2. **SPRINTER** (violet, red eyes) — unchanged mechanic, now data-driven, with ragged sleeves.
3. **LURKER** (pale, new): invisible unless it is inside the flashlight cone. It *freezes while
   lit* and only moves in the dark, then lunges — and the lunge reveals it (fair telegraph). You
   cannot lock on to it or capture it while it is dark ("NOTHING THERE" on a snap). Introduces the
   flashlight as a weapon, not just a light.
4. **SPLITTER** (teal, new): three orbiting shards tell you what it is; capturing it does not end
   it — it **breaks into two bonus SHARDs** (small, fast, extra points + polaroids). Fixed a real
   bug this exposed: `for (const g of ghosts)` saw the new shards mid-iteration and instantly
   ate them; the snap now iterates over a roster snapshot.
5. **WARDEN** (crimson, new, 1.55x scale): iron collar, chains and a spiked crown, always hunting
   (34 m aggro vs 14 m for the rest), **two snaps to kill** — the first staggers it, shatters its
   crown and knocks it back (+60), the second captures it for 320.
6. **Two new floors: 7 THE CRYPT and 8 THE BELL TOWER**, and every floor's mix is now declared as
   `mix: 'wisp:3,sprinter:3,lurker:2,…'`. The floor-select cards list the species on each floor,
   and the in-level objective line calls out the **NEW:** species a floor introduces.
7. **New mode — THE VIGIL** (endless): button on the menu, plays in the Library, waves that never
   stop. Wave composition ramps by formula, a banner announces each wave with a one-line hint,
   clearing a wave pays `200 × wave`, a soul comes back every 4th wave, spirit sense refills, and
   the best score is saved (`save.vigil`, shown on the menu and on the game-over panel).
8. **Debug hooks for testing**: `__start(floor, vigil)`, `__spawn(kind)`, `__snapAll()`, `__hurt()`.

Problems I saw in the round-3 review shots and also fixed:

9. **Everything was too dark to read** (round 2 over-corrected): exposure 1.15 → 1.34, brighter
   ambient + hemisphere, and a soft cool directional fill so corners and the ceiling are never
   pure black. The room now reads while the flashlight still carves it.
10. **Wisps were thin shrimp at 16 m.** Widened the lathe profile (real shoulders), +12% base
    scale, and a brighter rim term in the shader. Sleeves on sprinters/splitters break the cone.
11. The right HUD (hearts / spirit sense) was clipped by the screen edge — it is now a proper
    framed panel like the left one.
12. A wisp in your face white-screened the whole view; the near-fade now scales with the wisp's
    size (the 2.8 m warden used to fill the screen).
13. Menu decorative wisps drifted right behind the buttons; they now sit outside the menu camera
    orbit, and the menu shows a bestiary strip explaining all five species.
14. Floors 7-8 were brutal in testing (2 hearts lost in 7 s): top-floor speeds trimmed and warden
    aggro reduced from 34 across the map to a corridor-length hunt.

## Still weak (start the next round here)
- **The lurker's dark state is still nearly invisible.** It is fair (it reveals on the lunge) but
  you can walk into one in a dark corridor. It needs a cue: a cold breath sound, a faint floor
  frost decal, or a shimmer on the silhouette.
- **Floating texts collide** — "WAVE CLEAR +400" can sit on top of the wave banner, and two
  captures in one flash overlap each other. Needs a small vertical stagger queue.
- **No music**, only a drone; the endless mode especially wants a rising pulse per wave.
- **The warden reads as a red blob up close** (its crown looks like ears). Its silhouette wants a
  proper helm and maybe a light in the chest.
- **Only one arena per mode.** The Vigil always plays in the Library; rotating arenas per 5 waves
  (or a fog/lamp rule change) would keep it fresh.
- **No per-species scoring feedback on the HUD** — a small "legend" during play would help new
  players remember what a splitter does.
- Level pars are still guesses for floors 7-8; a full 8-floor run has not been played at speed.
- The floorboard texture still repeats visibly on the 62 m tower floor.
