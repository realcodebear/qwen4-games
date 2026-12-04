# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed. The pendulum is the character: heavy loads swing wide, slow you and
give you a boost if you pump the swing. 8 shifts, escalating wind, 1-3 stars by time left.

## Round 1 (this round) — bugs, controls, camera, game feel
10 worst problems found by playing 8+ screenshots:
1. Camera 40 m away: the magnet was ~30 px, unreadable, and 35% of the frame was empty sky.
2. The crane girder ran ALONG the camera axis, so a giant yellow slab sliced diagonally across every
   shot and hid the yard, the truck and the scrap.
3. Runway rails cast huge black shadows that looked like girders lying on the ground.
4. Silent control failures: SPACE to release did nothing below 5.5 m with zero feedback.
5. Three-state SPACE toggle with no indication of the current state.
6. No ground marker: you could not tell where the magnet would land.
7. Truck bed glow was additive green over blue = dark teal; the goal did not read at all.
8. Level 1 was probably unwinnable (800 kg of 30-70 kg scrap in 90 s, ~9 s per round trip).
9. No drop/impact feedback: the magnet hit the dirt silently, no dust, shake or squash.
10. No pause; time-up ended the run instantly even while carrying a load; blob shadow stayed hidden
    after returning to the menu; cable used ad-hoc rotation math.

Fixed:
- Camera rebuilt: follows the magnet at ~20 m, zooms with load height and weight, look-ahead from
  velocity, focus biased toward the truck near the bed. Yard now fills the frame.
- Crane rebuilt as a proper gantry: rails along Z at both yard ends, slim open truss girder along X
  (perpendicular to the camera), trolley + operator cab ride the girder. Rails no longer cast shadows.
- One-button control: SPACE drops / (auto-grab + auto-haul) / releases. Release always works, and
  releasing over the bed snaps the load in; releasing elsewhere shows "MISSED!".
- Electromagnet attraction: loose scrap within 3.6 m is dragged to the magnet with sparkles, so
  grabbing is forgiving instead of fiddly. Grab = shock ring + sparks + hit-stop + shake + squash.
- Ground reticle under the magnet, energised glow ring + field cone when lowered, landing dust,
  slam sound, chain-combo bonus time (+3..+n s) with a HUD combo readout.
- Truck: green emissive bed, pulsing beacon column and animated chevrons — goal obvious from anywhere.
- Retuned all 8 levels (targets/time/heavy-tier), scrap now spawns in 6 heaps instead of confetti.
- Yard dressing: tyre piles, crushed husks, barrels, scrap mountains for depth; cooler shadows +
  rim light + a dirt texture with patches/gravel so the palette is not one flat orange.
- Pause (P/Esc, panel with resume/restart/quit), final-load grace when the clock dies mid-carry,
  big centred timer, prompt pill that always says what SPACE does, keys cleared on state change,
  cable orientation via lookAt, best-kg shown on the level grid and HUD.

## Still weak (honest, for the next round)
- The girder still occupies the top ~15% of the frame; a shorter girder or a higher camera would fix it.
- Delivery aim is forgiving but the load still tumbles unpredictably when you release off-centre.
- Wind is only a force on the magnet; no visual gust front, and the HUD arrow is approximate.
- Levels 1-3 have no new mechanic — the curve is weight/wind/count only. No mid-level second truck.
- No touch/gamepad support; sound still untested by ear (headless).
- Scrap heaps can overlap the tyre/barrel decor at the yard edges; harmless but slightly sloppy.
