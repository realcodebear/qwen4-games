# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 23 — NEW CONTENT: the beach fights back

Briefed as: **add real content** (levels, enemies, mechanics, modes) and keep
everything old working. I shot the menu, cup 1 runs, the new cup 8 on a forced
`haz:[8,8,8,8,8]` scratch copy, and the new mode, and read every PNG.

### The 10 worst problems I saw going in

1. **Nothing in the game ever attacked you.** Seven cups, sixty-odd hazard
   settings, and every single one was furniture: a bar spins, posts bounce, oil
   is slippery, fans blow, planks crack. Not one thing looked back at the
   player. The brief calls for enemies; there were none.
2. **One way to win.** Every cup is "last car rolling, best of 5". Score attack
   is a solo timer, not a different read on the fight. No mode where positioning
   beats shoving.
3. **No new idea after round 18.** Cups 6 and 7 are the same six hazards with
   bigger numbers and a faster AI. The difficulty curve flattens into "more AI".
4. **Picking a cup did nothing you could see.** `buildCups()` set `cupIdx` but
   never re-stated the start button, so the panel offered "START PLAYSET CUP"
   while HARBOUR was highlighted, and the attract floor kept the old car count.
5. **`startMatch()` hard-reset `mode = 'brawl'`**, so any mode chosen in the menu
   was thrown away before the first round (this is what made HOT SEAT look dead
   on my first test).
6. **The mode row was two fixed 190px cards**; a third would have overflowed the
   left panel.
7. **New hazards would have had no legend chip and no round banner**, so a
   player would meet them with no idea what they were.
8. **A gull flying at 8.4 units was an unreadable white smear** far from its own
   shadow — a scrap of paper on a top-down camera, not a bird.
9. **The crab read as a red lozenge** with no edge: no ink line, no silhouette,
   claws tucked inside the shell.
10. **A per-frame `pageerror`** (`jaw2R` was stored as `jaw2`+side, read as
   `jaw`+side+`2`) fired on every frame of any tier-8 floor.

### What I changed

1. **SEAGULL (new enemy, hazard tier 7).** A toy gull circles the plate at 5.6
   units, picks a victim (the player is picked ~2x as often), hovers over them
   for 1.25 s with a tightening floor shadow and pulsing ring, then drop-kicks
   them: an outward impulse from the middle, spin, star burst, feathers,
   "SQUAWK!" pop, hit-stop and shake. It can also swat the beach ball. It cannot
   be blocked — only read and dodged. Model built in code: scaled body, dark
   head cap, fat orange beak, googly eyes, grey wingtips, flapping wings, and a
   `shadeTex` floor blob that tracks it.
2. **PINCH THE CRAB (new enemy, hazard tier 8).** Scuttles to random waypoints
   across the mat, claws snapping, and pinches anything within 2.2 units: a hard
   lateral shove, a spin, sparks, "PINCH!" and a cooldown so it cannot machine-gun
   you. **It has a counter:** ram it above 8.5 speed (or big / boosting) and it
   flips over for 2.6 s and gives you +60 with a "FLIPPED!" pop.
