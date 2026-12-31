# CAD Pin Reviewer (3D Design Review for AI & Hardware Teams)

A **zero-dependency, single-file WebGL 3D CAD viewer** built by **Robots Ltd.** that lets you drop in `.stl` files, rotate/pan/zoom *inside* hollow structures, explode multi-part assemblies, and **click directly on any 3D surface** to drop numbered review pins with exact part names and `(X, Y, Z)` mm coordinates.

Copy your pinned comments in one click as structured Markdown to paste directly into an AI CAD engineer or hardware issue tracker.

## Features
- **Zero Build Step, Zero External 3D Libraries:** Pure WebGL1 + vanilla JavaScript in a single `index.html`.
- **Drag & Drop Multi-Part `.STL` Loader:** Drop one or more binary/ASCII `.stl` files right into the viewport to inspect an assembly immediately.
- **Interior Close-Up Zoom:** Tight `0.4 mm` near-clip plane and `5 mm` minimum zoom distance let you push straight inside hollow enclosures to inspect ribs, standoffs, and wiring conduits.
- **Explode Slider & Per-Part Visibility:** Pull parts apart smoothly and toggle individual shells or hardware layers on/off.
- **Exact Ray-Triangle 3D Comment Pins:** Click anywhere on the model to anchor a numbered pin to that exact part & `(X, Y, Z)` mm surface coordinate (pins stay locked to their part even while exploding).
- **One-Click AI Handoff (`Copy Comments`):** Exports a clean Markdown list of all pinned feedback ready to paste into your engineering chat or GitHub issue.

## Quick Start
1. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari) — no server required.
2. Inspect the built-in multi-part demo enclosure, or drag and drop your own `.stl` files onto the canvas.
3. **Controls:**
   - **Left-drag:** Orbit 360°
   - **Right-drag / Shift+drag:** Pan
   - **Scroll wheel:** Zoom (all the way inside hollow parts!)
   - **Single click on model:** Drop a numbered 3D comment pin

## License
MIT — Copyright (c) 2026 **Robots Ltd.**
