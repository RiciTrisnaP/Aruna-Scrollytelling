# Inside Aruna: scrollytelling page

A scroll-driven 3D walkthrough of the Aruna v1.4 (Bluetooth) concept model for pitching:
introduction, deconstruction, internal structure, design decisions, reconstruction.

- `index.html`: the page (three.js 0.160 from jsDelivr; no build step).
- `aruna-glb.txt`: the model, `cad/v1.4_bluetooth/hpv_compact.glb` as base64 text. The page decodes it
  (the artifact host does not serve `.glb`). Regenerate after a model change:

  ```bash
  base64 -w 0 cad/v1.4_bluetooth/hpv_compact.glb > web/inside-aruna/aruna-glb.txt
  ```
- `hero.jpg`: shown if WebGL or the model fails to load.

Serve the folder with any static server (`python3 -m http.server`) and open `index.html`.
Published copy: https://claude.ai/artifact/VZAFLdsj4j149KeTpo25Gc
