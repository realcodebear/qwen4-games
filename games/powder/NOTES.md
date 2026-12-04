# POWDER — alpine snowboard trick run

## Pitch
Carve a mountain, pop off kickers, chain spins/flips/grabs, thread the slalom gates and hit the
star target before the timer dies. **9 mountains**, each introducing one new idea, plus 3 bonus
objectives per run.

- Hook in 10 s: already at 120 km/h with snow spraying off the board.
- Loop: gate (+250) + ring (+200/+350) + boost (+120) + powder (+150) + trick score vs countdown;
  bail = tumble + −4 s; **bonus objectives** light up mid-run (+500…+900 each);
  1–3 stars from score targets, **CLEAN RUN** badge (no missed gate, no bail) saved per mountain;
  best saved per mountain; `#all` unlocks, `#lvlN` / `#lvlNnear`, `DBG.start(i)`.
- Controls: ←/→ carve, ↑ tuck, SPACE hold=ollie, in the air ←/→ spin, ↑/↓ flip, SHIFT grab,
  R restart, Esc menu.

## Round history
- **R0**: first build. **R1**: feel rewrite (carve model, chase cam, landing grades, chain, audio).
- **R2**: art direction — per-mountain light rig, sky, procedural snow, rebuilt rider, glass HUD.
- **R3**: content — 3 new mountains (9 total), logs, blue ice, air rings, boost strips, avalanche
  chaser, mechanic banners; bloom threshold 1.05→1.9 killed the "everything is milk" problem.

## R4 (this round) — DEPTH, JUICE, AND THE CONTRAST FIX
### The 10 worst problems (20+ shot.mjs screenshots)
1. **Every daytime level was still a white/blue-grey wash.** Hemi .7 + fill .8 + rim .55 on top of
   a 4.3 sun, exposure .94, fog colour near-white: no shadow side, no depth, no drama. The night
   level in the same engine looked great, which proved it was a rig problem, not an engine one.
2. **The horizon was a blown-out white band.** Sky bottom stop lerped to white and the snow skirt
   was *brighter* than the fog, so the mid-ground dissolved into a smear.
3. **The piste was a flat sheet with no light and shade.** Vertex colour used a nonsense
   "hollow" term instead of the real sun direction, so rolls and banks read as one tone.
4. **The avalanche was still only a HUD number.** Nothing visible, nothing to be afraid of.
5. **Trick grading was guesswork.** No landing indicator, no rotation readout, no idea whether you
   were going to come down square. You only found out from the post-landing verdict.
6. **The trick readout, the landing verdict, the "GO!!"/"GET UP!" banner and the new bonus row all
   fought for the same 25 % of the screen** — "GET UP!" was drawn exactly on top of "MISSED GATE".
7. **Goals were a single number.** Score vs 2 star targets. Nothing else to chase, nothing that
   rewarded a different line, no reason to replay a mountain you had already 3-starred.
8. **The chain multiplier had no visible weight.** An empty grey pill sat bottom-left for the whole
   run; the ×1.0–×3.0 multiplier was never shown.
9. **No music, no ambience, no countdown.** The last 10 s were as quiet as the first 60.
10. **Bugs/eyesores**: the log's snow cap was a half-cylinder rotated the wrong way and stuck up as
    a white blade across the piste; the powder-bowl rim mounds were up to 16 m wide domes that
    filled the frame; Log Jam / The Chute snow rendered **tan/sand** (warm sun + warm grade tint);
    the level-select header was clipped off the top of the screen.

### What I changed
- **Light rig rewritten for contrast.** Hemi .70→.19 (day), fill .80→.34, rim .55→.22, sun 3.5→4.3,
  exposure .94→.70, saturation 1.06→1.45, vignette .58→.68, bloom threshold 1.95→2.35. One hard warm
  sun now rakes the snow and the shadow side is genuinely blue.
- **New grade-shader S-curve** (`uContrast`): deepens shadows and rolls the highlights off instead
  of clipping them to white.
