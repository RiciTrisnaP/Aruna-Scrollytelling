# Inside Aruna: scrollytelling page

A scroll-driven 3D walkthrough of the Aruna v1.4 concept model for pitching:
introduction, deconstruction, internal structure, design decisions, reconstruction.

The switches at the top right pick the version (Bluetooth or NFC), the language (EN or ID) and the
theme (light or dark; by default it follows the system). The choices are remembered in the browser.
`index.html?v=nfc` opens the NFC version directly.

- `index.html`: the page (three.js 0.160 from jsDelivr; no build step).
- `aruna-glb.txt` and `aruna-glb-nfc.txt`: the models, `cad/v1.4_bluetooth/hpv_compact.glb` and
  `cad/v1.4_nfc/hpv_compact.glb` as base64 text. The page decodes them (the artifact host does not serve
  `.glb`), and loads the NFC model only when that version is picked. Regenerate after a model change:

  ```bash
  base64 -w 0 cad/v1.4_bluetooth/hpv_compact.glb > web/inside-aruna/aruna-glb.txt
  ```

  ```bash
  base64 -w 0 cad/v1.4_nfc/hpv_compact.glb > web/inside-aruna/aruna-glb-nfc.txt
  ```
- `hero.jpg`: shown if WebGL or the model fails to load.

Serve the folder with any static server (`python3 -m http.server`) and open `index.html`.
Published copy: https://claude.ai/artifact/VZAFLdsj4j149KeTpo25Gc
