# Shaggy Dog — Procedural Three.js Avatar

An interactive, single-file 3D procedural Three.js model inspired by `words-avatar.webp`.

**Live demo:** https://riziles.github.io/words/

## Features

- **Procedural shaggy coat**: Layered wavy, clumped fur locks with root-to-tip ambient occlusion and a golden-hour backlit rim sheen.
- **Interactive camera**: Drag to orbit, scroll to zoom, or switch between **Avatar**, **3/4**, **Full body**, and **Auto-rotate** presets.
- **🎅 Dance mode**: Toggles a 3D Santa hat, falling snow, beat-synced dancing animation, and a procedural Web Audio MIDI-style Christmas medley (*Jingle Bells* + *We Wish You a Merry Christmas*).
- **⛷️ Ski minigame**: Mobile-friendly downhill skiing game starring the dog in skis and a knit scarf — steer via touch drag, tap left/right, or arrow/A-D keys to dodge snowy pines and boulders while collecting golden bones (`localStorage` high score + Web Audio SFX).
- **⏺ Record**: Captures the dancing dog directly from the canvas + Web Audio synth and downloads an `.mp4` or `.webm` video (automatically hidden on unsupported browsers).
- **Zero build step**: Everything lives in `index.html` using ES modules and Three.js via import map.

## Running Locally

Serve the directory over HTTP (required for ES modules):

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## URL Query Parameters

| Param | Description | Example |
| --- | --- | --- |
| `view` | Initial camera preset (`avatar`, `three`, `full`) | `?view=full` |
| `santa` | Start with Santa hat, snowfall, and dance pose enabled (muted until clicked) | `?santa=1` |
| `ski` | Start directly in the downhill ski minigame | `?ski=1` |
| `bare` | Hide fur meshes to inspect underlying anatomy | `?bare=1` |
| `still` | Render `N` frames then stop (useful for headless screenshots) | `?still=5` |
| `seed` | Override the deterministic PRNG seed for fur placement | `?seed=12345` |

## Files

- `index.html` — Complete Three.js scene, procedural fur engine, Santa hat, snowfall, and Web Audio synthesizer.
- `words-avatar.webp` — Reference photo for likeness, coat colors, and lighting.
- `AGENTS.md` — Architecture and visual-verification guide for coding agents.
