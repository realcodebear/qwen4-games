# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls, armoured **shellbacks**,
tunnelling **sandworms**, floating **tide jellies** and healing **reef medics** attack your sandcastle;
you place sand walls, bucket cannons, beachball mortars, shade parasols, sun ray lenses and crab traps.
Fixed self-framing orbit camera over a fully 3D island. 15 beaches + an **Endless Tide** bonus mode.

- Core loop: 15 beaches (3-6 waves), shell economy, 3 tower upgrades, 1-3 stars by castle HP,
  gold badge at 100%, Endless mode with a saved best tide + score.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, beam, sx, setel, **draft,
  power, ring, rings, zoom**).

## Rounds before marathon-sandcastle-R11 (summary)
- **R00-R02** built the game: 6 tower types, wall-blocking AI, predictive lobs, pooled particles /
  chunks / rings / floats / HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop;
  then camera rig, ghost footprint + keep-out, art direction (shader ocean, sand + bump map, PMREM
  env, ACES, sky dome, signboard HUD).
- **R03-R06** content + camera: shellback, sandworm, sun ray beam, crab trap, beaches 9-12, unlock
  curve, score/medals/GOLD, mission strip, ambience; real terrain mesh, sea depth ramp, end screens,
  camera rewrite (ellipse fit + `setLift`), HUD declutter, title screen rebuilt.
- **R07** coast wobble shared with the sea shader, dunes, islets, fog fixed (islet-only).
- **R08** tide jelly, reef medic, beaches 13-15, ENDLESS TIDE with `genWave`, instanced boulders /
  sea grass / driftwood, trap warning stakes, `airOf(e)`.
- **R09** tide powers (Q Tidal Wave / E Sand Mend), 3-card tide gift draft (12 perks), wave
  escalation + FINAL WAVE + king crab sting, camera refit, damage numbers, castle damage state.
- **R10** enemy models were rebuilt into real crabs/hermits/worms/jellies/medics (that is why the
  "plush blob" note is gone) — this round focused on what those models exposed.

## Round 11 (this round) — BUGS, CONTROLS, CAMERA, GAME FEEL
### The 10 worst problems I saw (screenshots + code) at the start of the round
1. **Rings were invisible almost everywhere.** `ring()` put every expanding ring at a flat
   `y=.14`, but the dune relief goes to `.075` and the castle apron is higher: the whole Tidal
   Wave power, the boss sting and the burrow telegraphs were hairlines buried in the sand.
2. **Ring geometry was a .18 annulus** — at gameplay zoom that is a 1px line, so even the visible
   rings read as nothing.
3. **Tidal Wave (Q) felt like nothing happened.** No visible foam, pale cyan on pale sand.
4. **Bucket cannon shots were a blink** (20 u/s, tiny sphere, one trail particle) — you could not
   see which tower hit what, so damage felt random.
5. **Hits had no feedback** unless the enemy died: no number under 10 dmg, no spark, no flash pop.
6. **Every enemy allocated ~25 geometries + ~12 materials per spawn and nothing was ever disposed**
   (a fresh `SphereGeometry` per crab, per shot for the water drop). An endless run leaks for
   its whole length; 264-369 draw calls in a busy wave.
7. **Crabs and hermits were the same red/orange plush blob** and a crowd swallowed the castle whole
   (separation radius `.82` of the sum, spawn scale 1.35 for everything).
8. **Burrows were flat black holes** (`0x2a1a0e` disc) — six voids punched in the render on the
   later beaches.
9. **The whole frame was one pale pastel value**: hemi .8 + sun 2.15 + env .42 + sea haze starting
   at d=25 washed the island, the sand and the sea to the same milk.
10. **No camera control at all** and no cursor feedback: you cannot zoom in to read a crab or a
    build spot, and nothing told you a tower was clickable.

### What changed
- **Geometry cache** (`SPH/CON/CYL/TOR/CIR/RING`): every static geometry in the game is now created
  once and shared. No more per-spawn / per-shot allocation, no leak. (One shared `DROP_MAT` too.)
- **Ring system rebuilt**: thicker annulus (`.62..1`), `depthTest:false`, opacity curve raised, and
  `ring()` now lifts to `terrainY(x,z)+.22` instead of a flat `.14`. Decals lift with the terrain.
  Every telegraph, boss sting, splash and power in the game is visible now.
- **Tidal Wave rewritten visually**: three foam fronts at different speeds (white + saturated cyan,
  the old pale blue disappeared a third of the way out), a 13-unit wet decal wash across the beach
  and ~2x the water spray.
- **Combat feedback**: bucket drops are bigger, slower (13 u/s) and leave a real trail; a muzzle
  burst fires with every shot; every hit ≥6 dmg shows a number plus a white spark.
- **Enemy read**: crabs are two-tone (bright carapace, dark ridged top, pale speckles, dark pincer
  points, bigger eyes); hermits carry a big pale spiral shell so they read as snails from above;
  spawn scale 1.35 -> 1.14 (hermit .98); separation radius `.82 -> 1.12` of the sum, so a crowd
  forms a ring instead of a lump on the castle.
- **Lighting/colour contrast pass**: hemi .8 -> .56, sun 2.15 -> 2.55, env .42 -> .5, sea haze moved
  from 25..54 to 34..74. The island is warm sand on deep blue water instead of one pastel wash.
- **Burrows** got a warm radial-gradient shaft texture + lighter rim instead of a black void.
- **Camera**: mouse wheel / `Z` / `-` zoom (clamped .72..1.12 of the fit, smoothed), focus drift cut
  in half so the island no longer swims when a wave lands, reset on every level start.
- **Cursor state**: crosshair while a build card is selected, pointer over a tower.
- **Build spots**: three pulsing cyan pads between the burrows and the castle until the first tower
  goes down — the first 10 seconds now say where to click.
- **Draft icons**: the perk cards used 3-letter text ("RPM", "ARM") — now inline SVG line icons on
  the perk gradient, with a pop on hover.
- **Beach 1 retune** (a real click-through lost the castle in 40s): 120 shells, 10s build, wave 1 is
  5 crabs at 1.5s, wave 2 10 at .95, wave 3 9 crabs + 5 hermits.
- Small: pause tip no longer reads "Next up: 1 of 3"; menu key line lists the zoom.

### Still weak (honest list for round 12)
- **Draw calls are still 250-370 in a busy wave.** The geometry cache stopped the leak but every
  crab is still ~25 meshes. Baking each foe into one merged geometry per kind (and instancing the
  crowd) is the next big perf + art win.
- **The crowd still hides the castle** when 8+ crabs reach it. Separation helped, but there is no
  x-ray/fade for the castle and no "castle under attack" screen treatment beyond the vignette.
- **Invalid clicks only give a small ground float.** A red ghost flash + a HUD shake would make the
  keep-out rules obvious; I confirmed real click-throughs failing silently at first.
- **The medic still reads as a pale shrimp blob** and the shellback as a shiny ball; only the crab
  and hermit got the R11 silhouette pass.
- **Towers do not react to the wave** (no glow, no tension), the sun ray beam is still easy to miss,
  and there is no hit-stop/impact on the castle beyond shake.
- **Endless ramp numbers are still untested guesses** (`1.19^i` count, `+.17` HP) and gifts make late
  tides easier than they should be.
- **No music**, only the ambience bed; a wave-driven intensity layer is still missing.
- The draft is unplaytested across a full 15-beach run, so the perk curve is still a guess.
