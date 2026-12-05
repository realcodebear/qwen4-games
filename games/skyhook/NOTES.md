# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the top of the swing to sail on.
Chain swings across floating islands to the golden beacon before the countdown dies; grab orbs,
build PERFECT chains and beat par for 3 stars. WASD is camera-relative, SPACE jump, Q/E turn
camera, P pause, M music. **10 skies** (each with its own palette) + an **ENDLESS "SKY RUN"**.

## Round history
- **R0**: 6 levels, pendulum rope, star saves, level select, dusk-isle art, pooled VFX.
- **R1**: feel/control pass — hook as a real projectile + slingshot, PERFECT/CHAIN timing,
  aim assist + ring markers, camera rewrite, cloud sea, landing shadow, HUD prompts.
- **R2**: art direction — key light behind the player, bloom + ACES, dusk sky, rebuilt islands
  (strata, crags, debris), shrine beacon + fresnel beam, cable rope, glass HUD.
- **R3**: content round — 4 new skies, 4 new mechanics (launch pads, storm wisps, updrafts,
  drifting isles), an endless mode, camera-occlusion fix.
- **R4 (this round)**: **look + fun round** — new sky, new camera, score/flow systems, music.

## R4 — the 10 worst things I saw (playing it with shot.mjs)
1. **The world was a pink milk-smear.** The flat canvas-gradient sky put a bright magenta band
   across the entire frame; fog + cloud sea + sun sprite made the mid-ground milky. No depth.
2. **The camera stared at the player's feet.** back=9, hgt=2.9 → you stood on a giant green
   plate, the next ring sat *behind the HUD chips at the top edge*, and half the frame was void.
3. **You could not see your own anchor.** Hooked, the rope ran straight up off-screen; you were
   swinging from something you could not see.
4. **A 2-second swing ended back where you started and cost 8 seconds.** Level 1 punished you
   harder than the fall itself. Nothing told you why.
5. **All 10 skies were the same green island with the same trees.** No identity, no progression.
6. **No score, no reason to replay a sky.** Stars + best time only; chains and orbs were free.
7. **Silent.** SFX only, no music, no feedback layer at all.
8. **The hook input was binary and ate inputs** — no coyote time, no jump buffer, and you had to
   re-aim and re-click for every single swing.
9. **Wisps were pure tax** — the only interaction was "get hit for -4 s".
10. **Endless had no milestones, no rank, no reward** beyond the distance number.

## R4 — what I changed
- **NEW SKY SHADER** (`skyMat`): dark linear-space dusk — near-black indigo zenith, cold violet
  mid, a *narrow* warm horizon ribbon only on the sun side, tight sun bloom. Fog re-tuned to
  0x35204e/120-600, distant isles re-fogged (they were unfogged glitch shards), cloud sea and
  parallax clouds darkened to violet. The islands now pop against the sky.
- **CAMERA REWRITE**: back 12.5→19.6 (speed-scaled), height 4.3, side 2.4, and the look target
  now aims **6.5 m ahead down the course** + 10 % of velocity, and **lerps 32 % toward the anchor
  ring while hooked** so you always see what you are hanging from. Player sits low-centre, the
  whole isle chain and the sunset are in frame.
- **SCORE SYSTEM** (`addScore`, `#scoreC` HUD chip, `save.best2`): orb +120 (+30/chain),
  PERFECT +180×chain, FLOW +120 (auto-chain within 0.7 s), CHECKPOINT +300, CLOSE CALL +150,
  WISP ZAP +500, endless +250/milestone and +3/m on the lose screen, win = +500 + timeLeft×18
  (+1000 for a 3-star run). Best score per sky on the cards and the win panel, "NEW BEST!".
- **FLOW CHAINING**: keep the button held and the game auto-hooks the ring you are aiming at
  inside a 0.5 s window → swings connect instead of stopping dead.
- **COYOTE TIME (0.13 s) + JUMP BUFFER (0.16 s)** — the jump no longer eats an input.
- **FAIRER FALLS**: a failed swing now puts you back on the **last isle you stood on** for **-5 s**
  (checkpoint / start-isle fallback -6 s, was -8 s), 1 s invulnerability, crumble and drifting
  isles excluded from respawn.
- **10 SKY PALETTES** (`SKYPAL`, `applyPal`, `CPAL`): every level swaps the island grass/rock/tree
  colours, the fog colour, the key-light colour and the sky horizon tint — autumn amber, jade,
  silver, olive-ash, magenta alien, blossom, lavender, storm blue-grey, cyan void.
- **WEB AUDIO MUSIC** (`music`, `blip`, `musGain`): a low pentatonic pad + bass pulse + arp whose
  tempo follows your speed and whose top voice brightens with the chain. **M** mutes.
- **WISP COUNTERPLAY**: a PERFECT release within 9 m **zaps the wisp out of the sky** (+500,
  red shatter, milestone banner); threading one without being hit pays **CLOSE CALL +150**.
- **ENDLESS MILESTONES + RANK**: every 100 m a banner, +2 s and +250×n score; the lose panel now
  ranks the run (GROUNDED / ISLE HOPPER / WIND CHASER / STORM RIDER / SKY LORD).
- **MILESTONE BANNERS** (`#mile`) for checkpoints, zaps and endless distances.

## Verified with shot.mjs (zero console errors in every run)
Start card, level select, L1 standing / aiming / hooked (anchor now visible), L2, L5, L6, L9,
L10 palettes, endless generating, win panel with score + NEW BEST, lose panel.
Also added `mdown` / `mup` actions to **shot.mjs** so a screenshot can be taken *during* a hold.

## Still weak (honest — R5 starts here)
- **The levels have never been walked end-to-end since the camera changed.** Ring heights, the
  par times and the new respawn rule are all still guesses; sky 10 in particular may be unbeatable.
- **Composition**: the isle chain still runs as a narrow column right of centre; the left half of
  the frame is empty sky on most skies. A banked / S-curved course or a wider side offset would fix it.
- **No touch controls**, and the aim assist is mouse-only.
- **Island bodies go almost black on skies 6 and 10** (the strata are still global constants mixed
  with a fixed dark rock colour) — they read as holes in some palettes.
- **No unlockables.** 30 stars buy nothing; a skin/trail selector gated on star count is the
  obvious meta reward and is still missing.
- **No landing prediction** while swinging — you still learn release timing by dying.
- The wisp **ZAP** is discovered by accident; nothing in the HUD or the tip teaches it.
- **No difficulty selection** in endless and no per-run unlocks.
