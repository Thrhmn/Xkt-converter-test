# IFC to XKT Converter

Separate static web page: converts an `.ifc` file to `.xkt` entirely in the browser (no upload, no backend). Open the XKT in the 3D Model Viewer.

Uses xeokit-convert 1.3.2 (parser + XKT writer) and web-ifc 0.0.70 (WASM) from jsDelivr. Texture support is intentionally stubbed out (`js/stub.js`); IFC conversion does not need it.

## Run locally
`python -m http.server 8081` in this folder, open http://localhost:8081

## Deploy
Put the folder in its own GitHub repo (e.g. `IFC-to-XKT`) and enable Pages from the branch root. Keep `css/` and `js/` next to `index.html`.

## Notes
- Runs on the main thread; big files can freeze the tab for minutes and may exhaust memory. Use a desktop/laptop.
- "Exclude types" defaults to IfcSpace (room volumes). Clear it to keep everything.
- Not tested with real files yet.
- If it fails on a very large IFC, use the command-line tool: `npm i -g @xeokit/xeokit-convert` then `convert2xkt -s in.ifc -o out.xkt`.
