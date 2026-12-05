# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 12 shifts + endless, 1-3 medals by
time left **and** two bonus contracts per shift.

## Older rounds (summary)
* **R1** — real gantry crane, one-button SPACE loop, ground reticle, chain-combo bonus time, 8 levels,
  pause, best-kg save, level grid with stars.
* **R2** — art direction: bloom + graded finish pass, shader sky baked to PMREM IBL, rebalanced
  lighting, open lattice girder, operator cab, rebuilt truck, 512 px dirt, wear/rust on all scrap.
* **R3** — content: 12 shifts each adding one idea; HAZMAT bottles + the orange skip pad, fragile CRTs
  with an integrity meter, prize brass, bulldozer patrols, telegraphed wind gusts, Endless Night mode,
  briefing toast, magnet point light.
* **R4** — tightened the yard to 32 x 25 m, full weight ladder, two authored **bonus contracts** per
  shift, medal rule (win / 16% clock / both contracts), chain multiplier, held-load tag, off-screen
  pad arrows, scheduled Web Audio music + mute, milestone rewards, brighter bed.
* **R5** — girder fade shader, camera rebuilt as an operator's eye, reticle aim readout, arrow clamps,
  re-grade, landing brackets instead of floating cones, live contract progress.

## Round 6 (this round) — FOCUS: bugs, camera, game feel

### The 10 worst problems I could see (menu, first 10 s, drop, carry, truck, HUD, win panel)
1. **The lattice girder still slashed diagonally across the top-left half of every play frame.**
   R5's fade range `[4,11]` along the girder was far too long — an 11 m solid stub reads as a
   ladder lying over the yard from a 3/4 camera.
2. **The girder painted a hard black-orange band across the dirt with nothing casting it.** The fade
   only touches the diffuse colour, so the *invisible* girder still wrote into the shadow map. It
   read as a smear/glitch on the ground, not as a crane shadow.
3. **The crane itself was invisible.** With the fade that tight plus a camera at y=11.6 the trolley
   and the whole bridge sat above the top of the frame — the cable came in from nowhere and the
   machine did not read as a machine at all.
4. **The briefing toast was pinned at `top:86px`, dead over the trolley and the crane.** For the
   first 3.4 s of every shift — the first impression — the machine you are supposed to be learning
   was hidden behind a plate.
5. **The truck was a green raft, not a truck.** The bed floor sat at y=1.35 while the wheels reached
   y=1.76, so six dark wheel-tops poked *through* the deck as black holes; the bed was 11 m long and
   the walls 1.15 m, so from the play camera it read as a flat mat.
6. **The painted bay decal on the ground was a different rectangle from the target.** A 16 x 8 m
   outline offset 1 m west of a 6.4 x 11 m bed — the ground marking and the thing you have to hit
   did not line up.
7. **Blown-out white orbs.** Galvanised cans (rough .30 / metal .85) plus a 9-intensity focal point
   light under the magnet produced pure-white balls with a bloom halo in the middle of the yard.
8. **Contract chips wrapped to two lines** with the progress counter floating into the middle of
   the text ("CLEAN RUN — never miss a / drop  0 MISSED …").
9. **3 stars was mathematically unreachable on shifts with a "hold" contract** (levels 1 and 2).
   `nodrop` is never ticked during play, so `contractsDone()` could never equal the contract count
   and the third star was dead code.
10. **The win/lose beauty camera sat inside the scenery**, framing half a truck bed and a tailgate
    with the panel on top of it.

### Fixed
- **Girder is now a short head, not a bridge.** Fade `[2.0,5.4]` along the girder + camera fade
  `(2.5,7.5)`; `castShadow` removed from the chords and the lattice web so nothing invisible can
  paint the dirt. A permanent thin dark **ghost wireframe** of the whole bridge (chords + both end
  trucks) keeps the gantry legible without ever blocking the yard.
- **Camera rebuilt again, this time as a *framing* camera**: focus rides at a fixed y≈2.9 between
  the load and the dirt under it, camera at `y=15.4`, offset `(-10.6-2.6t, +15.6-2.2t)`. The magnet
  lands just above centre, its landing ring just below, the trolley and girder stub are inside the
  frame, and the truck stays in shot for most of a trip. Cable stow shortened 4.3 → 5.7 m so the
  load hangs at eye level instead of floating near the girder.
- **Briefing toast moved to `bottom:150px`** and shortened to 2.6 s — it now sits over empty dirt
  and never touches the crane, the load tag or the magnet.
- **Truck rebuilt for readability**: bed 6.2 x 9.6, deck raised to y=1.78 with 1.35 m walls and a
  taller striped tailgate, wheels dropped to r=0.74 / y=0.74 so nothing pokes through the deck,
  darker industrial green paint. The ground bay decal is now generated from `bedW` and centred on
  the truck, so the marking *is* the target.
- **Lighting re-graded for a warm key against cool shadow** instead of one orange mush: sun 3.15
  warm, hemi cool-sky / warm-ground bounce 1.0, blue fill down to 1.05, dirt texture re-mixed to a
  grey-brown, exposure 1.13, teal-shadow push in the finish pass dialled back to .42, vignette .10.
- **Blowouts killed**: bloom threshold 1.02 → 1.22 and strength .42 → .36, magnet focal light
  9 → 3.4 with a shorter throw, cans roughened.
- **Contracts are flex rows** (`.cl` ellipsis + right-aligned live progress), labels shortened, box
  widened to 252 px — one line each, always readable.
- **3-star bug fixed**: `endLevel` now evaluates every contract from the raw stats before counting.
- **End-of-shift beauty shot** pulled back to an 18 m orbit at y=11.4 so the whole truck and the
  crane are in frame instead of half a tailgate.
- **Wind gust banner** made opaque (it was semi-transparent orange over a bright scene).
- **Test autopilot** `window.DBG.auto(true,level)` + `DBG.info()` added — `node shot.mjs …
  "auto:100000,0"` now plays a whole shift and proves the level is winnable (it wins shift 1 with
  920 kg). It also caught two real bugs (the unreachable star, the wheel-through-deck).

## Still weak (honest, for round 7)
- **The crane still reads weakly.** The ghost wireframe is very thin at 1280x720 and the bright
  stub is short, so at a glance the player sees a cable from the sky. It wants a solid trolley body
  that is *never* faded and a visible hoist drum, or a second camera angle on first drop.
- **Level 1 is too easy.** The autopilot finished it with 110 s left and 920/800 kg. The whole
  ladder is probably 20-30% soft now that the truck bed is a bigger, more generous target.
- **No authored yard layouts.** Heaps are still 6 random piles per shift; shifts 6-12 differ only
  by counts, weights and which specials appear. No "this yard is shaped like X" moments.
- **The truck bed still does not visibly fill.** A few pale mini-boxes appear, but they are random
  and unreadable; a real rising load stack (or a bed-fill silhouette on the progress bar) is wanted.
- **Difficulty is still numeric** and there is still nothing to spend medals on: no magnet skins or
  upgrades, no truck paints, no yard variants.
- **Endless is one number** — no wave table, no per-wave contract, no local top-5.
- **Music is still a flat 4-bar loop** with no intensity ramp and it has never been heard by ear.
- **Touch / gamepad still missing**, and the drop still has no aiming skill (the field vacuums
  anything within 4.2 m and latches at 1.25 m).
- **The camera can still put the trolley behind the timer plate** when the gantry is near the yard
  centre; a small horizontal bias would fix it.
