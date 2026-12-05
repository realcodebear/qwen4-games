# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the top of the swing to sail on.
Chain swings across floating islands to the golden beacon before the countdown dies; grab orbs
and beat par for 3 stars. WASD is camera-relative, SPACE jump, Q/E turn camera, P pause.
**10 skies** + an **ENDLESS "SKY RUN"** mode.

## Round history
- **R0**: 6 levels, pendulum rope, star saves, level select, dusk-isle art, pooled VFX.
- **R1**: feel/control pass — hook as a real projectile + slingshot, PERFECT/CHAIN timing,
  aim assist + ring markers, camera rewrite, cloud sea, landing shadow, HUD prompts.
- **R2**: art direction — key light moved behind the player, bloom + ACES, 9-stop dusk sky with
  stars/sun/halo, rebuilt islands (strata, crags, debris), shrine beacon + fresnel beam,
  cable rope, glass HUD.
- **R3 (this round)**: **content round** — 4 new skies, 4 new mechanics, an endless mode,
  camera-occlusion fix, contrast pass.

## R3 — the 10 worst things I saw (playing it with shot.mjs)
1. **The camera ended up INSIDE an island** and the frame became a full-screen grass wall with
   no player (reproduced on level 1 every time you drop off the start isle).
2. **Only 6 skies, all the same idea** — the last three were "same rings, more of them".
3. **Zero new mechanics after R0.** Rings + orbs + wind + crumble was the whole game.
4. **Nothing to do after 100 %** — no endless/replay mode, no score chase, no reason to retry.
5. **The world was a pink smear.** Cloud sea + horizon band + fog at 0x86456a washed the whole
   mid-ground to milky magenta; no depth cue left.
6. **Distant isles read as grey glitch shards** (unfogged flat 0x5c3358 against a bright sky).
7. **Levels 1–2 had no checkpoints** — one fall = run over.
8. **No pause, no way to read the tip** once you are airborne.
9. **Launch/trap feedback was missing** — nothing in the game told you *what* was new.
10. **No hit feedback colour**: falling damage and knockback looked identical (red fall vignette only).

## R3 — what I changed
- **NEW MECHANIC — gold LAUNCH PADS** (`makePad`, `L.pads`): land on one and you are fired up,
  impulse scales with the landing speed (no trampoline equilibrium), squash-stretch, gold burst,
  `BOOST!` text, chevron spin, idle ember sparks.
- **NEW HAZARD — red SKY WISPS** (`makeWisp`, `L.haz`): a torn storm cloud that patrols a
  Lissajous path and **hunts you** when you come within ~25 m. Contact = knockback + rope cut +
  **-4 s** + red screen flash (`#hurt`), 1.3 s invulnerability, per-wisp 1.6 s cooldown, hit-stop,
  shake, sparks. Bright red glow/halo/eye telegraph from across the level.
- **NEW TERRAIN — UPDRAFT COLUMNS** (`makeUpdraft`, `L.up`): additive spiral shader + a rising
  ring that climbs the column, lifts you to y-vel 19, spawns lift motes.
- **NEW TERRAIN — DRIFTING ISLES** (`L.mov`): isles slide sideways; the player is **carried**
  while standing on one (ground-isle delta applied to P.pos).
- **4 NEW SKIES** (now 10): 7 **SPRING ISLES** (pads), 8 **THE DRIFT** (drifting isles + moving
  rings), 9 **STORM PEAKS** (wisps + updrafts), 10 **THE FINAL ASCENT** (everything at once).
  Checkpoints added to skies 1 and 2.
- **NEW MODE — ENDLESS "SKY RUN"** (`startEndless`, `genAhead`, `recycle`): procedural isle chain
  generated 240 m ahead and garbage-collected 95 m behind (geometry disposed). Difficulty scales
  with distance: wider gaps, smaller isles, crumble, moving rings, then pads, wisps and updrafts
  unlock in that order. **Score = distance**; orbs +3 s, every new isle +2 s, fall −4 s and you
  respawn on the last isle you touched. Best distance in localStorage, "NEW RECORD" panel.
- **Level select** rewritten: an ∞ SKY RUN card + a 10-card grid with stars/best per sky.
- **Camera occlusion fixed** (problem #1): the camera marches back from the player to the first
  free point, and any isle still sitting on the camera→player line (or one you have dropped
  *under*) is hidden for that frame. No more full-screen grass.
- **Contrast pass**: fog 0x86456a → 0x532c55 @130–660, cloud sea and parallax clouds darkened to
  violet and roughly halved in opacity, horizon band .22 → .13, distant isles darkened to
  0x33203f/0x452a52 so they read as scenery silhouettes.
- **Pause (P)**, endless-aware RETRY / lose panel / respawn / HUD, `S.hurt` red flash element.

## Verified with shot.mjs (zero console errors in every run)
Start card, level select (∞ card + 10 skies), L1 standing/hooked/falling (occlusion fixed),
L7 pads, L8 drift, L9 wisps + updrafts, L10, win panel, lose panel, endless run generating and
recycling islands (`nEnt` shows the entity counts growing/being pruned).

## Still weak (honest — next round starts here)
- **The new skies have never been walked end-to-end.** Ring heights, pad placement and the wisp
  aggro radius are guessed; sky 10 in particular may be unbeatable. Par times are untested.
- **Wisps are only "avoid" content** — no way to fight/destroy them, no reward for passing close.
- **The mid-ground is still a soft violet haze**; better than pink but the cloud band flattens
  depth between 60 and 200 m. A darker band + a light-shaft pass would help.
- **Composition**: the isle chain still stacks into a narrow column right of centre; the left half
  of the frame is empty sky on most skies. Needs a wider camera offset or a banked course.
- **No music, no touch controls.** Audio is SFX + wind noise only.
- **No float-text tracking** (still spawns in world space and drifts), no coyote time / jump
  buffer / input buffering between hook and release.
- Endless mode has **no difficulty select and no per-run unlocks**; the ∞ card is the only
  "meta" reward besides the distance record.
