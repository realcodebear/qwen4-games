# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump hurdles and tanks, slide under pipes, dodge crate
stacks and steam vents, punch or stomp bandits, hit the loot quota, beat the three score
gates, reach the green gate. 3 hearts, 3 stars, best score in localStorage, level select,
`#all` / `#lvlN` / `#win` / `#lose` hash routes, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, an optional `slick` and an optional `ground` list. Pooled Points particles +
pooled impact rings, pooled bullets / bombs / fireballs, Web Audio sfx + wind bed +
wheel-clack rhythm + a procedural music bed, chase camera, EffectComposer (bloom + grade).
Per-level `PALS[]` re-tints every registered material, light, fog, sky and canyon wall.

## OLD ROUNDS (compressed)
- **R1** camera re-centred; `S.vx` NaN fixed; real `rearGap`; deck curb; underframes;
  speed streaks; bandit telegraph; pause; jump buffer, coyote time, squash/stretch.
- **R2** art pass: displaced canyon ribbon, river, sky dome, per-level palettes, 2048
  shadows, bloom + grade, rebuilt characters, plank/rock/wall textures.
- **R3** content: coal, oil, drum, box, trestle cars, the SHARPSHOOTER, whiskey + dynamite,
  6 new runs (14), the endless LONG HAUL, 5 new palettes, level-select tips.
- **R4** fun: canyon walls rebuilt (tile + fbm gullies), camera reframed, HURDLE / STACK /
  STEAM VENT, the NEAR MISS + AIR risk engine with bullet-time, 3 live star gates,
  FLAWLESS +2500, wheel-clack + boot audio, dithered grade.
- **R5** legibility: cool wall tint on all 12 palettes, horizon/halo/bloom pulled back,
  crate + hurdle skins, hazard density spread over 5 car kinds, pop-ups re-anchored,
  a clack-sequenced western music bed, star curve re-measured, menu re-framed.
- **R6** bugs, controls, camera, game feel: **canyon relit** (sun swung across the gorge),
  **dust-chase sign fixed** (sprint now opens the gap — this was the "bot dies at 110 m"),
  slide rebuilt as a readable baseball slide, camera rig rewritten (0.045 s z, half jump
  follow, look-ahead +13.5), jump/landing juice (pooled rings, hit-stop, BIG AIR +60),
  sky gamut bug, scripted opening (cars 2-5 teach jump/dodge/jump), oil slick reworked,
  HUD star pips + goal bar, pop-ups re-anchored, win panel applies the bonus before stars.

## ROUND 7 — art direction: the canyon, the light and the read

### The 10 worst problems, as seen in the screenshots
1. **The canyon was 128 m wide.** `WALLX=64`, so from a 5 m deck the cliffs were two
   distant smudges and the frame was an empty bowl with a tiny train in it. A canyon reads
   by *enclosure*; there was none.
2. **Both walls were the same muddy mauve.** One `wallTint` per palette, mirrored, plus a
   vertex colour that was a narrow range around a bright mean. Two identical flat slabs.
3. **The wall texture read as polished wood grain.** 900 big soft blobs + 70 hairline
   fractures at 65 m x 22 m per tile — every stratum came out 40 cm thick.
4. **A 2.4 m additive red sprite was painting a red spotlight on the deck** whenever the
   player was invulnerable. It looked like a rendering bug or a permanent damage decal.
5. **The rider had no contact shadow.** The blob was 0.42 opacity dark brown over a red
   deck — invisible. He appeared to hover.
6. **The grade pass warmed *everything*.** `mix(c, c*uWarm, …)` on the whole image plus a
   saturation *loss* meant the cool wall tint came out as brown mud and nothing had contrast.
7. **The hazard chevrons were caution-tape yellow at floor-marking scale** — the deck read
   as a construction site, and the hurdle itself read as a bench.
8. **Score pop-ups were bare text** with an orange glow, unreadable over a sunlit cliff.
9. **The telegraph poles sat on the canyon floor 58 m below** and did nothing, while the
   ones that could streak past had a 3.4 m lantern blob that blew out the frame.
10. **The level-select grid overflowed 720p** — row 3 tips were clipped by the BACK button.

