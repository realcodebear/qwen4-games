# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. 11 foe kinds (crab, hermit, gull, shellback, sandworm,
tide jelly, reef medic, king crab, **acid spitter**, **broodmother**, **sandhopper**) attack your
castle; you place sand walls, bucket cannons, beachball mortars, shade parasols, sun ray lenses and
crab traps. Fixed self-framing orbit camera, **17 beaches** + an **Endless Tide** bonus mode,
5 bonus goals per beach, 3-card tide gift draft, 2 tide powers.
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, beam, sx, setel, surf, draft,
  power, ring, rings, zoom, proj, why).

## Rounds before R14 (summary)
- **R00-R02** game built: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop; camera rig,
  ghost footprint, art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome).
- **R03-R06** content + camera: shellback, sandworm, sun ray, crab trap, beaches 9-12, unlock curve,
  score/medals/GOLD, mission strip, ambience, real terrain, end screens, camera rewrite.
- **R07-R08** coast wobble, dunes, fog fix; tide jelly, reef medic, beaches 13-15, ENDLESS TIDE,
  instanced decor.
- **R09-R10** tide powers, 3-card gift draft (12 perks), wave escalation, king crab sting, camera
  refit, damage numbers, castle damage state; enemy models rebuilt into real crabs/worms/jellies.
- **R11** bug + feel: shared geometry cache, lifted rings, combat feedback, two-tone crabs, tighter
  separation, lighting contrast, build-spot pulses, SVG draft icons.
- **R12** ART DIRECTION: ocean shader rewritten (depth ramp, one foam primitive, fixed hash), surf
  ribbons riding the real coastline, islets/clouds deleted, lighting contrast pass, HUD legibility.
- **R13** three new foe models + AI (spitter goo, broodmother, sandhopper) — **but they were never
  put in any wave**, which is what R14 had to fix first.

## Round 14 (this round) — FUN AND DEPTH
### The 10 worst things at the start of the round (26 screenshots reviewed)
1. **Half of every frame was empty ocean.** The island projected at 1.66:1 inside a 1.78:1 frame,
   so the vertical fit always bound first and the camera could never come closer: the beach filled
   ~55% of the width and every crab was a 20 px red speck.
2. **Three enemy kinds were dead content.** `spitter`, `brood` and `hopper` had meshes, AI (goo
   lobbing) and stats, but appeared in **zero** waves and zero endless pools. Late beaches were the
   same crab/hermit/gull + king mix as beach 2.
3. **The difficulty curve was flat in the middle.** Beaches 6, 7, 8, 11 and 12 introduced nothing
   new; only 9/10/13/14/15 did.
4. **No goals besides "survive N waves".** A cleared beach had nothing left to chase — no bonus
   objectives, no reason for a second run.
5. **HUD collision:** the INCOMING chip (top-left) sat exactly on top of the mission chips, and
   "4 enemies left" + "5 crabs" were on screen at the same time.
6. **The king had no health readout** other than a small world-space bar; the boss fight had no
   tension.
7. **The streak counter was decorative** (+1 shell per combo step, invisible in the shell total).
8. **Clearing a wave had no punctuation** — the last enemy died with the same feedback as any other.
9. **The level-select board did not fit 17 beaches** (title clipped off the top, Back off the
   bottom) and **the save loader threw the whole save away** if the level count changed.
10. **The end card was unstyled soup**: the goal rows inherited `#endbonus span` (yellow pills), and
    IRON SAND ticked green on a run where the player had built nothing.

### What changed
- **Camera pitch 37° → 31° (`EL_PLAY=.545`)**, fit limits loosened (x .995 / y .56), fit ellipse
  widened to 14.6 x 12.6/9.4. The width constraint now binds: the island fills the frame and every
  foe, tower and shadow reads ~1.7x bigger. This is the single biggest change of the round.
- **All three unused foes are live.** Retuned beaches 6 (hopper floods), 7 (acid spitters), 8
  (broodmothers + floods), 11 (spitters/broods/hoppers), 12; endless pool gains hopper (t5),
  spitter (t8), brood (t10). Names/colours added to `FOENM`/`FOECOL` so wave descriptions work.
- **Broodmother death now spawns 4 hatchlings** at her position (`spawnEnemy(...,{x,z})`), with a
  shell burst, ring, "THE SHELL BURSTS" sting — killing one in your gun line is a real mistake.
- **Two new beaches**: 16 Acid Tide (spitter siege) and 17 Brood Bloom (7 waves, hive + everything).
  Save loader pads instead of discarding old progress.
- **Bonus goal system** (`OBJ`, 5 goals: GOLD RUN / IRON SAND / BARELY SCRATCHED / EARLY BIRD /
  CRAB CRACKER). Three tick live as HUD chips (green + chime + float text when earned), all five
  pay score through `levelScore()`, and the end card lists every goal with tick or points left.
  Tracks `minHP` and `bestCombo` to drive them.
- **King boss bar** at the top under the castle HP bar, updated every frame (also during build).
- **Streak is a multiplier**: shells x(1 + .09 per combo step, cap +90%), with milestone stings at
  5/10/15/20/30.
- **Wave-clear punctuation**: hit-stop .22s, shake, zoom punch, flash, two-tone boom and a wide ring
  on the last kill of every wave.
- **HUD/layout**: INCOMING moved to the top-right, gold chip no longer repeats "100% · 100%",
  level-select board rescaled to fit 17 cards + the Endless card + Back on one screen.
- Title text updated (11 foes, 17 beaches, bonus goals).

### Still weak (honest list for round 15)
- **Beach 16/17 and the endless late tides are untested for balance** — 24 hoppers at .35 gap on
  beach 17 kills an undefended castle in seconds, which is probably right but is a guess. No
  playtest data on spitter damage (26 to a tower every 2.6 s is brutal if you have no mortar).
- **Draw calls are still ~1150** on a crowded beach (179 on beach 1). The foe-merge promise from
  R11/R12 is still unkept; instancing or merging each foe into one geometry is the big win left.
- **No music changes with the fight** — the ambience bed is static; a wave should raise it.
- **The end card is still a cream rectangle** on a dimmed scene; the win panel hides the island and
  there is no art direction beyond the new goal list.
- **Tower silhouettes are still similar blobs** (mortar vs sun ray vs bucket at a glance); only the
  parasol and trap read instantly. Distinct hats/flags per tower would fix it.
- **No in-run build variety guidance**: the gift draft offers 12 perks but nothing tells the player
  what their build is becoming.
- **Hoppers are visually mushy** — a flood of 20 yellow specks reads as noise, not as a swarm.
- Objectives are global (same 3 chips everywhere); per-beach objectives (e.g. "kill the king under
  30 s", "no leaks past the wall line") would give each beach its own identity.
