# Lakefish — notes (marathon 25)

## Pitch
**Hook:** an angler on a wooden dock at golden hour on Glasswater Lake. Hold to charge a cast,
watch the bobber land, wait — then a fish STRIKES and you have ~1 s to click. The fight is a
tension-duel: hold to reel while the fish is calm, ease off the instant it surges (screen edge
flashes red, rod bends, line vibrates) or the LINE frays and snaps. Land it and it leaps into
your hands. **New in R3:** a heron hunts your bobber (shoo it), weeds snag the line mid-fight
(tap to shake free), and there is an endless night session.
**Loop:** cast → wait/strike → tension fight → catch card + sparkles → trip goal ticks.

## Round 1 (bug / control / camera / feel) — summary
Rod rebuilt with a bent tip + real reel; whole camera rewritten per state; fight made readable
(calm → warn telegraph → surge, plus a LINE durability bar and a REEL bar); fish made visible
through the water; water moiré killed; a guaranteed biter picked the moment the lure lands; the
catch got a slow-motion leap + weigh-in card; storm rain moved into the frustum.

## Round 2 (art direction) — summary
Water rewritten (real geometric swell, sky reflection, fresnel, glitter, shore foam); sky became
a shader (sun disc, fbm clouds, stars); post-processing (bloom + grade + vignette + grain);
hills rebuilt as extruded ridges; trees instanced; shoreline dressed (rocks/reeds/lilies);
per-species fish models; over-the-angler fight camera; HUD instrument-panel pass.

## Round 3 — CONTENT round (this round)
### The 10 worst problems I saw, harshly, by playing 12+ screenshots
1. **You could not see the fish you were fighting.** During the fight the hooked fish was a dark
   speck 20 m away on a dark lake. The core duel was unreadable.
2. **Fights started too far out.** d0 = the whole cast distance (up to 24 m), so the fight took
   forever and the fish was tiny.
3. **The line was a brutal death sentence.** Holding for 2.5 s drained 95 %/s of line during a
   surge — one careless surge ended the run, with no warning other than text.
4. **No on-screen danger signal.** Surge warnings lived only in a small text label; nothing
   happened at the screen edges, so you never learned to release.
5. **The weed-free lake had nothing happening.** 6 levels, 5 species, 1 mechanic. No new idea
   after level 3, no reason to replay.
6. **The wait/cast camera cropped the rod tip out of frame**, leaving the fishing line as a stray
   white streak running off the bottom-left corner.
7. **The horizon had a hard vertical seam** where a ridge strip ended (a visible paper rectangle
   in the sky) — seen in almost every screenshot.
8. **The day water was still orange lava** (round 2 flagged it, still there): the sky mirror
   drowned the water body, so the lake read as molten copper.
9. **Dock posts poked through the deck** as floating dark discs; the lily pads were black
   hexagons floating on the water; the night lake was almost black.
10. **The angler was a capsule man** (no vest, no face, no gear) and there was no reward memory —
    no record of what you had ever caught.

### What I changed (content first)
- **5 new species:** Silver Trout (erratic, fast warns), Northern Pike (long slim body, bar
  markings, 1.6× surges), Ancient Sturgeon (huge, armoured: slower reel, faster line wear),
  Ghostfish (translucent, emissive, night) and **Old Boot junk** (a real boot model with weed,
  30 pts, never counts toward a goal). Fish models gained slim/translucent/scute/mark variants.
- **7 new trips (13 total):** Trout Run (weeds), Dawn Mist (new fog palette + sturgeon),
  Pike Season (heron + pike), Ghost Lake, Night of Koi, Storm King, and the **Moonlight
  Session — an ENDLESS mode**: no timer, three lines, score forever, its own star targets.
- **NEW ENEMY — the heron.** Flies a circuit in, hovers over the bobber (red screen-edge text +
  a growing water shadow), then dives. Click / tap / **S** to shoo it (+25 pts) or it steals the
  lure — or takes the fish off the hook mid-fight and costs you one of your three endless lines.
  The wait camera re-frames automatically while it hunts so both bobber and bird stay in shot.
- **NEW MECHANIC — weed snags.** On weed levels the line snags mid-fight: a weed clump appears
  on the water, the tension bar turns into a green **shake meter** and you must tap fast within
  2.6 s or the weeds drag 34 % of your line away. Shaking free pays +15.
- **The fight is now legible.** The fish is dragged into a near lane 4.5-8 m out, offset to the
  right of the pier so the angler never hides it, rides half out of the water, is emissive for
  the whole fight and drags a **white wake + churn** so you can always find it. Fight camera
  re-framed (rod, pier, bobber and fish in one shot, no more line off-screen).
- **Fairness + feedback:** line wear cut from 95 %/s to 34 %/s (regen 16 %/s), a **red screen-edge
  pulse** on warn/surge, bigger warn window for erratic fish, hint text moved clear of the bars.
- **Water/art:** reflection strength capped and the body colour lifted so the day lake is teal
  with a sunset mirror instead of lava; per-palette glitter strength (the moon was a huge white
  smear); night palette lifted; lily pads are now notched shapes with a pale rim; ridge ends taper
  over most of their width; dock posts shortened with moss rings and cross braces.
- **Angler + dock:** chest life-vest with straps and a pocket, boots, eyes/nose/beard under the
  hat, a steel tackle box and a landing net lying on the deck.
- **Reward memory:** a persistent **TROPHY SHELF** on the trip-select screen (every species, how
  many you have landed) plus a species tally on the win card; notched panel frames on all screens.
- **Touch input** (pointer events + touch-action guard) and the bot now shooes herons and shakes
  out weeds, so `#demo` can verify the new content end to end.

Verified: zero console errors; all 13 trips load; the bot scores 104-1232 pts across levels
1/6/7/13 and wins level 1; heron hover/dive/shoo/steal and weed snag/shake/fail all observed.

## Still weak (start next round here)
- **The horizon still shows a hard vertical seam** in the sky on some angles. I widened the ridge
  taper but it is not gone — find what actually draws that rectangle (probably a ridge ribbon end
  or the sky-dome seam) and kill it.
- **The heron is a grey paper bird.** It reads as a bird now, but the neck is a stack of
  cylinders, the wings are flat cones and it has no shadow on the water that matters. It needs a
  real silhouette (curved neck tube, feathered wing shape) and a landing/take-off animation.
- **Weed snags have no sound identity** and the shake meter is the same bar as tension, which is
  confusing for a moment. Give it its own widget.
- **No underwater depth**: the lake bed is a flat dark disc; no god rays, no submerged logs, no
  shallows gradient, so the lake is still a painted sheet when you look down.
- **The dock deck is still 4 flat canvas stripes**; the planks need real gaps, nails and weathering.
- **Fish shadows are weak** — a soft dark blob. Real fish silhouettes moving under the surface
  would sell the whole "watch the shadow approach" loop.
- **Difficulty past level 10 is guesswork**; the endless mode has never been lost by the bot.
- **No music / ambience variation** per palette, and the audio is still only verified by code.
