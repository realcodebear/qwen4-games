# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks and the SPINNING WINDMILL, jump the gun-car
burst, punch or stomp bandits, SWAT HAWKS out of the air, BOLT loose longhorns over the
side, STOMP the ironclads, THREAD the gap in a WALL OF FLAME, dodge logs rolling SIDEWAYS,
DODGE a COPPERHEAD that strikes down the lane, hunt the WANTED riders, DRAFT a boon at every
stage break, spend ADRENALINE, hit the loot quota, beat the three score gates, reach the
green gate. 4-5 hearts, 3 stars, a rank letter, a time medal, a live PB, best score in
localStorage, 5 rider outfits, **27 runs** + endless LONG HAUL, level select,
`#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr` / `#draft` / `#dump`,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `mills`, `air`, `fires`, `snk`, an optional `slick`,
`ground`, `lip` (`groundAt(z,x)`) and `pal`. Pooled Points particles + rings, pooled
bullets/bombs, Web Audio sfx + wind bed + clacks + music, chase camera, composer, `PALS[]`.
World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player; shot.mjs `auto:<ms>,<lvl>,<every>`.
`shot.mjs` also takes `eval:<js>` / `jsfile:<f>` to teleport the rider to content the
streamer has not reached. `rockTri(mat,tile,strata)` patches any MeshStandardMaterial with a
world-space triplanar noise + strata + distance-detail pass. Screen-left is +x, the SHADED
wall. **applyPal() OVERWRITES light colours every level load** — tune `applyPal` / `TINT[]`.

## OLD ROUNDS (compressed)
- R1-R9: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, sharpshooter,
  endless LONG HAUL; hurdle/stack/vent, NEAR MISS + bullet-time; legibility, slide, WALLX 31,
  level select; TORN DECK, SWINGING WRECK, BULL, THROWER, WAVES, results crane; WARM-UP ZONE,
  four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, wall UV retile, cliff vertex colours; SHADOWS FIXED, plank
  deck, PMREM env, motes + light shafts, brass HUD.
- R13-R16: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, runs 17-19, medal scorecard; WANTED
  RIDERS, outfit unlocks, time medals, named combo tiers; gorge layer, `DBG.auto` bot, real
  fps counter; gamepad + touch input, run rail with stage ticks, single banner queue.
- R17-R21: ART/LIGHTING PASS; THE CATTLE CAR + THE IRONCLAD, runs 20-21; camera push-back,
  crimson cape, loot outline; run rail as brass instrumentation; K.O. payout bug, camera
  deck-centred, mercy zone, HUD chips cut to 8, pause/results scrims.
- R22-R24: world-space triplanar `rockTri`, palette re-order, THE DRAFT, THE CANYON HAWK,
  THE WINDMILL CAR; THE RIDER REBUILT FROM ZERO + difficulty curve rebuilt; draft clock, live PB.
- R25-R27: LIGHTING + GRADE PASS; CAMERA REFRAME, lateral lock, DUST ECONOMY, the DUST GAUGE;
  COMPLEMENTARY SPLIT, the hero light, haze.
- R28-R29: THE BURNING TANKER (flame wall with ONE gap), THE TIMBER CAR (sideways logs),
  runs 25-26; THE COPPERHEAD (`snk`, a foe that ATTACKS), flame wall drawn as real fire,
  the gap as a lit gate, ADRENALINE turned into a spendable economy, late warm-ups restored.

## ROUND 30 — THE HERO, THE ROCK AND THE LAST RUN

### The 10 problems (shot.mjs, 17 screens: menu, levels, runs 1/3/10/26/27, win, lose, draft)
1. **THE DEFAULT OUTFIT WAS THE CANYON.** RAW CANVAS was 0xc7ae82 against 0xd0a870 rock and
   an ochre deck — the one thing the camera must never lose was the second-most-common colour
   in the frame. The rider read as a pile of luggage with a hat on it.
2. **THE CLIFFS WERE A RULED SURFACE.** 28 rounds of "crumpled paper". The cause was never
   the texture: every term that moves x (`inset`, `gully`) is a function of z ALONE, so every
   horizontal row of the face is the identical profile shifted sideways — a folded sheet, 70 m
   tall, and no vertex colour can hide a fold that long.
3. **NO RUN 27.** The campaign stopped at 26 and everything after that was the endless haul.
4. **THE BACK OF THE CAMPAIGN WAS A WALL.** A bot on run 25 lost all three hearts in 16 s
   (310 -> 473 m) — the run ended before a single obstacle had been read at 27 m/s.
5. **A PARTICLE AT THE LENS ATE THE FRAME.** Points are size-attenuated and every burst is
   thrown AT the rider, 8 m in front of the lens, so a spark that drifted past the camera
   swelled into a flat coloured disc filling the bottom half of the screen (an orange wall on
   the fire palette, pale blue coins on every other palette).
