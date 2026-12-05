# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 15 — FULL PLAYTHROUGH POLISH: the camera was the game

Briefed as **full playthrough polish: menu → play → win/lose → restart, zero console
errors, steady 60 fps, every rough edge fixed.** I shot the menu, the countdown, ten
seconds of driving in cup 1, a mid-fight pile-up, two KOs, the KO stamps, the pause
panel, the lose panel, and read every PNG as a harsh reviewer. The verdict: the game
plays fine, but **the camera was ruining it** — in six out of seven shots the cars were
either cropped by the frame edge or sitting under the roster cards.

### The 10 problems I found, and what I changed

1. **CARS WERE HIDDEN UNDER THE HUD.** The old fit centred the arena on the *screen*
   and then pushed it down by a fixed 0.14 NDC. The far lip — where the fight spends
   half its time — landed behind the roster cards, and the transient banners (toast,
   climb-back warning) sat on top of it. Rewrote the framing around a **HUD-safe rect**
   (`safeRect()`): everything that matters is fitted *and centred inside the pixels no
   HUD sticker occupies* (top 116 px, bottom 96 px).
2. **60% OF THE SCREEN WAS EMPTY FLOOR.** The fit always demanded the whole disc, so a
   fight in one quadrant left the other three dead. The fit box is now **the fight**:
   a padded ring around every live car, plus a 0.86 R anchor ring so the camera never
   zooms so far in that the middle leaves the shot. Spread out = whole arena, bunched
   up = a real close-up of the pile-up.
3. **THE MENU ARENA WAS CROPPED.** `frameSolve` assumed the camera looked straight down
   +Z; the menu orbits, so the solved pivot offset was thrown away and the arena hung
   off the right edge. `frameSolve` now takes the orbit direction (`frameDirX`) and the
   menu keeps its solved offset.
4. **CAMERA LAG CROPPED A SPRINTING CAR.** The solve is instantaneous, the position is
   smoothed — a car at 8 u/s outran the framing. Faster smoothing (6.4→9.5, look 14→18)
   plus a 26/14 px slack margin inside the safe rect.
5. **ALL FOUR AI PILED ONTO ONE LIP.** Every AI scored "closest to the lip" identically,
   so they converged on the same toy in the same sector and the round became a three-car
   heap. Added a **contest penalty** (−2.2 for a toy another AI is already hunting, −3.0
   for one already falling), a +1.5 crown magnet, and a stronger lean (0.22 R → 0.40 R)
   so the camera follows the fight instead of the arena.
6. **A KO'D TOY JUST WENT GREY** — it read as "disconnected", not "splash". The card now
   gets a stamped **SPLASH!** badge that hangs off the bottom of the card (so it never
   covers the face or the name) and the card dims less.
7. **THE CROWN COULD LEAVE THE SCREEN.** Added a `#crownPin` 👑 that follows the bountied
   car and is clamped inside the safe rect, so the bounty is always findable.
8. **THE MENU PARADE WAS A CONGA LINE.** `paradeInput` steered every car 0.62 rad ahead
   of *itself*, so the two toys that shared a radius drove the same line and three cars
   sat in one heap in front of the menu sheet. The parade now holds evenly spaced
   headings on a ring (`time*0.30 + i/NCARS*2π`), the menu no longer runs a live brawl
   (`warm = 0` in the menu), and the play idle stations all cruise one way.
9. **TRANSIENT MESSAGES COVERED THE FIGHT.** Toast, climb-back warning and out-chip moved
   from top-centre (166 px — dead on the far lip) to the **bottom sea band**. Pop-ups are
   now clamped to the same safe rect as the camera instead of a fixed y ≥ 226, so a
   "BONK!" sits on the toy that earned it.
10. **OFF-SCREEN MARKERS USED THEIR OWN BOUNDS.** The chevrons and the pop clamp now use
    `safeRect()` too, so nothing points at a region the camera is not showing.
    Also: the roster copy "YOU · that is you" → "YOU · drives this one".

### Verified (zero console errors, 60 fps headless)

Menu with the four toys cruising an even ring in the free two thirds, the click-through
into a match,
the 3·2·1·GO countdown, ten seconds of driving with boost, a mid-fight pile-up with
BONK pops on the cars, two KOs with the SPLASH! stamps and the combo chip (x2 · 3.0 s),
the climb-back warning, the bounty chip + crown pin, the pause panel, the lose panel,
and repeated reloads with `#all`, `#play`, `#play,bkd`.

### Still weak (honest list for round 16)

- **The arena is still small in frame when the toys spread out.** The safe-rect fit is
  honest but conservative; a wider ellipse (lower pitch) or letting the decorative
  skirt bleed off the bottom would buy another 15% on the toys.
- **The AI still wallows at the lip when it is cornered.** The contest penalty spreads
  the *hunts*, but a trapped toy gets shoved along the rim and the chasers follow it
  round the edge instead of cutting across the middle.
- **No music bed** — everything is SFX (carried over from round 14).
- **Skins only recolour**; no silhouette change per paint.
- **No difficulty options / time trials**; cups 1–2 are still soft for a returning player.
- **The floor print's outer band is busy** (round 12 note, still unfixed).
- **Teetering on the far lip** is better but a car right on the boundary can still lose
  its pennant to the top edge during a fast climb-back.
- **No touch / gamepad support.**
- The `#atk` (score attack) path was not re-shot this round; only the brawl flow was.

### Older rounds (summary)

- **Round 14** — the BOUNTY (crown + chip + floor pulse + +250 KO), 5 unlockable paints
  on a trophy shelf, BOOST-KO and REVENGE bonuses, lifetime KO stats, `#bkd` QA hook.
- **Round 12** — art direction: rebuilt floor print, camera hang margin, soft dust puffs,
  bloom/grade, sea depth ramp, printed YOU ring, readable HUD.
- **Round 11** — box-fit camera, player-weighted focus, off-screen chevrons, 3·2·1·GO!,
  climb-back bar, candy barber-pole batter, menu parade.
- **Round 10** — camera fit-solver honesty, toy parcels, warm planks, oil slick, panels.
- **Round 9** — box-fitting camera rewrite, AI safety ring, teeter window, aggression ramp.
- **Round 8** — fifth toy (MOJO + herder brain), gust fans, weak planks, SLAM crate, cup 6.
- **Round 7** — art direction: two-value cars, printed playmat, decals, deeper sea, ink.
- **Round 6** — camera fit-everything solver, bigger cars, teeter window + slow-mo.
- **Round 5** — speed retune, YOU pennant, danger vignette, AI idle stations, KO scoring.
- **Round 4** — climbable teeter lip, SCORE ATTACK mode, combo/KO points.
- **Round 3** — beach ball, launch pads, ballistic Y, SHIELD/NITRO/GOO, sudden death.
- **Round 2** — sky/sea/clouds, ink outlines, googly eyes, printed floor, sticker HUD.
- **Round 1** — camera fitted to the action, sea/crowd/toys, drift, pause, cups + stars.
- **Original build** — arcade car physics, three AI personalities, power-ups, hazards,
  crumbling arena, BONK pop-ups, Web Audio only.
