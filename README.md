# VisioBoard

**Open the app: https://pecalin.github.io/visioBoard/**

Plan perfboard prototypes in 3D, in the browser. Place dev boards, sensors, ICs
and passives on a 2.54 mm prototyping board, join them with jumper wires and
solder bridges, and trace which pins are connected.

Everything runs client-side, so it hosts on GitHub Pages with no backend.

## Features

- 3D board with orbit, top and bottom (solder side) views
- About 80 low-poly parts: ESP32 variants, Arduino Nano, Pi Pico, TCA9548A,
  level shifters, shift registers, sensors, passives, connectors, and displays
  (Cheap Yellow Display boards, ESP32-S3 panels, TFT, OLED, LCD, e-paper modules)
- Parts, jumper wires and solder bridges on either side of the board
- Parts can be drawn see-through or hidden, one by one or all at once (`X`)
- Dupont jumper cables through the air, F-F, M-F or M-M
- Parts can also sit beside the board on a bench grid (toggle with `G`) and be wired to it
- Female header sockets: as strips you plug boards into, or as an "On socket" option per board
- Net tracing: hover a pin to see everything joined to it; short-circuit warnings
- Adjustable row spacing, lead spacing and header length per part
- Undo/redo, autosave in the browser, save/open as a JSON file, PNG export

## Controls

| Action | Input |
| --- | --- |
| Orbit / pan / zoom | Drag / right-drag / wheel |
| Select, Wire, Bridge, Dupont, Erase | `V`, `W`, `B`, `D`, `E` |
| Rotate part | `R` |
| Move part to the other side | `F` |
| Show / hide the bench grid | `G` |
| All parts solid / see-through / hidden | `X` |
| Delete selection | `Del` |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` |
| Cancel | `Esc` |

Wires and bridges are created on the side of the board you are looking at.

## Develop

```
npm install
npm run dev
npm run build
```

## Deploy

Pushing to `main` builds and deploys through `.github/workflows/deploy.yml`.
In the repository settings, set **Pages → Source** to **GitHub Actions** once.

## Adding a part

Parts are data in `src/parts.ts`. A two-row breakout board is one `dual({...})`
call with its pin names and default row spacing; a single-row module is one
`single({...})` call.

## Layout

| File | Role |
| --- | --- |
| `src/model.ts` | Design format (positions in mm), load validation |
| `src/parts.ts` | Parts library |
| `src/nets.ts` | Net tracing and short detection |
| `src/meshes.ts` | Low-poly part meshes |
| `src/scene.ts` | three.js view and picking |
| `src/editor.ts` | Tools, undo, autosave |
| `src/ui.ts` | Toolbar, palette, inspector, files |
