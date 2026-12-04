# Harvest Day - round notes

R1 start screen, fences, collisions, mud, wheat rebuild, grain economy, barn
guidance, minimap, day timer + ranks, driving feel, audio, camera re-tune.
R2 (kept): full art pass - ACES + bloom, brighter wheat, stubble, steep 3/4
chase cam + sight-line guard, new skies, mountains/clouds/trees/pond/windmill/
yard props, glassmorphism HUD. R3/R4 (kept): 10-level campaign with shapes,
stars, skins, localStorage, golden sheaves, chain multiplier, popups, load
count, per-level goals and clocks.

## Round 5 (this round) - focus: full playthrough polish
Playtested start screen, first seconds, driving/turning/reversing, all 3
cameras, day + sunset, overview, auto drive, unload at the barn, game over and
restart. Zero console errors throughout.

### The 10 worst problems found
1. **Wheat read as yellow cheese wedges.** Each cell was a wide stepped
   pyramid (4 stacked 1.7-wide boxes) in one flat saturated yellow, so the
   whole crop looked like a field of tents.
2. **The plot was a tiny island.** Level 1 was 58x58 inside a 140x140 fenced
   yard: the overview shot was 80% empty green with a small yellow square.
3. **No blue sky anywhere.** The gradient used pow(h,0.55) so almost the whole
   visible sky was the pale horizon colour, and fog colour != horizon colour,
   so the top third of every shot was a grey-green wash.
4. **Ground ended at 450 units** and the mountains sat at 560-760, floating
   off the edge of the world - the horizon was a hard grey band.
5. **Follow camera too low/close** (y15, d19.5): the combine was half buried
   in wheat and the red header was never visible.
6. **Cut swath was near-black soil**, so progress on the ground was invisible;
   only the HUD told you where you had been.
7. **Empty world outside the fence**: flat green, sparse dark speckles, tiny
   stumps. No sense of a farming landscape.
8. **Score popups could be clipped off the left edge** ("HAIN x2" half off
   screen) because the projected position was never clamped.
9. **Wheat canopy received shadows** - 8k instances of shadow lookup for an
   invisible effect; it was the main frame cost (58 fps day / 40 sunset).
10. **Sunset ground went near-black olive** (hemi ground 0x6d5a52 @ 0.82),
    so half the level disappeared at dusk.

### What changed
- **Wheat rebuilt**: slim 0.86 stalk + a 5-box tapered grain ear (1.44 -> 0.30
  wide) instead of a pyramid; palette re-tuned to golden amber (H 0.108,
  S 0.88-0.98, L 0.31-0.50) with three-frequency patchiness, per-plant jitter
  and a rare greener clump, so the canopy has depth instead of one flat mass.
- **Cut swath**: stubble lowered and widened (1.32x), recoloured to pale straw
  with soil showing through - the harvested strip now reads from the chase cam.
- **Campaign rescaled**: every plot enlarged to fill the fenced yard (L1 104x104,
  L2 112x52, L3/L7 r62, L4 100x100, L5 cross 120/34, L6 L 104x72, L10 ring
  104/40) with fill/diff re-tuned so each level still lands at 2-4 minutes.
- **Sky & fog**: horizon gradient tightened to pow(h,0.30), deeper blue zenith,
  fog colour now matches the sky horizon for both presets, near/far pulled in
  (420/1150 day, 460/1250 sunset).
- **World**: ground plane 2600 wide so it runs into the fog; mountains moved to
  r 430-620 and made lower/hazier; **8 neighbouring farms** added (tinted crop
  and pasture patches with ploughed headlands) ringed by ~300 instanced
  hedgerow blobs, so the horizon is a real landscape from every camera.
- **Camera**: follow raised to y 20.5 / d 23 / side 7.5 - the header, the reel
  and the swath are all clearly visible while cutting.
- **Perf**: wheat canopy no longer receives shadows (60 fps day again).
- **Polish**: score popups clamped inside the viewport; sunset hemisphere
  light warmed and raised so the yard stays readable at dusk.

### Still weak (start the next round here)
- **Auto drive still leaves the plot** on the opening U-turn with the new
  bigger plots - it wanders over the fence line for a second or two. The
  serpentine path needs re-deriving from the new shapes (and rounded ends).
- Wheat is still per-cell boxes: close up you can see the grid rhythm. A
  cross-plane or shader canopy would fix it but costs frames.
- The distant sky is still a pale band in the chase camera because the camera
  mostly looks down; a taller FOV or a lower horizon would show more blue.
- The barn door is still a black hole and the silo is a plain tube.
- Sunset drops to ~40 fps headless (real GPU should be fine, but the bloom +
  8k instances is the cost).
- `window.__h` debug hook is still in the file.
- Sound mix is still unverifiable headless.
