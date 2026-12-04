# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long, living wave. Ride the face (A/D carve up & down, W pump,
S stall/duck), launch off the lip with Space for spins/flips/grabs, duck into barrels for
big points, collect golden shells for combo. 7 beaches, 1-3 stars, boards + wetsuits unlock.
`#all` in the URL unlocks everything. Wave height varies down the line (sets & lulls).

## Round 1 (this round) — bugs, camera, game feel
### The 10 worst problems found by playing it
1. **The game ran in menu-autopilot the whole session.** `G.auto=true` is set at boot for
   the attract mode and `startRun()` never cleared it — so pressing RIDE handed control to
   the AI, keys did nothing, Space never launched. *This single bug invalidated every
   earlier screenshot of the game.*
2. **The camera looked the wrong way.** `side=3.1 / lookSide=-3.2` pointed the lens at the
   shore, pushing the horizon and the whole beach off the right edge; the frame was ~60%
   one flat cyan plane with a 60 px-tall surfer in the middle.
3. **The wave had no lip.** The cross-section's arc curled *backwards* over the whitewater,
   so from the ride camera the wave was a smooth ramp with no curl — it read as a hill.
4. **The wave never changed.** The ocean was a static 410 m slab; the rider is always at
   world z=0, so the same 410 m of wave passed by forever. Every second of every ride looked
   identical.
5. **Scoring was broken.** No passive score at all — you only scored while carving, and the
   carve rate was 7/s. After 14 s of riding: 13 points against a 900 target. Objectives were
   unreachable decoration.
6. **Space could not launch an aerial at the default ride height.** The gate was `fp > 0.55`
   and the reset height was exactly 0.55, so with no input the launch never fired.
7. **Spins only counted in full 360s** and the landing tolerance was measured against whole
   turns, so 180s were worthless; there was also no feedback about how much rotation you had.
8. **Level 1 had zero hazards** and shells spawned 260 m away as 4 px specks that were
   essentially never collected (0/26 after 276 m in a scripted run).
9. **The wake ribbon was a hard white triangle** stuck under the board; spray read as
   cotton balls; the cream board vanished into the foam.
10. **HUD was weak**: emoji 🏄 for lives rendered as mush, no ride timer, no target under the
    score, and the menu sat on a dark navy void so the tropical world was invisible.

### What I changed
- `startRun()` clears `G.auto`; also R/Space/Esc now work in every state (restart, ride
  again, back to beaches).
- **Camera rewritten** as a down-the-line chase rig: behind, slightly outboard, look-ahead
  20 m, fov 57→69 with speed, carve lead (the rig swings outboard and banks into turns),
  per-state distances for aerial / tube / wipeout / menu, and a fixed `camFp` sign error
  (`(TROUGH_X-x)/FACE_W` was inverted, so the "never inside the wave" clamp was useless).
- **Wave rebuilt**: `SHORE_X -29`, narrower face (14 m), a rounded back rolling to the lip,
  and a new **lip mesh** — a half-circle sheet thrown *forward* over the face (that is the
  barrel). Both the ocean and the lip now use world-space coords via `modelMatrix`.
- **Sets and lulls**: the ocean is 3.4 km long with `waveEnv(z)` baked in and the mesh slides
  past the rider (`waveOff = scroll % 600`), so the wave genuinely swells and falls. Hazards
  and shells re-sample their height every frame from `waveYAt(fp, z)`.
- **Water shader rewritten**: face is deep teal and the sea beyond the trough is darker, with
  wave-space lace lines and chop bands that stream past (the main speed cue), bubbly foam
  instead of flat white, patchy whitewater behind the lip, a wobbling surf line at the beach,
  and much less fresnel wash.
- **Scoring re-based**: 16/s passive flow + 22/s while carving, shells 60×combo, tubes 90/s,
  tricks 175-1300×combo. Rides are 1150-2100 m (55-90 s) and every level's targets were
  re-tuned to that economy.
- **Controls**: carve accel 0.95→4.4 (crosses the face in ~1.1 s), launch on the *key edge*
  at `fp>0.30` (no more accidental grabs, no more dead Space), stronger pop and 16 m/s²
  gravity, spin snaps to the nearest **180°**, spin/flip release damping much faster.
- **New in-air trick HUD**: live degree counter that turns green with "RELEASE - LAND IT".
- **Content**: level 1 gets rocks; shells have a finite per-level budget, spawn lines biased
  toward where you actually are, a gentle magnet, 1.7× size and a glow halo; rocks got a
  brighter material, a pulsing foam ring and a warm halo; `SPAWN_Z` 260→168 so things are
  readable before they hit you.
- **Juice**: bigger wipeout (splash + spray fan + slow-mo + 0.11 s hit-stop + board thrown
  *away* from the camera), a "BACK UP" pop when you get going again, the whole lip curls over
  you inside a tube (`uBase`), birds and offshore islets fill the empty half of the frame.
- **HUD**: CSS surfboard pips instead of emoji, ride timer, target under the score that flips
  green, shells/tricks/tubes chips, orange board skin so the rider reads against foam.
- Menu overlay lightened and the attract camera now drifts so you see the beach.

### Verified with shot.mjs
Menu, ride, carve up (beach + palms swing into frame), carve down, aerial + spin counter,
trick landing (+288), tube entry and BARRELLED payout, rock wipeout, R restart, Esc,
level 5 look, `#all`, win panel. **Zero console errors, ~60 fps** (900×75 ocean, one draw call).

### Still weak — start the next round here
- **The upper third of the wave face is still a smooth value gradient.** The lace/chop only
  really reads on the lower half; the near-lip area washes out. Needs real surface detail
  (rim light on the crest, visible ripple bands, more contrast between face and lip).
- **The lip mesh is a compromise.** It was a screen-filling white veil at first and is now
  deliberately faint; it reads as mist, not as a solid rolling barrel. A proper thick tube
  mesh (or a second, opaque inner surface) is still missing.
- **The tube is not visually a tube.** Mechanically it works (camera tucks in, lip curls,
  slow-mo, points) but you do not feel enclosed. Needs a curtain/hood mesh over the rider.
- **No hazard telegraph in the HUD.** Rocks are visible but small; there is nothing telling
  you one is coming in your lane. A ground marker or a lane warning would fix fairness.
- **Score targets are still estimated, not measured.** They came out of an income model, not
  from a bot that actually plays. A scripted "decent player" pass to validate 1★/2★/3★
  thresholds is worth doing.
- **The beach is only ever visible when you carve high.** At the default mid-face height the
  right half of the frame is water. That is physically honest but it means the tropical set
  is seen maybe 30% of the time.
- Wipeout still hides the rider behind the flying board for a moment; the tumble reads as
  "the surfer vanished".
- No music, no crowd, no carve-whoosh on direction change — audio is sparse.
