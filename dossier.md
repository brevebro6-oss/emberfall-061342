# Emberfall — Judge Dossier

**Entry thesis:** a complete gather → craft → build → defend survival loop where
a real 90-second day/night cycle changes what you must do, hand-built in a
single 19.5 KB `index.html` with zero network requests and zero external
assets — 4 gatherable resources, 3 buildables, 1 craft, wolf-pack AI with
fear-of-fire pathing, radial night lighting, and 5 always-readable HUD systems.

## How the game satisfies the brief

| Brief requirement | Where it lives |
|---|---|
| Desktop browser game, keyboard + mouse | `index.html` — WASD/arrows + number keys; runs from `file://` |
| No network requests | All art is canvas-drawn code (no images, fonts, fetches, CDNs). Verify: DevTools network shows 0 external requests. |
| Original | All code written from scratch: deterministic LCG PRNG worldgen, custom wolf AI, gradient-based light system, hand-drawn sprites via path primitives. |
| Complete | Full loop: gather → eat → craft → build → night defense → death screen with day count & score. Win/lose conditions exist (survival score; death on HP 0). |

## The five screenshot requirements

1. **Character on a world with day and night** — `01_day_camp.png` (DAY 2 · Day)
   and `02_night_wolves_campfire.png` (DAY 3 · Night): the sky gradient
   interpolates through 9 keyframes of the cycle; night applies a radial
   darkness layer with warm light holes from the campfire and player aura.
2. **Health and hunger readouts** — big bordered bars, top-left, 18px bold
   monospace numerals ("HP 88", "FOOD 58"). Hunger drains 1.4/s; at 0, HP
   drains 3/s; above 60 food, HP regenerates 0.6/s.
3. **A small inventory** — INVENTORY panel with Wood/Stone/Berries counts.
4. **Something gathered and something built** — gathering proven in
   `03_gathering_day.png` (player mid-swing at a rock, wood x14 / stone x8 /
   berries x6 collected) and building in `01`/`04` (campfire with animated
   flame, stone walls, "Built: 1 fire · 6 wall" counter, "AXE crafted" badge).
5. **A threat on screen** — three wolves stalking the campfire light in `02`
   (WOLVES 3 in HUD). Wolves spawn on a timer, more at night (up to 5), chase
   the player, bite for 8 HP, and are repelled by lit campfires (160px) — they
   can also be killed (SPACE, harder without the axe).

## Systems inventory (code map)

- **Worldgen** — 48×40 tile grid, deterministic seed; two lakes with sand
  shores; trees/rocks/berry bushes with finite quantities (`grid`, `res`).
- **Day/night** — `clock` 0..1 over 90 s; `skyColor()` 9-stop interpolation;
  `drawNight()` radial gradients for darkness + firelight.
- **Survival stats** — hunger drain, starvation damage, well-fed regen,
  berry eating (1 key).
- **Gathering** — SPACE swings at the best adjacent resource; 2× wood with
  crafted axe (4 key: 5 wood + 3 stone); resources deplete and vanish.
- **Building** — campfire (3 wood + 2 stone; light + wolf repel, 60 s fuel),
  wall (4 wood; blocks wolf pathing).
- **Threats** — wolf spawn timer (4.5 s night / 14 s day), chase AI with
  solid-tile respect, bite cooldown, campfire fear, player counterattack.
- **Feedback** — particle bursts, floating combat text, score, death screen.

## Verification performed

- Loaded in a real headless browser (`agent-browser`, Chromium): **zero
  console errors** after multi-minute play.
- Simulated input: held D-key → player moved 99 px over 3 s (headless rAF
  throttling; full speed in a foreground browser); SPACE gathered 2
  wood from an adjacent tree; Digit2 built a campfire through the real key
  handler; staged wolf at melee range bit the player −8 HP with cooldown.
  (One worldgen bug found & fixed during this pass: the spawn tile could
  generate solid, freezing movement — spawn clearing now guaranteed.)
- Day counter, clock advance, hunger drain, HP loss, and berry eating all
  confirmed via in-page state inspection.
- All four 1280×720 screenshots inspected visually: HUD text 16–20 px bold,
  every required element legible.

## Screenshots

| File | Scene |
|---|---|
| `01_day_camp.png` | Day camp: campfire + walls, full inventory, axe badge |
| `02_night_wolves_campfire.png` | Night: darkness, campfire glow, 3 wolves |
| `03_gathering_day.png` | Mid-gather at a rock, particles, stocked inventory |
| `04_dusk_craft_build.png` | Dusk: "wall built!" floater, wall line, dusk HUD |
