# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast (distance decides WHAT bites), watch the
shadow approach, click the instant it STRIKES (a timing test), then win a tension duel: hold to
reel, ease off on surges and RUNS, tap out weed snags, shoo the heron. Land it → combo, records,
stars. 13 trips, 10 species, endless Moonlight Session.

## Rounds 1-3 (compressed)
- **R1 (feel/camera):** rod with a real reel + bend, per-state camera, readable fight
  (calm→warn→surge), line durability instead of insta-snap, guaranteed biter, slow-mo catch.
- **R2 (art):** procedural sky shader, rewritten water (swell + reflection + fresnel), bloom/grade
  post, instanced trees, shoreline dressing, per-species fish models, instrument-panel HUD.
- **R3 (content):** 5 new species incl. Old Boot junk, 7 new trips incl. an ENDLESS session, the
  HERON enemy (shoo it or lose the lure/fish), WEED snags (tap to shake free), the fish dragged into
  a near lit lane so the fight is visible, trophy shelf, touch input.

## Round 4 — FUN & DEPTH (this round)
### The 10 worst problems I saw, harshly, from 15 screenshots
1. **The day lake was orange sludge** — flagged in R2 and R3 and still there: the sky mirror kept
   pointing at the horizon band, so every ripple was stained rust and the foam read as scum.
2. **The wait phase cut away from the angler** — a bare bobber on an empty grey lake, no pier, no
   rod, no line, nothing alive. This is 60 % of the play time and it was dead space.
3. **The line ran off the bottom-left corner** during the wait (the R3 camera fix never landed).
4. **A hard vertical seam / pale paper wedge in the sky** — the cloud domain `d.xz/y` aliases near
   the horizon, and the far ridges were so tall they hung in the upper frame as flat pale cards.
5. **The STRIKE click had no skill** — one binary click, same result whether you were sharp or slow.
6. **No streak reward** — the 10th fish in a row scored exactly like an isolated fish.
7. **Fights were one metronome** — hold/release, hold/release, identical for a bluegill and a
   sturgeon, no escalation, no way to feel the fish giving up.
8. **You could not see what was coming** — fish shadows were soft blobs, so casting was meaningless.
9. **Rewards were thin** — stars and a shelf, no personal bests, no "new record", no reason to
   replay a 3-starred trip.
1 0. **Silent key moments** — weed shakes, hooksets, runs and records had no audio identity.

### What I changed
- **Water rewritten again, for real.** The mirror now reflects the sky ABOVE the horizon
  (`rf.y=abs+0.10`), near water shows mostly its own colour, the body is a depth model
  (deep teal centre → sunlit shelf near the shore + slow noise patches) and the glitter path is a
  tight specular instead of a smear. The lake is blue in every palette now.
- **Wait camera rebuilt:** over-the-angler 3/4 that always frames the rod, the arcing line, the
  bobber and open water; it slowly widens with cast distance; the strike still punches in close.
- **Sky:** cloud domain is `d.xz/(y+0.34)` (no horizon aliasing → seam gone) and the ridges were
  cut to a third of their height with much heavier haze, so no pale card floats in the upper sky.
- **Hookset skill:** reaction time grades PERFECT (<0.30 s, +90, hit-stop, slow-mo, chime, and the
  fish starts TIRED so you reel faster) / GOOD (<0.62 s, +35) / LATE (nothing).
- **Combo system:** every landed fish raises a multiplier up to ×3, a HUD chip pulses, a
  "COMBO ×n (k in a row)" popup and a rising chime fire; a lost line or junk resets it.
- **New fight event — THE RUN:** the fish peels line for 1-2.3 s; the screen edge goes cyan, the bar
  turns blue, holding costs double durability. Plus a **tiring** phase past 62 % progress: shorter
  surges, faster reel, "IT IS TIRING" prompt. Every fight now has an arc.
- **Casting has meaning:** fish beyond 15 m from the pier are strongly biased toward trophies;
  while charging the aim ring turns cyan and the hint says DEEP WATER / Shallow water.
- **Fish shadows are real silhouettes** (canvas fish shape: body, forked tail, dorsal) that point
  where the fish swims and darken as the biter closes on the lure.
- **Rewards:** per-species personal best in cm (saved), NEW RECORD card line + fanfare + slow-mo,
  best cm on the trophy shelf, NEW BEST + combo/perfect/lines-lost stats on the win card.
- **Juice/audio:** weedRip, run scream, perfect chime, combo arpeggio, record fanfare, catch tune
  pitch rises with the combo; ambient fish jumps ripple across the lake so it is never still.
- **Endless ramp:** every 45 s "THE NIGHT DEEPENS" — herons come sooner, fish speed up.
- Reeds now grow in clumps and stay out of the pier corridor (they used to be a picket fence and
  then a wall of spikes beside the dock).

Verified: zero console errors; day + night levels played end to end with the bot; perfect hookset,
combo, NEW RECORD, win panel and the new wait camera all observed on screen.

## Still weak (start next round here)
- **The fight camera still drifts** for the first ~1 s after the hook (it lerps from the wait
  position), so the opening beat of the duel is framed late. Snap it on hookFish.
- **The bot never loses.** Endless has never been lost and level difficulty past 10 is untested —
  needs a real difficulty pass, not just tuning guesses.
- **No lure/bait choice.** Distance-based rarity is a start, but there is no loadout, no unlockable
  rod/reel, no achievement list — the meta progression is still just stars.
- **The catch is over quickly.** Land → card → cast again. No netting mini-moment, no photo mode,
  no fish close-up, so the payoff is a UI card rather than a spectacle.
- **The lake bed is still a flat dark disc** — no god rays, no submerged logs, no visible shallows
  gradient from above; the foreground water is still a bit of pale cloud mush at grazing angles.
- **The dock deck is still 4 canvas stripes**; the angler has no idle animation beyond a bob.
- **The heron is still a paper bird** (cylinder neck, cone wings) with no landing animation.
- **Audio is thin on ambience:** one noise loop for every palette, no music, no per-palette bed.
