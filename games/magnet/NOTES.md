# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 12 shifts + endless, 1-3 medals by
time left **and** two bonus contracts per shift.

## Older rounds (summary)
* **R1** — real gantry crane, one-button SPACE loop, ground reticle, chain-combo bonus time, 8 levels,
  pause, best-kg save, level grid with stars.
* **R2** — bloom + graded finish pass, shader sky baked to PMREM IBL, open lattice girder, operator
  cab, rebuilt truck, 512 px dirt, wear/rust on all scrap.
* **R3** — content: 12 shifts each adding one idea; HAZMAT bottles + orange skip pad, fragile CRTs
  with an integrity meter, prize brass, bulldozer patrols, telegraphed wind gusts, Endless Night.
* **R4** — tightened the yard to 32 x 25 m, full weight ladder, two authored bonus contracts per
  shift, medal rule, chain multiplier, held-load tag, off-screen pad arrows, Web Audio music.
* **R5** — girder fade shader, camera as an operator's eye, reticle aim readout, landing brackets,
  live contract progress.
* **R6** — killed the girder slash and its phantom shadow band, rebuilt the camera framing, rebuilt
  the truck, matched the bay decal to the bed, fixed the unreachable 3rd star, added `DBG.auto`.

## Round 7 (this round) — FOCUS: art direction, lighting, materials, HUD

### The 10 worst problems I could see (all screenshots, harsh-reviewer pass)
1. **The whole frame was one hue.** Sky, dirt, hills, fence, crane, scrap and truck were all the same
   amber. Nothing separated from anything else; it read as a sepia filter over a prototype.
2. **The distant scenery was literally a ring of low-poly cones** — the single most "developer
   placeholder" thing in the game.
3. **The girder read as scattered orange scaffolding sticks.** Thin chords + diagonals + a dark ghost
   `LineSegments` scribble over the top-left of every frame. It did not read as a crane.
4. **The truck bed was a bright green tub with a chrome radiator inside.** Nine tall light-catching
   ribs plus an additive green sheet over the deck made the target look like a toy water bed.
5. **The ground reticle was a huge cyan cartoon target** with fat tick marks — pure debug gizmo, and
   cyan is the wrong colour for a golden-hour yard.
6. **Shadows were pure black holes.** No ambient in the shadow, so the crane legs and containers
   painted huge black bands over a third of the frame.
7. **The magnet was a black lampshade.** Dark iron, no value contrast, and the carried load hung at
   `py-1.1` so it was completely hidden behind it — you could not see what you were carrying.
8. **A blown-out white star** sat on the trolley beacon (emissive 2.2 + a 3-intensity point light +
   bloom) right next to the truck cab. It looked like a lens artifact.
9. **The scrap palette was pink plastic.** `drum` at 0xa8512c lit by a warm key + warm highlights
   turned every barrel hot pink; the yard had no colour variety between objects.
10. **The bottom of the HUD was three competing boxes** (bar / prompt / hint) with no shared frame,
    and the briefing toast overlapped the progress bar once the bar got a background.

### Fixed
- **Full palette re-grade.** Sky rewritten: deep indigo zenith → violet mid → a *narrow* warm band on
  the horizon, warm glow only on the sun side, plus a cool counter-glow on the opposite horizon and a
  bright horizon rim. IBL gradient, fog (now a cool dust 0x8d7f86 at 120-420 so the yard stays crisp),
  exposure (1.22) and the finish pass all re-tuned. The finish now **hue-rotates** the shadows toward
  blue (`.86,.97,1.16` + a blue lift) instead of only multiplying, warms the highlights, and pushes
  saturation to 1.30 — the yard finally has cool shadow / warm key separation.
- **Lighting rig rebuilt**: cool sky dome 0x86aee0 @1.25 + blue ambient 0.45 + warm key 3.2 + strong
  blue back-fill 1.5 + amber rim 1.25. Shadows are now dark blue-grey, never black.
- **Cones deleted.** Two haze-layered ridge rings are now instanced clusters of three overlapping
  lumps each (60 instances, one draw per ring) in cool dusty violet — real ridgelines, not spikes.
  The near scrap-mountain ring is likewise three colour families of wide, low, flattened heaps.
- **Girder is a real plate girder**: deep web plates, heavy flanges, vertical stiffener ribs, a
  hazard-striped walkway and a two-rail handrail with posts. The ghost wireframe is gone, replaced by
  a very faint dark deck trace so the gantry still reads when it dissolves near the camera.
- **Truck bed rebuilt**: dark worn steel deck plate + shallow cross-members, darker desaturated green
  drop sides, and the additive green sheet replaced by a **shader rim** (crisp inner edge, marching
  dashes on the sides, slow scan sweep) so the bed is a target and still a deck.
- **Reticle rebuilt** as a projected hologram: thin hot ring, a dashed outer ring in a shader, four
  small corner ticks and a soft centre pool. Warm amber that lerps to mint the instant scrap is under
  it, with a pulse — instrumentation, not a debug gizmo.
- **Magnet rebuilt** as a circular lifting electromagnet: cast-iron drum in a readable mid-grey,
  safety-orange band, machined steel contact face, 16 bolt heads, cooling fins, four heavy lugs.
  Carried load lowered to `py-2.15` so it hangs clearly below and in front of the drum.
- **Beacon de-blown**: emissive 2.2→1.0-2.6 with a soft additive glow dome and a 1.2-intensity light.
- **Scrap palette widened**: drums desaturated and roughened, doors deeper teal, mounds mid-brown so
  the heaps read as heaps.
- **HUD**: the progress bar now sits in its own steel console plate; the hint line is small, dim and
  uppercase; the briefing toast moved to `bottom:196px` so it no longer collides with the bar.
- Zero console errors; `DBG.auto` still plays shift 1 end to end.

## Still weak (honest, for round 8)
- **The finish pass is doing a lot of work.** Some of the "art direction" is a colour grade over flat
  materials rather than materials that are right. Real per-material roughness/AO variation is missing.
- **No contact shadows / AO.** Objects sit on the dirt with only the sun's shadow; nothing grounds
  them. A cheap baked AO decal under every scrap item and the truck would help a lot.
- **The dirt is still one texture tiled 58x.** At the play distance you can see the repeat, and there
  are no wheel-rut *paths* leading to the truck, no oil pools under the heaps.
- **Camera composition is still busy.** The girder crosses the top of the frame on every shift and
  the truck is often half out of shot on the right. A wider lens or a slightly higher, further back
  camera would give the yard air.
- **The win/lose beauty camera is low and close** — it frames a tailgate and a fence post again.
- **Level 1 is still too easy** (autopilot: 920 kg with 110 s left). The whole ladder is soft.
- **No authored yard layouts** — heaps are still 6 random piles per shift.
- **The truck bed still does not visibly fill**; the mini-boxes are random and unreadable.
- **Nothing to spend medals on**: no magnet skins, truck paints or yard variants.
- **Endless is one number**; music is still a flat 4-bar loop; no touch/gamepad support.