### What changed
- **The gorge is a gorge.** `WALLX` 64 → 27 (shaded side +7), `FLOOR` -58 → -40, the faces
  now close to 20-34 m and tower 70-90 m over the deck. The silhouette is cut with real
  **cap-rock terraces** (height quantised into 5 bands with a snap-and-ease step) on top of
  the fbm mesa noise, plus broad buttress gullies instead of hairline corduroy, plus baked
  **contact darkening at the foot** and bright ledge lips. The causeway narrowed to 13 m,
  the river moved to the foot of the lit wall, scree and boulders re-placed inside the new
  walls, and the far mesas are now tall enough (46-104 m) that their caps break the rim.
- **Two rocks instead of one tint.** `applyPal` derives `wallLit` / `wallShade` from the
  level's own `rock`, `rimCol` and `hemiSky`: the sun-facing side goes warm sandstone, the
  shaded side goes cool slate. Free, automatic on all 12 palettes, and it is the single
  biggest depth cue in the game.
- **Wall texture rebuilt as sandstone.** 1500 fine low-contrast pits instead of 900 big
  blobs, 20 thick strata (14-46 px) instead of 52 thin ones, 11 bold fractures instead of
  70 hairlines, and the UV scale went from 65x22 m to **150x55 m per tile** so a bed is
  now 2-4 m thick.
- **Sun across the gorge, kept.** The lit face is `s=-1` (screen right) and takes the warm
  key; the shaded face is lifted to 0.70 of the rock colour and pushed 44 % toward the sky
  bounce so it reads as rock in shadow rather than a black cut-out.
- **Split-tone grade.** Highlights take the sunset warmth, shadows are pushed to blue-slate
  (`vec3(0.80,0.90,1.16)`), saturation is *lifted* 1.16 and an S-curve restores contrast.
- **Invulnerability tell rebuilt** as a tight 1.25 m white-hot rim flicker that alternates
  warm/white and fades over the invulnerability window — no more red deck lamp.
- **Contact shadow** doubled to 0.62 and tightened; it now shrinks with air height.
- **Hazard stripe re-skinned** to a weathered ochre with worn charcoal and grime.
- **Score pop-ups** are now dark brass pills with a border, readable on any backdrop.
- **Telegraph poles** moved onto the causeway shoulder (x ±7.4, causeway-top height),
  scaled 1.55, with the lantern glow cut from 3.4 m to 1.5 m.
- **Loot halos** cut from 1.7-2.0 to 1.15-1.35 at 0.26 opacity — the bags were glowing
  balloons.
- **Level select** compacted so all 14 runs fit 1280x720 with no scroll and no clipping.

### Verified with shot.mjs
Zero console errors on the menu, level select (`#all`), a 5 s sprint on run 1, the win
panel, and the level grid. 11 screenshots reviewed.

### Still weak (round 8 starts here)
- **The wall texture still smears** at grazing angles: the 150 m tile is very stretched,
  so distant beds blur into bands. Needs a second, higher-frequency detail layer (a second
  UV set or a tri-planar-ish trick) rather than one big tile.
- **The deck is still a flat plank ribbon.** No rivets, no iron cross-beams, no grime, no
  per-car weathering, and the rider's directional shadow is a blob, not a shadow.
- **The player is still a paper doll.** No lean into the strafe, no punch keyframe, no
  coat physics, and the duster is bone white which flattens him against the sky.
- **The camera clips into props** on the win and lose panels — the finish gate post and a
  crate can fill the frame behind the panel. Needs a pull-back-and-up on end.
- **The canyon walls do not cast shadows** into the gorge, so there are no light shafts.
  Enabling `receiveShadow` on the walls plus a tighter sun frustum is the obvious next win.
- **The telegraph poles still read as crosses** because the cross-arm is at the very top.
- **The sharpshooter still has no off-screen warning** and can be cheesed by standing still.
- **No touch or gamepad input.**
- **Endless mode is thin** — the same generator plus a speed ramp, no waves or modifiers.
- **Nobody has played this with a human hand yet.** The opening script and star curve are
  still arithmetic tested by a bot that never dodges.
