# Marble Labyrinth — iteration notes

## Round 19 (camera + hound brains + trick points, boards 66-68)

### The 10 worst things I saw when I started this round
1. **The board was small in a big empty frame.** At FOV 32 / elevation 0.99 the
   tray filled barely half the width; a third of the screen was bare desk on each
   side and the marble was a peppercorn. Nothing about it felt like a toy you lean
   over.
2. **The tray still sheared in frame at tilt** (open since R18): steep perspective
   + the tilt counter-shift turned the board into a leaning trapezoid.
3. **The white blob on the left brass rim** (open since R16) — a blown specular dot
   that survived bloom and read as an artifact.
4. **Hounds were still dumb.** They walked straight at you and stopped DEAD against
   a shelf, so a player could jail one behind cover and the "enemy" became
   decoration. No telegraph, no sound, no warning of any kind.
5. **A hound's dashed leash was painted straight over the chasm and over holes** —
   dashes floating in mid-air over the void (very visible on board 65/68).
6. **Card meta text ellipsed**: every board with a clock cap AND gems read
   "130S…"/"55s cap…" on the level grid.
7. **Skill paid nothing.** Gem pickups and checkpoints were the only scored events;
   running past a dog, or threading a corridor at speed, was worth zero points.
8. **Level thumbnails do not draw hound leashes / gust lanes** — a board's danger
   is invisible in the grid (open since R18).
9. **Star thresholds are still unmeasured guesses** for every board (oldest item).
10. **The last three boards (63-65) have never been completed by anything**, and
    nothing in the game rewards a player for *how* they finished.

### What changed
**THE CAMERA (1, 2).** FOV 32 → **24** and CAM_ELEV 0.99 → **0.87**. Flatter
perspective, longer lens, lower eye. The tray is now ~25% larger in frame, the
near/far rails stay almost the same size (so the board reads SQUARE at every tilt
instead of leaning), and the dead desk is gone. Verified at 1280x720 and 1000x640.

**THE WHITE BLOB IS FIXED (3).** Root cause found at last: `MAT.frame` had
`clearcoat: 0.4` with NO clearcoatRoughness, i.e. a mirror lacquer on the rail —
the lamp spot reflected off it as one blown white dot. Now clearcoat 0.18 @
roughness 0.6, plus brass metalness 0.92→0.88 / roughness 0.36→0.55. Re-shot: the
rim is a soft sheen and the blob is gone from every angle tested.

**HOUNDS ARE NOW PREDATORS (4).**
- **Whisker routing**: a hound tests the ground 8 ways (`houndFree` / `houndStep`)
  and slides along a shelf instead of stopping in it, keeping a preferred hand so
  it orbits cover rather than jittering. Cover is now a DELAY, not a wall.
- **It refuses holes and chasms** — a dog can no longer stroll into a pit, which is
  what finally makes a long-chain hound (65, 68) a real threat on a ring.
- **THE TELEGRAPH**: the frame a dog acquires you it freezes for 0.5 s, crouches,
  the eye flares 2x, a ring pulses and it **growls** (new `SFX.growl`, a rising
  sawtooth). Then it lunges at 1.35x inside 3.4 units. A chase you can hear and
  see coming is a chase you can plan for.
- **THE SLIP (7)**: passing inside 1.35 units of a dog without being hit pays
  **+140 trick points**, a combo tick, a whip of air (`SFX.slip`) and a "SLIP!"
  pop. `trickPts` feeds the live score AND the end panel. The dangerous line is
  now the good line.

**THE CUTTER (new behaviour).** `hounds:[{cut:true}]` — while a pack-mate is
chasing, a cutter runs to your INTERCEPT point (your position + your velocity x
0.62) instead of your position. Running straight is now the worst thing you can
do; the answer is to change direction.

**THREE NEW BOARDS — all open from the grid, 68 total:**
- **66 The Cross Cut** — the cutter is introduced against two bellows lanes: the
  air blast is a free change of heading, which is exactly the counter to it.
- **67 The Stockyard** — belts + one gust + a THREE-dog pack and a sealed cup: the
  belts make you fast and predictable, and the third dog sits on the cup itself.
- **68 The Long Night** — the finale. `dark` (the plate is only visible inside the
  marble's lantern), the orbiting cup over the chasm, one chaser and one cutter on
  the ring, and a 130 s clock on top of everything.
All three verified: `__M.sweep()` = **68 boards, 0 errors**, and a cell-conflict
check over 63-68 finds no cell used twice (start/goal/gem/hole/bumper/pin/wall/
hound home all distinct).

**GRID TEXT (6).** `.lv .b` no longer nowrap+ellipsis; it wraps to a fixed two
lines on every card. "130s cap / --.-- / ◆0/2" is fully readable and every card in
a row is still the same height. Re-checked at 1000x640: 68 cards fit inside the
window with nothing clipped.

### Verified with shot.mjs
- menu at 1280x720 and 1000x640 · board 1 played with the keys · board 66 and 68
  built and shot · `sweep()` 68 boards 0 errors · **zero console errors on every
  shot this round**.

### Still weak (honest list for round 20)
- **The bot still cannot beat a hound board.** It has no idea a dog exists, so 63,
  66, 67 and 68 are verified geometrically and visually but never COMPLETED by
  anything. A hound-aware bot (a leash-avoidance cost in its BFS) is the only way
  to earn "solvable" honestly — and it would also finally MEASURE the star times
  (9), which have been guesses since round 3.
- **The cutter has no tell.** It picks its intercept silently; a painted arc or a
  second ring pulse when it commits would make it readable. It is also only useful
  when a pack-mate is hunting — on a lone-cutter board it is just a fast dog.
- **SLIP is invisible as a system.** It pays points, but nothing on the HUD says
  "you can earn points by dodging" — no combo chip label, no tutorial line.
- **Thumbnails (8)** still draw none of the R18/R19 threats: no hound leashes, no
  cutter marker, no gust lanes. Boards 63-68 look like plain plates in the grid.
- **The dark board (68) is not dark enough.** The lantern is strong enough to read
  the whole plate anyway, so the "you only see a little" idea does not land.
- **Seesaw pits are still one cell deep; the notch still has no click** (open R15).
- **No best-run ghost / replay** (open R15) — the strongest replay hook left.
- The grid's last row is 8 of 20 at 1000px wide — cosmetic.

### Earlier rounds (condensed)
- **R18** THE HOUND (leash + body check), boards 63-65, camera squareness, card text.
- **R17** plate/shelf value split, low lamp, orbit-cup 61, three-arm 62.
- **R16** frame fitted at full tilt, brake, pickup magnet, roll dust, par bar, 59-60.
- **R15** board 1 rebuilt, THE NOTCH, 56-58, tray follows the plate.
- **R14** skim, seesaws, 54-55, camera aspect fit. **R13** flippers, 51-53, finale.
- **R12** three-value light split, ice/mirror, THE SWELL, 49-50.
- **R11** drive/drag, the vise, 47-48, bench rattle. **R10** mirror glass, brass
  console, 45-46. **R9** magnet coils, medals, live score, 42-44. **R8** mortars,
  camera follow, 39-41. **R7** rosette goal. **R6** grid fit. **R5** zone textures.
- **R4** pits, bridges, gates, wardens, wreckers, conveyors, sealed cups.
- **R3** bumpers, spinners, movers, ice, mud, gems, combos, audio, skins.
- **R1-2** the toy: plate, tray, PMREM env, tilt physics, holes, level select.
