# Lily Point-Lines

**Author:** [Alican Koçman](https://github.com/alicankocman)

A browser-only WebGL piece: one HTML file, no frameworks, no build step. Procedural geometry builds a lily plant from thousands of points and hairline segments; a small vertex shader adds slow motion, ripple, and grain.

## What you see

- Three open lilies with layered petals, gradients, and stamen detail
- One wilted flower and one closed bud on shared stems
- Leaves and connecting lines between nearby surface samples
- Mouse or touch to rotate; **Space** to pause

## Stack

HTML5 canvas, CSS (full-viewport layout), JavaScript (scene generation), WebGL 1.0 (points and lines).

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
| Wilted flower / bud | `wilt`, `bud` in `buildScene()` |
| Leaves | `addLeaf()` calls in `buildScene()` |
| Colors | `C` |
| Petal shape | `petalSurface()`, `petalOpts()` |
| Stamens | `addStamens()` |
| Density | point counts in `addPetal()`, `addLeaf()`, `addBud()`, `addStem()` |
| Line web | connection loop in `buildScene()` |
| Motion / shimmer | `flow()` in the vertex shader |

## Files

```text
.
├── index.html
├── README.md
└── gitattributes.txt
```

## License

This repository is my own work. Add a `LICENSE` file here if you plan to publish or reuse the code under specific terms.