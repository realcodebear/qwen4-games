# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating islands to the golden beacon before the countdown dies; grab orbs,
build PERFECT chains and beat par for 3 stars. WASD move, SPACE jump, Q/E turn camera,
P pause, M music. **10 skies** (each with its own palette) + an **ENDLESS "SKY RUN"**.

## Round history (compressed)
- **R0**: 6 levels, pendulum rope, star saves, level select, dusk-isle art, pooled VFX.
- **R1**: feel pass — hook as a projectile + slingshot, PERFECT/CHAIN timing, aim assist,
  camera rewrite, cloud sea, landing shadow, HUD prompts.
- **R2**: art direction — key light, bloom + ACES, rebuilt islands, shrine beacon, cable rope.
- **R3**: content — 4 new skies, launch pads, storm wisps, updrafts, drifting isles, endless.
- **R4**: 10 sky palettes, camera rewrite, score/flow systems, web-audio music, wisp ZAP.
- **R5 (this round)**: **playthrough-polish round** — the swing actually swings, the world
  stopped being a pink milk-smear, landing prediction, and a real meta (suits, progress).

## R5 — the 10 worst things I saw (playing it with shot.mjs, 8+ screenshots)
1. **A magenta band smeared across the entire frame** at eye level in every sky. The sky
   shader painted its warm horizon colour all the way round, plus a 2200×300 additive band
   sprite and pale lavender cloud sprites sitting at eye level.
2. **The sun was a white blob parked dead centre**, right where the rings and beacon are, so
   the whole course was silhouetted against it and bloom ate the top of the HUD.
3. **Island bodies were flat salmon/paper cones** — global STRATA constants + a fixed pinkish
   highlight; on some skies they went almost black. No sky looked like its own place.
4. **Distant "isles" were flat purple triangles** floating in the fog near the camera. They
   read as broken geometry, not scenery.
5. **THE HOOK DID NOT SWING.** Hooking from the ground left you dangling motionless under the
   ring for 5 s and then dropping (verified frame by frame). Core mechanic dead on arrival:
   heavy rope drag, hard reel-in to 58 %, no forward throw, no pump.
6. **"PERFECT" was almost impossible** — the rule was `vel.y>1.2 && spd>11`, but the fastest
   point of a pendulum is the *bottom*, where vel.y≈0. The game asked for the wrong moment.
7. **The rope was a 1-2 px dark line** — you could not see what you were hanging from.
8. **No landing information at all.** Nothing showed where you would land or when to let go.
9. **Particles were huge white blobs**: a PERFECT burst was a wall of additive white that
   completely swallowed the player (the character was literally invisible mid-flight).
10. **The menus had no meta and no framing**: no star total, no unlockables, 9 cards all
    reading "LOCKED", and the menu camera stared at the underside of a rock in the corner.
    (Also: landing on the final shrine island did **not** win — only touching the gem did,
    so you could fly over the finish and get nothing.)

## R5 — what I changed
- **SKY SHADER REWRITE**: the warm horizon is now mixed in only on the sun azimuth
  (`aw = smoothstep(-0.15,0.98,az)^2`) with a cold violet horizon everywhere else. The band is
  gone. Sun moved low and off to the side, core sprite 34→19, halo 150→96 @ .075, the 2200 px
  band sprite deleted, cloud sprites darkened + pushed below the course and wrapped on Z.
- **10 REAL SKY PALETTES** (`SKYPAL` now carries `rock/deep/zen/mid/hor/cold`): each sky sets
  the island rock, the strata bands (built light→deep with alternating light/dark), the fog,
  the key light and the sky gradient. Sky 6 and 10 no longer render as holes.
- **SWING REWRITE**: G 25→22, rope gravity 0.5→0.46, rope drag 0.55→0.16, reel floor 58 %→70 %,
  reel 7→5.5, latch throws you 9 m/s down-course (+2.2 up, +11 if you were standing). An
  **auto-pump** keeps the pendulum alive if the tangential speed drops under 7. MAXSPD 21.
- **CORRECT SWEET SPOT**: `spd>11 && down-course component > 0.42·spd` — the bottom of the
  swing. Release boost 1.09×, lift 3.2+0.30·(spd−6). The "RELEASE NOW!" prompt uses the same
  rule, so what the game asks for is what actually pays.
- **GLIDE + SOFT CEILING**: falling fast (>13 m/s) only takes 70 % gravity, so a good release
  sails the gap; above `maxIsleY+11` thin air pushes you back down so the run stays a crossing
  instead of an endless balloon ride.
- **LANDING PREDICTION** (new): a 34-point dotted ballistic arc (matching the glide + release
  lift) plus a landing ring — green on an isle, red over the void. Shows where a release lands.
- **WIN FIX**: landing anywhere on the shrine island wins, not just the gem sphere.
- **PARTICLES / BLOOM**: point size 68/z→34/z clamped to 13 px, PERFECT burst 22×5→14×2.6,
  bloom 0.5→0.36. The player is visible in flight again.
- **Rope** 0.05→0.085 radius, emissive 2.2 — it reads as a lit cable now.
- **Meta**: 5 SUITS unlocked at 0/6/14/22/32 stars (hue-shifted player materials + trail
  colour, saved in `save.skin`), a suit strip on the select screen, a star/sky/run progress
  line on the start screen, a CONTINUE button, and locked cards that say "SKY n — SEALED".
- **HUD**: prompt 21 px→16 px; floating numbers throttled to one per 0.3 s (a fast chain used
  to stack six "PERFECT!" lines over the screen); wind zones made BackSide + 3× fainter
  (flying through one used to cover the screen in white picket fences).
- **TEST AUTOPILOT** (`window.DBG.auto(true,level)` + a new `auto:ms,level,everyMs` op in
  shot.mjs): aims with the mouse coordinates, hooks, releases on the sweet-spot rule. It now
  **beats sky 1 and sky 2 end-to-end**, which is how I proved the levels are completable.

## Verified with shot.mjs (zero console errors in every run)
Start card + progress line, level select + suit strip, standing / aiming / hooked / flying on
skies 1, 3, 4, 5, 7, 10, endless generating, the win panel (autopilot won sky 1 in 6 s) and the
lose panel.

## Still weak (honest — R6 starts here)
- **The physics are tuned against a bot, not a human.** The autopilot crosses sky 1 in 6 s;
  par times (45–95 s) are still guesses and are probably far too generous now. The glide makes
  a fast player almost untouchable — difficulty may need a different lever (less time, bigger
  gaps, more wisps) rather than more physics tuning.
- **Composition is still a narrow column.** The isle chain runs up the middle-right and the
  left half of the frame is empty sky. Nothing has been done about the course *shape* — an
  S-curved / banked course is still the biggest untapped win.
- **The world is dark under a bright sky.** I raised the hemisphere and fill lights, but the
  lower half of the frame is still near-black on most skies, and the distant isles are small
  dark specks rather than scenery.
- **The suit unlock is a hue shift.** It works and it is saved, but it is not a designed skin;
  a real silhouette/accessory per suit is the honest next step.
- **No touch controls**, and the aim assist is mouse-only.
- **The ZAP counterplay is still undiscoverable** — nothing in the HUD or the tips teaches it.
- **No endless difficulty selection**, and endless milestones are still the only reward.
- **Sound**: the music is unchanged from R4 and sits oddly under the new, faster swing rhythm.
