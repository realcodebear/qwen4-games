# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR. Flatten X% of the
city before the clock dies **and clear the level's BONUS GOALS**. 11 levels, 3 skies, 4 skins, stars +
best scores in localStorage, `#all` unlocks everything.

## Rounds 1-6 (kept, summarised)
- **R1** camera crane/orbit solver, camera-relative WASD, variable jump, slam dive, monster rig, trample +
  wobble/topple/rubble, leading enemy shots + global fire gate, HUD chips + minimap + threat arrows, pause.
- **R2** art direction: per-instance facade UV patch, podiums, roof caps, AC units, contact-shadow decals,
  camera safety net + menu hero camera, sky shader, asphalt + crosswalks, procedural hide, desaturated debris.
- **R3** ATOMIC BREATH (charge meter, beam cam), ROAR, artillery silos with ballistic shells, MECHA-GORILLA
  boss, 3 new levels + night sky, camera-in-wall fix, persistent rubble, compact level select.
- **R4** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows + street lamps, killable
  gunships, adaptive score + ambience + heartbeat, levels 10 and 11, slow-mo, level-select grid.
- **R5** camera rewritten as a line-of-sight solver, HUD consolidated into one vitals card, local tactical
  minimap, popups clamped, stars + end panels rebuilt, level select re-typeset, SOUND/BLOOM/SHAKE settings.
