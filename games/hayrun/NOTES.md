# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** campaign: contracts (quota + clock + load), score/combo, stars + best score in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge, landmarks.
**R5-R7** score/star bug fixed, camera pulled back and re-framed twice, art direction pass.
**R8-R9** content: 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a
real air state, 12-card menu; checkpoint gates with a perfect line + streak multiplier,
low-poly canopies with camera dissolve, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower, game feel (handbrake became a real drift, steering
retuned, verge assist, road widened, skid marks, drift FX, gate HUD pill), art pass.
**R13** windfall bales, bulls, farm barriers, 4 new contracts (16 / 48 stars), 8 gates, fixed a
real `hide is not defined` crash, intro tips turned into a queue.
**R15** geometric gate fade, camera re-framed (boom 26.5 m), BACK ON THE LANE chevron, WINCH,
real pause, water shader fixed, sky haze/cirrus, ranks earned on the lane, tips re-stacked.
**R16** 3-2-1-GO countdown, gate arch dissolves as a whole and early, OFF ROAD threshold 8.5 m,
HUD decluttered, pale gravel lane edges, milestone posts sunk, a real loss card.
**R17** camera no longer cranes over canopies, a 2048 px world-aligned macro map, ground palette
rebuilt, exposure/fog/hills re-balanced, the right edge became one instrument column, messages
moved to the left gutter, the arch got timber mass.
**R18** NEW MODE HAY RUSH (time attack), NEW HAZARD flooded fords, 2 more contracts (18 / 54
stars), gates avoid fords, prize beacons fade, menu grid to 5 columns.
**R19** FUN AND DEPTH: side jobs (two bonus objectives per contract, +400 each), learnable
seeded layouts (`levelSeed` re-seeded per contract - identical hazard scatter every attempt),
track records per contract, `spot()` relaxed so late contracts place their advertised content,
`TIME_CURVE` difficulty clock, menu job chips.

## Round 20 - focus: full playthrough polish (start -> win/lose -> restart)

### The 10 worst problems I saw after 8+ screenshots
1. **Camera still too close (carry-over, 5 rounds).** The load owned the bottom third, the near
   lane was hidden behind the trailer, and every milestone post / gate pylon that passed the eye
   filled a third of the frame as a flat coloured slab.
2. **The speed readout was the least readable thing on screen**: cream digits on a cream dial
   face with the red needle sweeping straight through them.
3. **Night contracts were two games in one frame.** Hedges stayed at three-quarter daylight green
   and timber (fences, gates, barrier arms) was never darkened at all, so bright orange fences
   stood in a navy field under a black sky.
4. **Flooded fords read as a LIGHT, not water, at night.** Mirror-smooth standard material at
   full room-env intensity reflected a bright indoor room and the bloom pass smeared it white
   across the lane.
5. **The fail card contradicted itself**: "PRESS R - YOU GOT 100% OF THE RUN" printed under a
   card that had just said FAILED, and it never named the cause (clock or bales).
6. **The side jobs were announced twice** - a bottom-left toast repeating word for word the panel
   already sitting under HAY LOAD, landing on top of the toast stack every other message needs.
7. **Eighteen menu cards all said "8 bales".** No clock, no identity, and unearned stars at 28%
   alpha were invisible - a three-star contract looked identical to an empty one.
8. **Sheep stand as static white boxes in the middle of the lane** with no telegraph.
9. **Long empty stretches**: contract 7 had ~120 m of nothing between hazards; the run has no
   rhythm outside the gates.
10. **Dropped bales can rest intersecting the trailer** and the reload prompt does not mark which
    bale it means.

### What changed (this round)
- **CAMERA RE-FRAMED (problem 1).** Boom 21 -> 23.4 m, eye 7.2 -> 8.15 m. The whole rig now sits
  in the lower third with margin, the road you have to read owns the middle of the frame, and
  near props pass well below the HUD instead of through it. Verified on contracts 1, 3, 7, 10, 18
  at several points along the lane.
- **DIAL REBUILT (2).** `drawGauge` now paints a recessed hub plate over the middle of the face
  (the needle dies into its edge), and the digits are dark painted ink on that plate with a light
  halo instead of cream-on-cream. Readable at a glance in every shot since.
- **NIGHT LIGHTING FIXED (3).** Foliage darkening 0.42 -> 0.66 and the night tint 0.55 -> 0.72;
  trunks likewise; `MAT.wood` / `MAT.woodDark` (fences, gates, barn trim, barrier arms, windmill)
  are now tinted by night from stored base colours (`WOOD_BASE` / `WOOD_DARK_BASE`, so repeat
  calls do not compound).
- **FORDS (4).** Per-ford water material now loses its env map, darkens and cools at night, and
  the shared foam material drops in colour and opacity - the white smear is gone.
- **RESULT CARD (5).** `failRun(why, kind)` / `showCard(win, why, kind)` carry a `failWhy` of
  `time` or `bales`; the fail footer now reads e.g. "THE CLOCK BEAT YOU 50% SHORT OF THE BARN -
  PRESS R TO RETRY" or "ONLY 6 OF 7 BALES MADE IT - PRESS R TO RETRY", and still quotes the best.
- **SIDE JOBS BEAT (6).** The redundant start toast is gone; the panel itself swings in with a
  gold glow pulse (`#jobs.beat`) and a chime right after GO.
- **MENU CARDS (7).** Every card now shows `8 bales · 1:54 clock` (and `best 4820 · 1:14 · 1:54`
  once played), so the difficulty curve is visible before you drive; empty stars lifted to 50%
  with a shadow.
- Problems 8, 9 and 10 are unchanged - see below, they are the next round's work.

### Verified
Fresh-save menu -> Space -> 3-2-1-GO -> driven contract 1 -> pause (P) -> Hay Rush GO -> contract
3, 7, 10, 17, 18 warped to 32/45/50/88% -> win card (rank B, records) -> out-of-time fail card ->
retry. **Zero console errors on every run**, with and without `#all`.

### Still weak (start the next round here)
- **One route.** 18 contracts and the rush all use the same 866 m lane. With R19's seeded,
  learnable scatter this is now the single biggest gap.
- **Empty stretches (problem 9).** Nothing puts a hazard every N metres; long gate-free gaps feel
  dead, especially in the fog and night contracts.
- **Sheep (problem 8)** are static, untextured white boxes parked in the lane; they need idle
  wander, a telegraph and a better silhouette.
- **Dropped bales (problem 10)** can intersect the trailer, and there is no on-road marker
  pointing at the one you have to drive over to reload.
- **Near props still loom.** Better than R19 but a gate post or milestone within ~5 m of the eye
  is still a big flat slab at the frame edge; a distance fade on those props is the real fix.
- **Side jobs are untuned**: flat +400 regardless of difficulty, two of the ten are nearly free,
  no "both jobs" bonus.
- **Hay Rush still has one difficulty** - no tiers, no ghost, no per-gate splits.
- **Sound has never been heard by a human**; perf only verified in headless Chrome (~35 fps
  there, not a real-hardware number).
