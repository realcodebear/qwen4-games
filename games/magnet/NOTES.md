# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 12 shifts + endless, 1-3 medals by
time left **and** two bonus contracts per shift.

## Older rounds (summary)
* **R1** — real gantry crane, one-button SPACE loop, ground reticle, chain-combo bonus time, 8 levels,
  pause, best-kg save, level grid with stars.
* **R2** — art direction: bloom + graded finish pass, shader sky baked to PMREM IBL, rebalanced
  lighting, open lattice girder, operator cab, rebuilt truck, 512 px dirt, wear/rust on all scrap.
* **R3** — content: 12 shifts each adding one idea; HAZMAT bottles + the orange skip pad, fragile CRTs
  with an integrity meter, prize brass, bulldozer patrols, telegraphed wind gusts, Endless Night mode,
  briefing toast, magnet point light.
* **R4** — tightened the yard to 32 x 25 m, scrapped the top-3-only scrap pool for a full weight
  ladder, two authored **bonus contracts** per shift, a new medal rule (win / 16% clock / both
  contracts), chain multiplier, held-load tag, off-screen pad arrows, scheduled Web Audio music +
  mute, milestone rewards, brighter bed.

## Round 5 (this round) — FOCUS: full playthrough polish

### The 10 worst problems I could see (menu, first seconds, drop, carry, west end, hazmat L9,
### foreman L12, win panel, lose panel)
1. **The lattice girder slashed diagonally across the frame in every single shot.** It hid the yard,
   the load and the truck; R4 only moved the camera up and it still cut through the middle.
2. **The camera sat at girder height**, so the frame was half girder, half dirt, and the horizon was
   never where the action was.
3. **The magnet and its ground reticle were 300 px apart** with the load off-centre and the reticle
   jammed under the progress bar — you aimed at the wrong thing.
4. **The orange SKIP arrow was drawn on shifts that have no skip**, and both arrows were clamped into
   a box that put them straight on top of the truck progress bar text.
5. **The briefing toast sat dead centre over the magnet and the held-load tag**, in semi-transparent
   orange over a bright scene — unreadable, and it covered the load for 3.4 s.
6. **The whole image was one orange-brown mush.** Warm sun + warm hemi + warm fog + a warm split-tone
   push meant dirt, scrap, shadows and sky were all the same hue; nothing separated.
7. **Blown-out white orbs.** Metallic scrap speculars crossed the bloom threshold, so a fridge or a
   can read as a glowing ball with a halo.
8. **The three floating green cones above the truck read as glitches**, not as a target.
9. **The contract chips made no promise you could measure** — "HAUL SIX LOADS" with no 3/6, and
   "CLEAN RUN" was pure vibes.
10. **The win/lose screen kept the frozen play camera and the cyan reticle in frame**, and the menu
    backdrop camera sat low inside the scenery with the girder edge-on.

### Fixed / added
- **Girder that dissolves.** New `fadeMat()` patches MeshStandardMaterial with two varyings: a
  camera-distance fade (`smoothstep(3,9)`) *and* a fade with distance along the girder from the
  trolley (`1-smoothstep(4,11,|x-uGFx|)`, uniform driven each frame). The lattice is now a short
  solid stub over the crane and a soft tail — the play area is never blocked, but the crane still
  reads. Runway rails, legs and end trucks stay solid so the structure is still there.
- **Camera rebuilt as an operator's eye**: rides *above* the girder but looks down past it, frames
  the magnet near the 40% line with the reticle just under it, and **swings its azimuth as you cross
  the yard** (`ox=-7.0-2.2t`, `oz=12.0-2.4t`, t = progress west→east) so the truck stays in shot for
  as long as it can. At the far west it swings south instead of running into the rail leg.
- **Reticle is now the aim readout**: it flips from cyan to green the instant there is scrap under
  it and swells 12%, so "yes, drop here" is instant.
- **Arrows**: the skip arrow is gated on `PADS[1].on` (no more phantom SKIP on shift 1), the truck
  arrow hides while the truck is driving away, and the clamp box now clears every HUD plate
  (118 px sides / 152 top / 244 bottom).
- **Briefing card** re-styled as a solid hazard-striped plate pinned at `top:86px`, clear of the
  magnet, the load tag and the contract stack.
- **Re-grade**: cooler hemisphere sky (0xbfd6f2) + a much stronger blue fill (1.35), greyer dirt
  (0x9d9691), less fog, exposure 1.17→1.06, and the finish pass now pushes **teal shadows against a
  golden key**, adds +16% saturation and +14% contrast. The scrap ladder is more colourful (fridge
  darkened and roughened, containers un-bleached).
- **Bloom threshold 0.88 → 1.02** so only real emissives bloom; the white orbs are gone.
- **Truck target markers** are now four ground landing brackets that pulse at the bed corners
  instead of floating cones.
- **Contracts show live progress** (`0/6`, `0/4`, `120 kg`, `2 MISSED`) via a `p:` on each contract
  definition and a `refreshContracts()` pass; "clean run" shows the miss count while it is live.
- **Gantry clamped to `TRUCK_X-4.3`** so the magnet can no longer park itself inside the truck bed.
- **End of shift**: the reticle, blob and magnet glow are cleared and the camera does a slow beauty
  orbit around the loaded truck. **Menu**: a new higher orbit of the whole yard with the crane
  demoing itself.

## Still weak (honest, for round 6)
- **The crane reads less than it used to.** With the girder fading hard the cable often comes in from
  off the top of the frame with no visible trolley. The fade curve wants a longer solid stub, or a
  second, thinner "ghost" girder that never fades, so the machine still feels like a machine.
- **Camera at the far west is compromised**: the swing-south clamp makes the view nearly top-down and
  the truck is off screen there, arrows only.
- **The dirt is still dark in the lower half** of the frame — the vignette is better but the shadow
  side of the yard is murky, especially with containers.
- **Difficulty is still numeric.** Levels 6-12 differ by counts/weights; no authored heap layouts,
  no "this yard is shaped like X" moments, and the bulldozer lanes are the same two.
- **No unlocks beyond levels.** Nothing to spend medals on: no magnet skins/upgrades (wider field,
  faster winch, second magnet), no truck paints, no yard variants.
- **Endless is still one number.** No wave table, no per-wave contract, no local top-5.
- **Music is a 4-bar loop** with no intensity ramp; it does not react to the clock, the chain or the
  wind, and it was never heard by ear (headless).
- **Touch/gamepad still missing**, and the drop action still has no aiming skill (the magnet vacuums
  anything within 4.2 m).
- The truck bed still does not visibly *fill* — a few pale mini-boxes appear, but the bar is the only
  real progress readout.
