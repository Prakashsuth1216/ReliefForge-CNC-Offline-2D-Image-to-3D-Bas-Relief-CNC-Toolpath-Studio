# ReliefForge CNC — 3D Bas-Relief & Toolpath Studio

**ReliefForge CNC** is an offline-first desktop and mobile application for converting 2D images and depth maps into CNC-ready 3D bas-reliefs, 360° 3D sculpted cutouts, and machining toolpaths.

## Screenshots

| Startup Upload Studio | 3D Relief Preview (Brass PBR) |
|---|---|
| ![Startup Studio](docs/screenshots/01-startup-studio.png) | ![3D Relief Preview](docs/screenshots/02-3d-relief-brass.png) |

| Depth Map Mode (16-bit Grayscale) | CNC Design Vault (588 Designs) |
|---|---|
| ![Depth Map Mode](docs/screenshots/03-depth-map-mode.png) | ![Design Vault](docs/screenshots/04-design-vault.png) |

## Key Features

- **Image-to-Depth & 3D Relief Engine**
  - **Ornament AI**, **Portrait AI**, and **Lossless Grayscale Heightmap** modes (`16-bit`, `32-bit`, `64-bit`, `128-bit`, `256-bit` precision options).
  - Outward-extruding polarity detection for dark-on-light line art, stencils, and portraits, preserving facial features and fine surface details.
  - **`360° 3D Sculpt`** geometry mode that removes flat outer backgrounds/frames to produce a true 3D shape model, alongside **CNC Plaque (Flat Back)** mode.
- **Professional 3D Viewport & Zoom**
  - Real-time WebGL2 PBR preview (`Brass`, `Silver`, `Walnut Wood`, `Rosewood`, `White Jade`, `Terracotta`, `Anodized Slate`, `ArtCAM`, `Blender`).
  - Camera presets (`Front`, `Back`, `Left`, `Right`, `Top`, `3D`, `Ortho/Persp`), directional light angle/elevation controls, wireframe/vertex/toolpath overlays, and **ROI Super-Resolution** zoom (`2600%+`).
  - **Depth Map Mode** with `Gray`, `Thermal`, `Hillshade`, and `Contours` views plus `Split` original comparison.
- **Sculpting & Mesh Tools**
  - Interactive 2D/3D brushes (`Raise +`, `Lower -`, `Smooth`, `Flatten`, `Erase`, `Restore`) with radius, strength, falloff, symmetry, mask, and undo/redo.
  - CNC mesh validation (watertight/manifold check, bounding dimensions, triangle/vertex stats inside optional **System Stats**).
- **Persistent Library, History & Design Vault**
  - Auto-saves imported images, generated reliefs, saved `.rfproj` projects, and exported `.nc` toolpaths to `~/ReliefForge/Library` with search, type filter, sorting, drag-to-stage, and right-click management.
  - Built-in **Vault** containing 20 lossless 16-bit TIFF reliefs and 568 procedural CNC designs across *Mandir & Spiritual*, *Furniture & Doors*, *3D Wall Panels*, *Coins & Medallions*, and *Architectural* categories.
- **CNC & 3D Exports**
  - Export **STL**, **OBJ**, **16/32/64-bit TIFF**, **PNG**, **JPG**, **RAW**, and **GRBL / Mach3 / LinuxCNC G-code (`.nc`)** toolpaths with live 3D toolpath simulation.
- **Cross-Platform**
  - **Windows** (`ReliefForge-CNC.exe` / portable ZIP)
  - **Linux** (`ReliefForge-CNC-Linux` standalone executable or `python3 main.py`)
  - **Android** (`ReliefForge-CNC.apk`, automatic landscape mode)

## Running from Source

```bash
pip install PySide6
python3 main.py
```

## Security & Privacy

- Runs locally on `127.0.0.1` (ephemeral port) with no telemetry or cloud uploads.
- User library assets remain local in `~/ReliefForge/Library` (or app-private storage on Android).
- URL imports enforce `http(s)` and block private/loopback/link-local IP ranges.
