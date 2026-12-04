# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the top of the swing to sail on.
Chain swings across floating islands to the golden beacon before the countdown dies; grab orbs
and beat par for 3 stars. WASD is camera-relative (move/pump), SPACE jump, Q/E turn the camera.

## Round history
- **R0 (original)**: 6 levels, pendulum rope, star saves, level select, dusk-isle art, pooled VFX.
- **R1 (this round)**: full feel/control pass. See "10 problems" below.

## R1 — the 10 problems I found (by playing + reading the code)
1. **All particles were frozen.** `dust.update/spark.update/updateFloats` only ran in the *else*
   branch of the loop, i.e. never while playing. Every hook spark, dust puff, orb burst and
   floating text was invisible or stuck at 0,0 (the mystery "ECT!" in the corner was a
   `PERFECT!` text that never got positioned).
2. **Point sprites were absurdly large** (`aSize*300/-z`, clamp 110px) → a hook burst was a
   white blob covering a third of the screen.
3. **Hooking did nothing.** The rope auto-reeled to 2.5 m, so from a standstill you were yanked
   ~2 m, hung under the ring and fell back onto the island you left. No progress, no swing.
4. **Aim was a lottery**: 0.16 NDC threshold, no feedback about which ring would be taken,
   no distance, nothing visible in range. Players could not tell why a click failed.
5. **World-locked movement + a fixed +Z camera.** WASD pushed along world axes while the course
   runs down -Z and the camera swung with the swing — controls pointed the wrong way constantly.
6. **Speed ran away** (29 m/s measured) so you sailed clean over islands; FOV hit 85 and the
   camera trailed 17 m behind, making the player a speck.
7. **Nothing told you where the goal or the next ring was**: no distance, no progress, no
   in-range markers, no "release now" cue — the timing skill was completely invisible.
8. **No landing reference.** Airborne you could not see where you would land (no shadow), so
   every fall felt unfair. Falling also had no visual floor — you dropped into plain sky.
9. **Panels/menu were ugly and unusable by keyboard**: win/lose buttons stacked vertically,
   overlay so dark you could not see the world, menu camera pointed at an island's underside,
   no Enter/Esc, no way to see the controls after level 1.
10. **Float text was not clipped** to the screen (it clung to the top-left corner when the
    anchor was off-camera) and the rope line was near-black against the dusk sky.

## R1 — what I changed
- Loop now updates particles + float text every frame; point size factor 300→110, clamp 58px.
- **New grapple**: hook is a visible fast projectile (45-220 ms) with a spark trail; latch gives a
  yank toward the ring **plus** a camera-forward impulse so you always travel onward; rope holds
  at 58% of hook length (auto-reel 7 m/s), **W climbs / S lets out**; rope drag keeps the pendulum
  sane; hard 25 m/s speed cap.
- **Timing mechanic**: releasing while rising and fast = `PERFECT!` (extra lift, hit-stop, shake,
  gold burst, CHAIN counter in the HUD, best-chain per level). HUD shouts `RELEASE NOW!` in the
  sweet spot, otherwise `HOLD to hook` / `look at a gold ring`.
- **Aim assist**: 0.42 NDC cone + camera-forward test, ring gets a big reticle; every ring shows
  a diamond marker with its distance, white when targeted, dim red when out of 72 m range.
- **Camera rewritten**: chase cam behind a damped yaw that follows travel (Q/E to steer manually),
  speed-based pull-back and FOV (capped 82), anchor-blend while roped, island-clipping guard,
  instant snap on respawn/restart, smoothed look-at that leads the velocity.
- **Movement is camera-relative**; air control 16, rope control 30, ground 58.
- **Landing shadow** (fades/shrinks with height) + **cloud sea** 26 m under the lowest island +
  red vignette as you approach the kill plane.
- HUD: big timer + time bar, level progress bar, `BEACON nn m`, par label, chain counter,
  contextual prompt; hint line no longer duplicates the controls.
- Panels/buttons in a row with key hints, lighter overlays, Enter/Esc/R keyboard shortcuts,
  menu camera reframed on the course.
- Bright cream rope, float text hidden when off-screen.
- DBG additions used for testing: `cam`, `vel`, `scr`.

## Verified by shots (zero console errors in every run)
Start / select / level 1 / level 5 crumble / level 6 / win panel / lose panel; hook fires and
carries the player from island 1 to island 2 (-Z 12.5 → -25) with PERFECT + chain; particles,
markers, landing shadow and prompt all render; crumble platforms still collapse.

## Still weak (next round starts here)
- **Difficulty is untuned and probably too hard.** One scripted hook crosses the gap, but a human
  must re-hook mid-air; I have no way to prove levels 1-6 are completable. Ring heights/gaps and
  par times still need a real play test — level 1 may need a closer first ring and wider islands.
- No coyote time, no jump buffer, no input buffering between hook and release; releasing a frame
  early just feels bad. A short "swing assist" (auto-release at the apex if you never let go) is
  missing.
- Camera can still put a ring or an island between you and the player at speed; no occlusion
  fade/cut-out.
- The wind zones are still faint translucent boxes; the beacon beam is a plain cylinder.
- No pause, no touch controls, no music. Chain/score is shown but not scored into stars.
- Fall penalty is a flat -8 s with no retry-from-checkpoint grace on level 1-2 (no checkpoints).
