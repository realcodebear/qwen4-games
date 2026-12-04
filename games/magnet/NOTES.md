# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed. The pendulum is the character: heavy loads swing wide, slow you and
give you a boost if you pump the swing. 12 shifts + an endless score mode, 1-3 stars by time left.

## Round 1 — bugs, controls, camera, game feel
Camera follows the magnet at ~20 m; real gantry crane (rails along Z, lattice girder along X);
one-button SPACE that always does something; ground reticle + landing dust + slam + chain-combo
bonus time; obvious truck-bed goal; 8 levels retuned so level 1 is winnable; pause, final-load grace,
best-kg per level, level grid with stars.

## Round 2 — art direction / visual quality
Post-FX chain (bloom → output → custom finish: split-tone, vignette, chromatic aberration, grain,
impact flash). Sky rewritten as a shader (gradient + sun disc + drifting cloud bands) and baked to an
equirect PMREM for IBL. Lighting rebalanced (warm key + cool fill + rim + hemi). Palette discipline.
Girder is an open lattice; crane heights derived from constants; operator cab with glass + beacon.
Truck rebuilt (cab, chrome, lights, corrugated bed). 512 px dirt with ruts + oil decals. Wear/rust map
on all scrap, mounds under heaps. Magnet ribbed with emissive coil. Industrial HUD plates. Dust motes,
haze ridges, silos, portal cranes. Bug fixed: `wx/wz` vs `windX/windZ` made every windy level throw.

## Round 3 (this round) — NEW CONTENT
10 worst problems seen in the screenshots at the start of this round:
1. **No content variety**: shifts 1-8 were the same "grab heavy thing, drive right" loop; nothing new
   after minute two, so there was no reason to keep playing.
2. **One destination, one failure mode** — only the truck, and only the clock could beat you.
3. **Scrap was unreadable**: all six types were similar silhouettes of similar size; a held load was
   often invisible under the magnet, so you could not tell what you had or what it was worth.
4. **The skip-free yard had no second objective** and no reason to visit the left half of the map.
5. **No moving hazard**: the yard was a static diorama; nothing could ever chase you or hit you.
6. **Wind was a constant**, never an event, so the "wind" levels had no drama or timing.
7. **Camera framing**: the action sat in the top half, the bottom 25% was bare dirt, and at the left
   end of the runway the camera slid outside the rails so a dark leg filled the frame.
8. **The magnet was not the focal point** — dark red on dark dirt, small on screen, no light of its own.
9. **Containers were near-black slabs** (rust texture too dark) that ate the yard and hid scrap.
10. **No briefing**: you started a shift with no idea what it was about; the fail screen also lied
    ("the truck left empty-handed" after 60/700 kg).

Added / fixed:
- **12 shifts instead of 8**, each adding one idea: 1 grab → containers → wind → gusts → prize brass →
  fragile CRTs → hazmat → bulldozer → 9-12 combine them. Old levels 1-5 are untouched in feel.
- **Three new scrap types with real rules**:
  *HAZMAT gas bottle* (orange, white hazard band, green lamp, green fume particles) — only counts in the
  new **hazmat skip**; on the truck it explodes: -8 s, big fire/shockwave, load lost. In the skip:
  1.5x kg, +5 s, orange burst. HUD chip "HAZMAT SKIP 0/3 secured" tracks it and the end screen reports it.
  *CRT television* (dark shell, glowing screen, knobs, aerial) — carries a **CRT INTEGRITY** meter;
  swinging above ~4.6 m/s drains it (crack sounds, blue sparks) and at zero it shatters for 0 kg.
  *Prize brass* (lumpy gold icosahedra + a glowing shard) — 300 kg, glints with gold sparkles on the
  ground, confetti + fanfare + chain sound when delivered.
- **Hazmat skip**: a new second receptacle at the left of the yard — open steel bin, hazard rim, junk
  inside, trefoil sign on a post, rotating amber lamp, ground glow, frame and a pulsing light shaft.
  Delivery logic generalised to a `PADS` array, so dropped (not just released) scrap also counts.
- **Bulldozer patrol** (levels 10-12 and endless waves): tracked dozer with blade, glass cab, exhaust,
  blinking beacon and headlights; drives a lane, turns at the ends, kicks up dust and beeps its horn
  near you. Container and scrap spawn now keep its lanes (and the skip) clear. Touching the magnet
  shoves it, rips the load off and costs a screen shake + hit-stop + sparks.
- **Gusts**: on windy shifts the wind now *events* — 2 s telegraph ("⚠ WIND GUST INCOMING" banner +
  horn), then a 3 s push up to 3.2x that can fling a careless load. The HUD arrow follows it.
- **Endless Night Shift** mode (unlocked at 6 stars, also on its own menu button): 70 s start, every
  load buys time, waves respawn the yard (+22 s and a fresh heap each wave), score = kg hauled, best
  saved separately and shown on the menu/grid card.
- **Briefing toast** at the start of every shift: shift name + a one-line list of that shift's ideas.
- **HUD**: load chip now shows the type tag (HAZMAT / FRAGILE / PRIZE), the progress bar shows a
  percentage, endless shows SCORE + WAVE, and a care meter appears for CRTs.
- **Camera**: reframed (closer, lower, less bare foreground) and clamped so it can never leave the
  runway; magnet now carries its own warm point light so it is always the focal point.
- **Look**: containers brightened (they were black slabs), skip glow toned down, grab radius widened
  3.6 → 4.2 m so latching feels magnetic rather than fiddly, fail screen reports the real percentage.

## Still weak (honest, for round 4)
- **Hazmat aiming is still fiddly**: the skip is a 4.6 m square and a released bottle tumbles; there is
  no reticle-assist or "snap if within 2 m" for the skip yet, and my scripted tests kept missing it.
- The skip sits mid-yard at the left; a dedicated marked bay with painted floor markings would make it
  read as a station instead of a bin in the dirt.
- Bulldozers only collide with the magnet, not with scrap or the truck; they do not crush a load, they
  just knock it off. No warning stripe on the ground showing their lane.
- Fragile CRTs only punish fast *swinging*; dropping one from height is harmless. No "place gently" skill.
- Gusts are telegraphed but their force is not visually readable (streaks do not get longer/denser).
- Levels 6-12 differ mainly by numbers; no hand-authored layouts, so late shifts still feel random.
- Endless has no leaderboard-ish structure (no wave rewards table, no milestone VFX beyond +22 s).
- Still no touch/gamepad support; audio is untested by ear (headless).
- Foreground (bottom ~20%) is still often bare dirt when the magnet is over an empty patch.
