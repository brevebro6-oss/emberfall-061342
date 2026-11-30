# Emberfall

A desktop-browser survival game built from scratch: one `index.html`, one
`<canvas>`, **zero network requests, zero external assets** — the world,
sprites, lighting and UI are all generated in code.

**Thesis:** a complete gather → craft → build → defend survival loop where the
day/night cycle changes what you must do, in a single hand-written 19KB file
(4 resource types, 3 buildables, 1 craft, wolf pack AI, 90-second day cycle).

## Play

Open `index.html` in any desktop browser. No server needed (double-click it).

| Key | Action |
|---|---|
| WASD / Arrows | Move |
| SPACE | Gather from adjacent tree/rock/bush, or attack a wolf |
| 1 | Eat berries (restores food + a little HP) |
| 2 | Build campfire (3 wood + 2 stone) — lights the night, scares wolves |
| 3 | Build wall (4 wood) — blocks wolves' pathing |
| 4 | Craft stone axe (5 wood + 3 stone) — gathers wood x2, hits harder |

## Survival loop

- **Hunger** drains constantly; at 0 your **health** starts draining. Eat
  berries; hunger above 60 slowly regenerates HP.
- **Day** (clock 0.25–0.75) is for gathering and building. Wolves spawn rarely.
- **Night** brings darkness (radial light system) and wolf packs (up to 5)
  that chase you; campfire light repels them within 160px.
- Death ends the run with your day count and score.

## Files

- `index.html` — the entire game (HTML + CSS + JS, no build step)
- `dossier.md` — judge-facing design dossier
- `screenshots/` — 1280×720 captures of every required element
- `LICENSE` — MIT (SPDX identifier on line 1)