6. **THE LEVEL CARDS SLICED THEIR OWN TEXT.** Two lines at line-height 1.2 are 22.8 px in a
   22 px box, and the card wanted 106 px in a 99 px row: every tip on every card was cut
   through the middle of the glyphs.
7. **LOCKED CARDS WERE A GREY SMOKE.** opacity .45 on the whole card, so the tip — the only
   line that says what a run teaches — was unreadable on all but the first three.
8. **THE HUD SAID "SAFE 94 m".** It is the warm-up left on the run, and it was the sixth
   accent colour in a cluster of eight chips.
9. **THE ADRENALINE BANNER FIRED EVERY TIME THE METER CROSSED HALF** — three or four times a
   run, on top of the stage banners, saying what the gauge in the corner already says.
10. **ONLY THE TORSO HAD AN OUTLINE SHELL.** The skirt, hat brim and crown did not, so the
    rider's lower half dissolved into the deck planks and he read as a floating hat.

### What I changed
1. **THE RIDER IS A FIGURE AGAIN.** RAW CANVAS is bone 0xf0e3c4 with an espresso 0x4a2f1a
   skirt/tails and a 0x2e1a0e hat: three value bands on a mid-value background instead of
   one. Outline shells added to the skirt, brim and crown, so the whole silhouette is cut
   out of the deck on every palette. (The other four skins are untouched.)
2. **THE CLIFFS ARE FACETED, NOT FOLDED.** Two new terms in `buildWorld` depend on HEIGHT as
   well as z: an 8 m "facet" wavelength that shoves whole patches of face in and out
   (±2.35 m) and a 2.5 m "chip" (±0.85 m) that breaks the crease lines into rubble; the same
   noise drives vertex VALUE (±16 %). Recomputed normals turn the sheet back into rock. The
   shaded wall in particular now reads as layered stone at every distance.
3. **RUN 27 · THE DEVIL'S LINE** (3100 m, 28.5 m/s, pal 11): the widest late deck, the densest
   mix in the game (fire + cat + gun + wind + timber + rot + hole + trestle), a hawk escort,
   sharpshooters and the full gang. It plays end to end at 60 fps with zero console errors.
4. **THE BACK SOFTENED, HONESTLY.** Late hearts 3 -> 4, the warm-up on runs 21-26 is 250 m
   again, the post-hit flicker is 4.1 s instead of 2.9 s, and a **SECOND WIND** hands back a
   heart at the first stage break you reach on your last one (once per run, shouted, with a
   ring and a chime). Telemetry: run 27 now sits on 3-4 hearts at 900 m; run 10 climbed
   2 -> 3 the same way.
5. **THE LENS IS PROTECTED.** Any particle inside 7 m of the camera fades by distance² and
   shrinks, so nothing blooms into the frame. No allocation, one sqrt per live particle.
6. **THE CARDS FIT.** Tips are 9 px / 1.32 in a 24 px box with an ellipsis clamp, the title
   and star rows gave back 9 px, the grid gap is 4 px and the card clips its own overflow —
   all 28 cards are readable at 720p with no scrolling.
7. **LOCKED CARDS DIM THE TYPE, NOT THE CARD** — opaque plate, faded header, tip at .55.
8. **"WARM-UP 36 m"**, brass like the rest of the state row.
9. The adrenaline banner is a **tutorial line: once per run**.
10. Also verified this round: menu, level select, `#win`, `#lose`, the draft cards, runs 1, 3,
    10, 26 and 27 — **zero console errors on every screen**, 57-61 fps throughout.

### Still weak — round 31 starts here (honest)
- **THE LIT (screen-right) CLIFF IS STILL ONE PALE MASS.** The facet pass helped the shaded
  wall much more than the sunlit one; at 15 m it is a big blank area of the frame. It wants
  its own value break (a darker base, a stronger buttress shadow) rather than more noise.
- **THE COPPERHEAD IS STILL UNSEEN IN A SCREENSHOT.** It is on every late deck and every bot
  run walks straight past it; nothing in 17 shots showed a snake. Its damage box and tell are
  still unverified.
- **THE BOT NEVER THROWS DYNAMITE**, so the E verb is still only verified by hand.
- **THE FLAME GAP STILL BLOOMS** (R29). It wants a dark lane with cyan edges.
- **LEVEL LENGTHS ARE STILL NOT MONOTONIC** and no campaign run is shorter than 820 m.
- **THE MENU BACKGROUND IS STILL MUDDIER THAN THE GAMEPLAY** and the band between the outfit
  row and the RIDE button is dead space.
- **THE HUD IS STILL EIGHT CHIPS IN TWO COLUMNS.** Fewer accent colours, but not fewer chips.
- **ONE ORBITAL UNKNOWING:** a soft disc decal sometimes sits on the deck ahead of the rider
  (blue on the day palettes, orange on the fire palette). It is a pooled particle, not a
  slick, and the lens fade hides the near ones — the mid-distance ones are still visible.
