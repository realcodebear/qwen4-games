# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 16 — BUGS, CONTROLS, CAMERA AND GAME FEEL

Briefed as: **make it responsive and satisfying in the first ten seconds; fix anything
janky.** I shot the menu, the countdown, GO, ten seconds of driving with boost and
drift, three pile-ups, a KO, the out/spectate view, round 2, the pause panel and
`#all`, and read every PNG as a harsh reviewer.

### The 10 problems I found

1. **Bumping another car was usually SILENT.** The BONK threshold was `jn > 5.5`,
   i.e. a 6.9 m/s closing speed — only a perfect full-boost ram qualified. In six
   separate tests of the first ten seconds I scored 0 and saw no spark, no pop, no
   shake. A bumper car game where most hits make no noise reads as broken.
2. **No hit-stop / shake / stars on ordinary bumps**, so contact felt like touching
   furniture. The brief explicitly asks for cartoon stars on hits; none existed.
3. **The 3·2·1·GO countdown was a 126 px opaque yellow ball parked on the exact
   centre of the arena** for ~3 s. It hid the rosette, the middle of the plate and
   any car near it, at the exact moment you are trying to read the board.
4. **The countdown collided with the ROUND banner.** I first moved the numeral to
   31% height and it landed *behind* "ROUND 1 / SHOVE THEM INTO THE SEA!" — two
   messages stacked on the far lip.
5. **The floor print was noise.** Twenty wedges in three saturated values, three fat
   teal rings, forty pips, a six-disc rosette, fourteen petals and bold ink seams,
   all at the same visual weight. The floor was louder than the toys, and you could
   not tell at a glance where the lip was. (Flagged as weak in rounds 12 and 15.)
6. **The camera pitch (0.685 rad) foreshortened the plate into a thin ellipse.**
   Spatial judgement was poor, the near skirt ate 25% of the frame, and the far lip
   sat exactly under the roster cards.
7. **The fit anchor had been cut to 0.86 R**, so a fight anywhere off-centre cropped
   the lip out of frame. In a sumo game the lip *is* the level.
8. **The HUD ate 212 px of vertical space** (116 top + 96 bottom) out of 720, which
   is what actually limited the arena size once the pitch went up.
9. **The lean toward the pile-up was 0.40 R**, which threw the arena lopsided: the
   fight ended up crammed against one edge with a dead quadrant opposite.
10. **The intro ran 2.85 s before you could move**, and the first thing you did was
    watch a countdown ball.

### What I changed

1. **Hit ramp retuned**: `power = jn/5.6` (was `/9.5`). Sparks fire above 0.20,
   BONK / hit-stop / shake / score above 0.40, and *every* real bump now scores
   (9–23 pts) with a 72% chance of a THUMP!/NUDGE! pop. Ordinary shoving is now
   loud and rewarded; a full-boost ram is a big BONK.
2. **New `starBurst` VFX**: a pooled InstancedMesh of camera-facing five-point star
   quads with an ink-less canvas print, spawned on every bump above 0.24 power
   (2–18 stars, gravity + drag, tinted gold/lime). Sparks alone looked like a
   fight; stars make it a cartoon.
3. **Countdown rebuilt** as a chunky inked numeral (98 px, eight-way text-shadow
   outline, gold for numbers / mint for GO!) sitting at 47% height — dead on the
   empty middle of the plate during the intro, where no car is. Nothing is hidden.
4. **Round banner moved to 23%** so the two never overlap.
5. **The plate was rewritten** around one rule: one quiet field, one accent, and
   everything that says "danger" lives at the lip. Pale cream base, twelve very
   low-contrast wedges, hairline seams, one feathered teal inner field, two thin
   guide rings, a three-element rosette with a single star. The red/cream danger
   band at the lip is untouched — it is now the only loud thing on the plate.
6. **Camera pitch 0.685 → 0.80 rad**: the plate reads as a plate, the near skirt
   shrank, and the far lip lifted clear of the HUD.
7. **Fit anchor restored to 0.99 R** — the whole disc is always in frame.
8. **HUD shrunk**: roster cards smaller (min-width 74→66, tighter padding, top
   19→14) and the safe rect is now 92 px top / 68 px bottom instead of 116/96,
   which buys back ~50 px of arena height.
9. **Lean cut 0.40 R → 0.24 R**, so the arena stays composed instead of being
   shoved against an edge.
10. **INTRO_T 2.85 → 2.15 s.**

### Verified

Zero console errors on every run: the menu with the four toys cruising, the
countdown, GO, ten seconds of driving with boost (WHOA! pops, star burst, boost
meter draining to 1.4 s), drift, three separate pile-ups with BONK!/WHAM!/NUDGE!
pops and score climbing 12 → 92 → 699, a KO with the SPLASH! stamp and the x2
combo chip, the out/spectate view with both chips, the pause panel, round 2 on a
smaller floor, and `#all`.

### Still weak (honest list for round 17)

- **The arena is still only ~700 px wide in a 1280 px frame.** At pitch 0.80 the
  plate is height-bound by the safe rect; going flatter would make the toys bigger
  but worse to read. The real fix is a fundamentally different layout — e.g. the
  roster as a slim strip along the top edge, or a 4:3-ish letterboxed play area —
  not another fudge of the fit solver.
- **The spectate camera after you are out zooms very close** on one car and two
  bottom chips can stack. Needs its own fit and a single message channel.
- **The player can still be occluded by the roster cards when teetering on the far
  lip.** The safe rect helps but does not solve it.
- **No music bed** (round 14 note, still unfixed) — everything is SFX.
- **Skins only recolour**; no silhouette change per paint.
- **No difficulty options / time trials**; cups 1–2 are still soft.
- **AI still wallows at the lip when cornered** and the chasers follow it round the
  rim instead of cutting across the middle.
- **No touch / gamepad support.**
- The `#atk` (score attack) path was not re-shot this round.

### Older rounds (summary)

- **Round 15** — HUD-safe-rect camera framing, fit-the-fight box, menu framing fix,
  AI contest penalty, SPLASH! stamps, crown pin, even parade ring.
- **Round 14** — the BOUNTY (crown + chip + +250 KO), 5 unlockable paints, BOOST-KO
  and REVENGE bonuses, lifetime KO stats, `#bkd` QA hook.
- **Round 12** — art direction: rebuilt floor print, camera hang margin, soft dust
  puffs, bloom/grade, sea depth ramp, printed YOU ring.
- **Round 11** — box-fit camera, player-weighted focus, off-screen chevrons, 3·2·1·GO!,
  climb-back bar, candy batter, menu parade.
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