- **Terrain now has baked sun/shade.** Per-vertex `dot(normal, sunDir)` against the level's own sun
  direction: lit crests go white, back-slopes go `#7fa3d4`, deep hollows go `#4f74ad`. The piste
  finally has light and shadow bands, and the valley walls frame the shot.
- **Sky + fog + skirt de-whitened.** Daytime skies are pushed toward a high-altitude deep blue even
  at the horizon; the fog colour is mixed 46 % toward `#3d63a8`; the snow skirt is now *darker* than
  the fog instead of glowing.
- **Sun/grade colours de-tanned** on Log Jam, The Chute, Avalanche Run and First Tracks — snow is
  snow again, not sand.
- **Avalanche rear-view mirror**: a second camera + scissored viewport renders the slope behind you
  into a framed inset (top right) on mountain 8 only. The slab is now a 62 m wall plus a rolling
  100 m snow dome, and the rubber band was tightened to hover 13–38 m back so it actually shows up.
- **Landing aid**: a ground ring under the rider in the air that scales with height and turns green
  (square) / gold (going) / red (bail), plus four rotating "square" ticks that close as the board
  lines up.
- **Air trick dial** (right of centre): needle = current spin, gold arc = wind-up, green target arc
  = the nearest 180°, readout `180° SNAP IT` / `OFF 43°`. This turns trick grading from guesswork
  into a skill.
- **3 bonus objectives per mountain** (ALL RINGS / 6 TRICKS / CHAIN x5 / NO BAILS / ALL BOOSTS),
  shown as chips top-left that pop green + fire a chime, spark burst and score when earned.
- **Chain now has weight**: the combo pill fades in only above x2 and shows the live multiplier.
- **Procedural music**: a minor-pentatonic pad + heartbeat kick + arp pluck, tempo and octave rising
  with urgency; countdown beeps in the last 10 s; a chain-pitched blip on every combo landing.
- **Replay hooks**: tricks landed / best chain / rings / bails on the end panel, **CLEAN RUN** saved
  and badged on the mountain card, total stars + clean-run count + **rank** (ROOKIE → MOUNTAIN LEGEND)
  on the level select.
- **HUD declutter**: bonus row moved to the left column, landing verdict dropped from 27 % to 37 %
  so it can never sit under a banner again, level-select header no longer clipped.
- **Fixes**: log snow cap rebuilt as a squashed cylinder (no more white blade); powder-bowl rim
  mounds shrunk ~3× and pushed outward so they read as drifts, not domes.

Verified with shot.mjs: menu, level select, L1/L2/L4/L5/L6/L7/L8/L9, ollie + dial + landing ring,
bonus chips lighting up, mirror on the avalanche, win panel with the new stats, fail panel —
**no console errors**.

## Still weak (be honest — R5 starts here)
- **The avalanche mirror is a compromise.** It is a real rear view and the dome reads, but the
  camera has to sit high/behind, so it looks like a drone rather than a helmet cam, and the slab is
  still mostly felt through shake + the HUD chip. A proper "slab crests the ridge ahead" moment, or
  powder/debris particles streaming past the lens, would sell it far better.
- **Trees are still one silhouette** (four cones + four snow shelves) at three scales, no colour
  jitter, no wind sway, no boulder clusters on the banks. This is now the single biggest thing
  making the world look procedurally cheap.
- **Mid-ground is still empty** on straights: no cliff bands, rock arches, lodge, lift pylons or
  grooming machine — the frame is 40 % sky and 30 % blank snow between gates.
- **Ice reads as a pale disc**, not as ice: no reflection, no blue depth, no skating sound.
- **Level-select caps are CSS gradients**, not thumbnails of the real mountains; all nine cards
  still look similar at a glance.
- **Difficulty curve is untuned against a human.** Only the scripted autopilot has played it; the
  autopilot cannot ollie, so logs / rings / bonus objectives are effectively untested by it. The
  star targets and the 72–100 s clocks are guesses.
- **No gamepad, no touch controls.** No pause screen. No settings (music/SFX volume).
- Music is a two-oscillator loop; it works but it is not a tune, and it never stops for the end
  panel or the menu.