3. **HOT SEAT (new mode).** A candy barber-chair cushion drops onto the mat with
   a dust ring, and every 6.5 s it telegraph s a beep, then hops to a new spot
   with a confetti landing. Park on it: +12 score every half second, and
   continuous sitting fills a 10-second hold that **wins the round with no
   knockouts at all**. Bumped off, the hold drains; three seconds empty and it
   resets. A pink left-column sticker narrates it ("YOU HOLD THE SEAT · 4.1s to
   win", "BRUISER HAS THE SEAT · knock him off!", "SEAT IS FREE"). Full brawl
   rules, 5 rounds, cups, stars and difficulty all still apply.
4. **Cup 8 — SEAGULL SHORE.** Five toys, radii 9.8→7.6, `haz:[4,5,7,8,8]`:
   pads+ball, then fans, then a gull, then gull+crab for the last two rounds.
   Trophies are now 0/24 and the menu card reads "gulls · pinch the crab · 5 toys".
5. **New hazard tiers 7 and 8 retire furniture instead of piling on it**: at
   tier 7 the gust fans step aside (the gull is the moving threat), at tier 8 the
   weak planks and the second post go, so a living thing always gets floor.
6. **Menu honesty**: clicking a cup now re-states the start button, rebuilds the
   attract floor with the right car count, and toasts the cup name and subtitle.
   `startMatch` keeps a chosen mode instead of resetting it. The mode row wraps
   and the three cards are labelled shorter.
7. **Legend + banners**: two new "on the floor" chips (🐦 dodge the dive,
   🦀 ram him hard) and the round banner says "the gulls are hunting!" /
   "hold the hopping seat for 10 s!".
8. **Readability passes** on both new enemies (dark gull cap, 25% scale-up,
   lower flight; inked rim, shell spots and bigger claws on the crab) and the
   seat's printed floor ring went from 0.45 to 0.72+ alpha.

### Verified

Zero console errors on: the menu, three cup-1 runs with driving and boosting,
the HOT SEAT mode from menu to a live round, cup 8 on a forced tier-7 file, and
cup 8 on a forced tier-8 file (the file that exposed the `jaw2` crash).

### Still weak (honest list for round 24)

- **The AI ignores both new enemies.** Bruiser will happily drive into the crab
  or sit under a gull. They need a threat entry in `aiInput` like the fans have.
- **HOT SEAT has no on-screen hold meter** — only the sticker and a countdown in
  prose. A filling bar (or a ring that fills under the cushion) would sell it.
  I also never saw a 10-second hold through to the win panel in testing.
- **Tier 8 is very busy** (bar + ball + oil + posts + gull + crab). It reads as
  chaos rather than a fight; it probably wants the spinning bar removed.
- **The gull has no counter** except moving. Hitting it, or a shield, should do
  something.
- **No touch / gamepad support** (round 22, untouched).
- **Decals still wash the plate out** late in a round (round 22, untouched).
- **Pop-ups still collide** in a scrum (round 22, untouched).
- **The camera is still solver-led**: a third of the frame is empty sea whenever
  the fight sits in one quadrant, and the sky is never visible.
- **Hot seat and the bomb/surf can fight each other**: the cushion can land in
  the surf lane or on the bar with no special rule.
- **No new music or sfx for the new content** — the gull reuses the whoosh and
  the crab reuses boing/thud.

### Older rounds (summary)

- **Round 22** — art direction pass: underside follows the crumbling radius, sea
  distance falloffs pushed past the visible range, real lighting contrast, team
  colour on the body shell, printed vinyl playmat, art-directed sea, emissive
  clouds, menu solve from the rendering camera, sculpted island base, printed
  plastic (not chrome), bigger roster faces.
- **Round 21** — responsive first 10 s: honest converging camera fit, spawn ring
  0.50 R, the GO! charge, opening protection, pop-ups thrown clear.
- **Round 20/19** — difficulty settings, hot potato, surf lane paint, hazard
  legend, procedural music, itemised round rewards, banner clamps.
- **Round 18** — HOT POTATO, SURF SURGE, cup 7 TSUNAMI TOYBOX, menu refit.
- **Round 17/16** — floor repaint, star-burst VFX, countdown rebuilt, safe rect.
- **Round 15/14** — safe-rect camera, fit-the-fight box, SPLASH! stamps, the
  BOUNTY, 5 paints, BOOST-KO / REVENGE bonuses.
- **Round 12/11** — floor print + dust/bloom grade; box-fit camera, off-screen
  chevrons, 3·2·1·GO!, climb-back bar, candy batter.
- **Round 10/9** — fit-solver honesty, toy parcels, oil slick, AI safety ring.
- **Round 8/7** — fifth toy (MOJO + herder), gust fans, weak planks, SLAM crate.
- **Round 6/5** — fit-everything camera solver, teeter + slow-mo, idle stations.
- **Round 4/3** — climbable teeter lip, SCORE ATTACK, combo/KO points, power-ups.
- **Round 2/1 + original** — sky/sea/clouds, ink, sticker HUD, arcade physics,
  AI personalities, crumbling arena, BONK pop-ups, Web Audio.
