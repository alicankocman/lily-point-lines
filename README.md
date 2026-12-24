# Lily Point-Lines

**Author:** [Alican Koçman](https://github.com/alicankocman)

A single-file browser scene: procedural blue lilies built from thousands of points and hairline segments, set on a moonlit lake with a full day–night sky cycle. No frameworks, no build step.

## What you see

- **Hero lilies** in WebGL with petal shimmer, stamens, stems, and surface connection lines
- **Sky & lake** — animated day/night palette, stars, aurora, clouds, hills, and rippled water reflections
- **Garden** — distant lily copies along the shore, lily pads, ripples where stems meet the water
- **Butterflies** — five species palettes; they perch on open petals and fly between landing spots
- **Fireflies** at night and wing glitter while butterflies are in flight

## Controls

| Input | Effect |
| ----- | ------ |
| Move mouse / drag | Pan the view sideways |
| Tap / click | Butterflies resting on petals take off sooner |
| **Space** | Pause / resume time |

## Stack

HTML5 (layered canvases), CSS, JavaScript, WebGL 1.0 (lilies, butterflies, distant flowers), Canvas 2D (sky, pads, effects), and a small WebGL shader for the water surface.

## Run locally

**Easiest:** open `index.html` in a WebGL-capable browser (Chrome, Edge, Firefox).

**Optional local server** (if `file://` behaves oddly):

```bash
python -m http.server 8000
```

On Windows, if `python` is not on your PATH:

```bash
py -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Customize

All logic lives in `index.html`.

| Area | Where to look |
| ---- | ------------- |
| Layout seed | `_s` at the top of the script |
| Flower placement | `F` in `buildScene()` |
| Day length & sky keys | `DAY_LEN`, `KEYS`, `phase()` |
| Butterflies | `PALS`, `flies`, `makeButterfly()`, `drawButterflies()` |
| Lake & horizon | `drawBackground()`, `drawSea()`, `horizon` |
| Distant shore lilies | `GARDEN` array, `drawGarden()` |
| Lily pads | `BACK`, `FRONT`, `drawPads()` |
| Petal motion | `flow()` in the lily vertex shader |

## Files

```text
.
├── index.html
├── README.md
└── gitattributes.txt
```

## License

This repository is my own work. Add a `LICENSE` file here if you plan to publish or reuse the code under specific terms.