# White Corner Wardrobe — Interactive 3D Project

Interactive 3D viewer and configurator for your **185.5 × 160.4 × 201.2 cm** (`60.4 cm` deep) L-shaped corner wardrobe in **matte white wood**, featuring **10 interior variations** (7 simple everyday layouts + 3 styled upgrades).

## How to Open
- Double-click `index.html` to open directly in Safari, Chrome, or Firefox (100% offline, zero dependencies).
- Or serve locally:
  ```bash
  python3 -m http.server 8090
  ```
  and visit `http://127.0.0.1:8090`.

## Controls
- **Left-drag**: Orbit 360°
- **Scroll**: Zoom in / out
- **Right-drag (or Shift + drag)**: Pan
- **Camera buttons**: Jump to `3/4 View`, `Left Bay`, `Corner`, `Right Bay`, or `Top Plan`
- **Toggles**: Show/hide `Dimensions` (`185.5`, `160.4`, `201.2`, `60.4`), toggle `Warm LEDs`, cycle `Doors` (`Open` / `Glass` / `Closed`)
- **Export `.OBJ`**: Downloads the currently selected variation as an exact centimeter-scaled 3D `.obj` model for Blender, SketchUp, or macOS Quick Look.
