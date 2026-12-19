# EARTH UNKNOWN — Prototype 0.1

Atmospheric 3D browser driving exploration prototype.

## Run locally
Serve this folder over HTTP (ES modules do not reliably run from file://):
`python -m http.server 8000`
Then open http://localhost:8000

## Deploy with GitHub Pages
1. Create a new public repository named `earth-unknown`.
2. Upload `index.html` to the repository root.
3. Open Settings → Pages.
4. Choose Deploy from a branch → `main` → `/ (root)` → Save.
5. Visit `https://YOUR-USERNAME.github.io/earth-unknown/`.

## Controls
WASD / arrow keys: drive · Space: brake · C: camera · R: reset · Esc: pause.
Mobile devices have touch controls.

## Prototype scope
One Iceland-inspired procedural region, three vehicle presets, first/third-person views, and three discoverable monoliths. Three.js is loaded from jsDelivr; an internet connection is required. This prototype has no backend and needs no paid hosting.
