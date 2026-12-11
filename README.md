# Inside Aruna: scrollytelling page

A scroll-driven 3D walkthrough of the Aruna v1.5 concept model (first-void urine sample) for pitching:
introduction, deconstruction, internal structure, design decisions, reconstruction.

The switches at the top right pick the version (Bluetooth or NFC), the language (EN or ID) and the
theme (light or dark; by default it follows the system). The choices are remembered in the browser.
`index.html?v=nfc` opens the NFC version directly.

- `index.html`: the page (three.js 0.160 from jsDelivr; no build step).
- `aruna.glb` and `aruna-nfc.glb`: the models (`cad/v1.5_bluetooth/hpv_compact.glb` and
  `cad/v1.5_nfc/hpv_compact.glb`), Draco-compressed; the page decodes them with three.js' DRACOLoader
  (decoder from jsDelivr) and loads the NFC model only when that version is picked.
- `aruna-glb.txt` and `aruna-glb-nfc.txt`: the same files as base64 text, for the claude.ai artifact host,
  which does not serve `.glb`. The page uses them only when the `.glb` can't be fetched.

  Regenerate all four after a model change:

  ```bash
  cp cad/v1.5_bluetooth/hpv_compact.glb web/inside-aruna/aruna.glb
  ```

  ```bash
  cp cad/v1.5_nfc/hpv_compact.glb web/inside-aruna/aruna-nfc.glb
  ```

  ```bash
  base64 -w 0 cad/v1.5_bluetooth/hpv_compact.glb > web/inside-aruna/aruna-glb.txt
  ```

  ```bash
  base64 -w 0 cad/v1.5_nfc/hpv_compact.glb > web/inside-aruna/aruna-glb-nfc.txt
  ```
- `aruna-kit.glb` and `aruna-kit-glb.txt`: the retail kit (box, lid, tray, vial, urine collector in its bag, kit card, leaflet)
  in the device model's coordinates, the same for both versions. The page opens on the closed kit: scrolling
  lifts the lid and lays the leaflet and card out, then the box sinks away while the vial travels into the
  port. Rebuilt by `blender -b -P cad/v1.5_kit/kit_box.py -- --no-render --web`.
- `hero.jpg`: shown if WebGL or the model fails to load.

**Artifact copy (claude.ai):** the artifact host cannot fetch the Draco decoder from jsDelivr, so the
Draco-compressed models fail there (the page falls back to `hero.jpg`). The artifact gets the same three
models exported WITHOUT Draco (about 5 MB each as GLB) as its `aruna-glb.txt`, `aruna-glb-nfc.txt` and
`aruna-kit-glb.txt`; the page needs no decoder for those. Re-export per model with Blender:
`bpy.ops.import_scene.gltf(filepath=src)` then
`bpy.ops.export_scene.gltf(filepath=dst, export_format="GLB", export_extras=True, export_draco_mesh_compression_enable=False)`,
then `base64 -w 0` each. The files here (for Vercel) stay Draco-compressed.

Serve the folder with any static server (`python3 -m http.server`) and open `index.html`.
Published copy: https://claude.ai/artifact/VZAFLdsj4j149KeTpo25Gc

The v1.4 (swab) version of this page is in git history: the commit before "Inside Aruna: v1.5, first-void urine"
(`git log -- web/inside-aruna`), so it can be restored with `git checkout <commit> -- web/inside-aruna`.
