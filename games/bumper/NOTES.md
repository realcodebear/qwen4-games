# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(~3100 lines, three r187 + `RoomEnvironment` / `RoundedBoxGeometry` / post-processing).

## Round 3 — NEW CONTENT + a balance pass (this round)

Round 2 rewrote the art. This round was briefed as **new content**, and while playing
it I found the game was also *broken* in a way no screenshot showed: the AI drove
itself into the sea inside three seconds, so most rounds were over before the player
had done anything. Both jobs got done.

**New content**

1. **The beach ball** — a big striped ball that ricochets around the floor, hops on
   the spot, bounces off the crumbling lip with sparks/rings/shake, and slams cars
   (impulse + spin + `BOUNCE!` + squash + hit-stop). It has a floor shadow that shrinks
   as it hops, and a minimum speed so it never stalls.
2. **Launch pads** — two squishy trampolines per floor (dome + rim + printed arrows).
   Drive over one and you are thrown 12.5 m/s upwards: airborne cars ignore car-car
   collisions (`c.airT`), and landing puffs dust, a ring and a thud.
3. **Real ballistic Y** — the old code lerped `c.y` to 0 every frame, so nothing could
   ever be airborne. Pads, ball slams and the clutch save now fly properly.
4. **Three new power-ups**: `SHIELD` (a soap bubble that eats one trip into the sea —
   the player finally has defence), `NITRO` (boost off cooldown + top speed + exhaust
   sparks) and `GOO` (a hazard crate in purple/black: whoever grabs it is spun out and
   slowed for 2.8 s; the AI steers around it). Crate art differs for traps.
5. **Cup 5 — MAYHEM PIER** (ball + pads + oil + bar + goo, ai 1.42). The trophy shelf
   is now data driven (`CUPS.length*3`), saves pad/shrink to fit any cup count.
   Hazard level 4 was added; TOYBOX PRO round 5 now uses it, so the old cups ramp into
   the new toys instead of stopping.
6. **SUDDEN DEATH** — 2-2 after five rounds no longer ends in a dead heat: one extra
   tiny everything-on floor, "one KO wins the cup". `#play-sd` jumps straight to it.
7. **New round rule: nearest-the-middle wins.** When the floor is fully sunk and two or
   more cars are still rolling, a 6 s countdown runs and the closest car to the centre
   takes the round. Kills the endless staring matches and makes "hold the middle" a tactic.
8. **KO tally** — every car tracks knockouts, `DOUBLE TROUBLE!` / `RAMPAGE!` banners at
   2 and 3+, and the end panel shows "N knockouts" per car.

**The 10 worst things I saw, and what I did**

1. *AI suicides* — BRUISER went into the sea at t=3 s of the easiest cup, every time.
   Fixed three ways: the AI never aims at a point outside `R-2.6`, the edge blend is now
   predictive (`margin` from its own stopping distance and outward speed), and it brakes
   (`thr=-1`) well before the lip instead of at `R-2.7`.
2. *Rounds over in 10 s* — added a 3 s AI **warm-up** (nobody hunts before ~3 s, nobody
   boosts before ~1.5 s) and the centre-win rule above. `ai.t` used to start at `rnd(0,.2)`
   which also skipped the first think tick.
3. *One hit = one KO* — restitution 0.92 + a 16-unit swing kick launched victims at 15 m/s.
   Now `e=0.6`, kick capped at 12·0.44, and the squish eats up to 26% of both cars' speed.
4. *A NaN killed the render loop* (`ai.side` was read before its first think tick → the
   steering went NaN → `setTargetAtTime` threw every frame). Initialised `side/threat`,
   and added a physics watchdog that resets any non-finite car instead of dying.
5. *Cars started touching* (0.58R) so every round opened with a pile-up — now 0.66R,
   and the SD intro no longer shrinks the floor under the toys (that dropped all four
   on the lip at the whistle).
6. *The camera was far too wide*: the fit goal was 0.84 measured on the *worst* axis, so
   on 16:9 the toys were half size. `CAM_FIT` 0.98 + pitch 0.655 — the fit still
   guarantees the whole lip is in frame, it can only make things bigger.
7. *Pop-ups landed on the HUD* (KO! over the round plaque, BONK! under the banner).
   The clamp band is now y 214..h-104 and x 110..w-110.
8. *Crates fell through the crumbling lip* — a landed crate outside `r-1.1` splashes
   away with a "gone!" pop.
9. *The ball's texture was a white egg from above* (cream bands at the poles). One
   mid band + smaller ink star now; the ball is 1.08 instead of 1.25.
10. *Attract mode was a blob* — the warm-up used `roundTime`, which never advances on
    the menu, so all four AI drove to the centre and stuck together. Menu now uses
    `warm = 1`.

Also: pads got a visible dome/rim (they read as printed discs before), hazard chips for
the ball and the pads, `#cup3` / `#play` / `#round4` / `#sd` / `#end` / `#lose` / `#trace`
dev hashes for QA.

## Still weak (honest list for round 4)

- **Balance is still too lethal.** With an idle player the round ends in ~5 s even after
  the fixes; three AIs also murder each other fast on a small floor. The knockback is
  better but not tuned by play — it needs a pass with a real human driving.
- **Only one game mode.** No time attack / survival / 2-player, and no way to pick the
  number of rounds. Sudden death exists but there is no meta-progression around it.
- **The four cars still look the same.** The personalities are only in the name plate.
- **The oil slick reads as a black hole**, not as oil; the palette fight with the pads
  on the same floor is unresolved.
- **No touch / gamepad input**, no rebinding, no music. Sound is still untested by ear.
- **Spectating after you are out is still dull** (ENTER to fast-forward is the only escape).
- **Bloom is still nearly invisible**; shadows are short, so cars read as blobs on the
  bright floor.
- **The sea is quiet** past the crowd rings (carried over from round 2).
- **The centre-win rule has no on-screen distance cue** — the banner says "hold the
  centre" but nothing shows who is winning it.
- **Hazards can stack badly** on a small floor (ball + bar + 2 pads + oil in an 8-unit
  disc is chaos, not difficulty). Needs placement rules that keep lanes open.

## Older rounds (summary)

- **Round 2** — full art-direction pass: sky/sea/cloud rewrite, cream-ringed toy cars with
  ink outlines and googly eyes, printed floor with a live danger stripe, key/fill/rim
  lighting, printed-sticker HUD, pop-up collision avoidance, bloom + grade pass, and a
  measured `fitDistance()` camera.
- **Round 1** — camera fitted to the action; sea/crowd/toys; drift, pause, camera toggle,
  clutch save; AI targeting rewritten; four cups with stars, unlocks and a save; KO toast,
  confetti, slow-mo and hit-stop; HUD compacted; bug fixes.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions and an
  aggressor bonus, three AI personalities, power-ups, hazards, a shrinking crumbling arena
  with instanced debris, comic BONK pop-ups, Web Audio only.
