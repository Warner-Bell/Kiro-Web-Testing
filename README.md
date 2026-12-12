# Kiro Web Testing: Single-File Browser Demos

Six self-contained browser demos, each one a single HTML file with its CSS and JavaScript inline.
No build step, no package manager, no server, no network calls. Open a file, it runs.

The repo exists to exercise an AI coding agent (Kiro) on small, visual, immediately testable
targets: games, a fractal renderer, a physics toy, an algorithm race, a raycaster, and a slide deck
about the agent itself. Every demo was generated and iterated with the agent, then kept exactly
as the browser renders it.

## The demos

| Demo | File | What it is |
|------|------|------------|
| Space Invaders | `space-invaders.html` | Classic arcade shooter. Move, fire, invaders descend, score, game over. |
| Fractal Explorer | `fractal-explorer.html` | Mandelbrot set renderer with real-time zoom and pan. |
| Particle Simulator | `particle-sim.html` | Interactive particle physics with several modes, including gravity and collisions. |
| Sorting Visualizer | `sorting-visualizer.html` | Sorting algorithms racing side by side as animated bar charts. |
| DOOM Raycaster | `doom-raycaster.html` | First-person raycasting engine with WASD movement and a live minimap. |
| Kiro Presentation | `kiro_capabilities.html` | Ten-slide interactive deck on what the agent does (code generation, testing, architecture, Git integration, browser automation, context awareness). |

`index.html` is a hub page linking to all six. `kiro_capabilities.pptx` is the same deck as a
PowerPoint file for offline viewing.

## Why single-file

Each demo is one `.html` with everything inline because that is the shape that makes agent output
easiest to judge:

- **Zero setup.** A reviewer double-clicks the file. There is no toolchain to install and no
  environment to drift, so a failure is the demo's fault and nothing else's.
- **One artifact per task.** The whole result of a prompt is one diffable file. What the agent
  changed is what the browser shows.
- **No hidden dependencies.** Nothing is fetched from a CDN at runtime, so the files render the same
  offline, in a sandbox, or years from now.

The trade-off is deliberate: no shared code between demos, and nothing here is structured for
reuse. These are probes, not a library.

## Run it

```bash
git clone https://github.com/Warner-Bell/Kiro-Web-Testing.git
cd Kiro-Web-Testing
```

Then open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari) and click a card.
Or open any demo file directly.

If you prefer a local server (not required, but some browsers restrict a few canvas operations on
`file://` URLs):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

### Controls

- **Space Invaders**: left/right arrows to move, space to fire, P to pause.
- **DOOM Raycaster**: W/A/S/D to move and strafe, arrow keys to turn, Shift to sprint, click the
  canvas for mouse look, M toggles the minimap, H toggles the on-screen help.
- **Fractal Explorer**: scroll to zoom at the cursor, click to recenter, on-screen buttons for
  color cycling and reset.
- **Particle Simulator**: click and drag on the canvas to interact, on-screen controls for mode.
- **Sorting Visualizer**: on-screen controls (algorithm, speed, start).
- **Kiro Presentation**: arrow keys, space, Home/End, or the on-screen buttons to change slides.

## Repo layout

```
index.html                 hub page
space-invaders.html
fractal-explorer.html
particle-sim.html
sorting-visualizer.html
doom-raycaster.html
kiro_capabilities.html     interactive slide deck
kiro_capabilities.pptx     the same deck as PowerPoint
LICENSE                    Apache-2.0
```

## Status

Finished as demos. There is no roadmap, no test suite, and no production target: these are
browser toys built to test an agent, kept because they are fun to run.

## Verified

2026-11-08: loaded every page from a fresh clone over both `file://` and
`python3 -m http.server`, in headless Chromium and Firefox. Confirmed each demo renders,
its documented controls work (keyboard, zoom and pan, mode switches, the sort race, and all
ten deck slides forward and back), every hub link resolves, and no page requests anything
from an outside origin (nothing is fetched from a CDN at runtime). WebKit/Safari was not
exercised in this environment.

## License

Apache-2.0. See `LICENSE`.