- **R6** camera solver re-graded (weighted sight lines, no more bird's-eye fallback), beam cam fixed to a real
  broadside, beam re-shaped, dust particles rebuilt soft, destruction footprint slabs, tail overlaps, objective
  arrows for MECH/SILO, mech added to the camera obstacle list, popups/banner de-stacked.

## Round 7 (this round) — ART DIRECTION PASS
Reviewed with ~16 shot.mjs passes: start, level select, L1 spawn/walk, beam mid-fire, L7 night, L9 dusk boss,
win panel, lose panel, pause, plus `DBG.info()/probe()` for cam height and fps.

### The 10 worst things found
1. **The whole game was washed out and flat.** No colour grade anywhere: pastel buildings, milky blacks,
   no separation between light and shade. It read like a grey tech demo, not a toy movie.
2. **Every first impression was a narrow canyon.** The spawn plaza was ringed by four 15-27 m towers at
   r=19, and the downtown height profile peaked AT the centre (hMax 46 m at r=0), so the opening shot — and
   the menu hero shot — was always a wall of facade with the kaiju squeezed between two of them.
3. **The menu "hero" camera was a random walk.** `menuOrbit` scored 40 angles but only ever picked from
   R60/H58, so the monster was a 60 px speck in the corner behind the copy, or a roof filled the bottom third.
4. **The tail was still a stack of rings.** Each segment's joint ball used the CURRENT radius while the next
   cone started 8% smaller, so from any 3/4 view the tail read as five separated green tubes.
5. **The minimap looked like a debug overlay**: navy square, hairline grid, all buildings the same pale grey.
6. **The win/lose panels were floating text over a blurred top-down city**, and `Retry` / `Level select`
   were flat grey default-looking buttons — pure placeholder.
7. **"previous best $1116" printed the NEW best** on the win panel (written before the compare).
8. **The night/dusk levels were shot from a bird's eye** because the camera lift fallback went to +26 m and
   `fixY` snapped the lens above the towers — the sky, the best part of those presets, was never in frame.
9. **The level-select grid was unreadable**: locked cards at 45% opacity over an undifferentiated dark
   blur, no sky/progress colour coding, and an unstyled `Menu` button.
10. **The spawn plaza was bare grass** with a floating cream ring on it, so the kaiju always stood on a
    green disc in the middle of an intersection.

### What changed
- **Film grade pass (1).** New `ShaderPass` after `OutputPass`: luminance split-tone (warm highlights /
  cool shadows), saturation, filmic S-curve, vignette and a whisper of grain. All three sky presets now
  carry `sat/con/vig/warmT/coolT/lift`, applied in `applySky`. Sun 2.7→3.3, hemi re-balanced, exposure per sky.
- **City bowl + framing towers (2).** `hMax` is now `19+31·clamp((dc-26)/58)` — a BOWL: low blocks around
  the spawn, tall skyline behind them. The four starter towers moved from r=19 to r=31 and got shorter.
  Every screenshot now opens on a wide street with sky in it.
- **Menu diorama (3).** Angle search replaced with a film-crew trick: `menuCity()` SINKS any tower that
  would block the shot (smoothly, `shMenu` lerped, instance matrices flagged) and raises it again as the
  orbit swings away. Fixed low three-quarter rig R46/H24, fov 42, hero pushed into the RIGHT column
  (`off=-R·0.27`) so the copy owns the left. Verified: the kaiju is big, lit and unobstructed at every angle.
- **Tail rebuilt (4).** Sphere-swept taper: 5 nested groups, a ball of EXACTLY radius `TR[k]` at every joint
  and an open cone from `TR[k]` to `TR[k+1]`, so consecutive surfaces meet tangentially. One continuous limb,
  plus a cone tip and dorsal spikes.
- **Minimap (5).** Buildings now draw in their own colour at a height-scaled alpha, roads are wide asphalt
  ribbons instead of hairlines, and the panel got a glass highlight + double ring in CSS.
- **Result card (6).** `#endCard` — dark glass panel, gold corner brackets, spring-in animation, red variant
  for a loss; `.btn.gray` restyled as a slate button with an inset highlight. `#endScr` now uses the same
  left-column layout as the start screen so the hero stays visible.
- **Best score (7).** `prevBest` captured before the write; the line reads `NEW BEST SCORE · was $X` or
  `· first clear`.
- **Camera height (8).** Base lifts `[0,5,11]→[0,3.5,7]`, distance steps widened, walled-in fallback lifts
  `[3,10,18,26]→[1.5,5,10,16]`. `DBG.info().camY` on L9 went 49 → 24.6.
- **Level select (9).** Cards get a sky-coloured accent bar (gold/orange/cyan), green when starred, a corner
  glow, hover lift; locked cards are 62% + desaturated instead of 45%; the grid background is a stronger
  radial darkening + blur.
- **Plaza (10).** Real paved spawn plaza: concrete disc r13.6, inner inlay ring, outer kerb ring, all
  receiving shadows.
- **Extras**: kaiju eyes shrunk and sunk into the skull (they read as googly eyes from 3/4), boss bar
  re-skinned with a glow + inset shine, `#msg` reduced 48→38 px and given a plate so it stops eating the
  screen on the boss level.

Verified: start → select → L1/L4/L7/L9/L11 load, beam, win, lose, pause, restart. **Zero console errors**,
58-60 fps on the heaviest level (`DBG.info()`).

## Still weak (round 8 starts here)
- **The gameplay camera still cranes up in dense levels.** The bowl helped a lot but the walled-in fallback
  still fires in L9/L10; a proper "step the lens around the block" (try 3 yaw offsets at low height before
  lifting at all) would finish the job.
- **The breath camera is still high** during the lance (wantD 74 pushes it up); it should hold a low
  broadside at head height.
- **Building facades are still one tile repeated.** No per-building variation in window rhythm, no ground-floor
  shopfronts, no vertical variation — every tower is the same wallpaper at a different colour.
- **No pedestrians**; cars still respawn instantly. The streets feel empty between wrecks.
- **Goals are static** — no procedural goal, no goal-rush timer, no combo linking goals together.
- **The mech is still one-note**: straight-line AI, one stomp, no second phase or weak point, `hp=1600` is a
  damage sponge, and there is no on-screen arrow to it until it is close.
- **Audio is functional but flat**: no music variation per sky, no distinct silo/heli motifs.
- **Score inflation continues**: chain multipliers still make five buildings worth ~$1200.
- **The grade is global**: it cannot be tuned per moment, so a slam flash and a night street get the same
  treatment. A short-lived `uLift`/`uFlash` pulse on big events is still unwired.
- **No difficulty selection / assist, no touch or gamepad support.**
