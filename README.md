# MyDesignsAP

A browser-based parametric 3D CAD app for hobbyists and makers.

**Open the app:** https://goodnewsgotdinero.github.io/MyDesignsAP-app/

Everything runs in your browser. Designs are saved in your browser's own storage (IndexedDB) on your computer; there are no accounts and nothing is uploaded. Save `.mydesign` copies of anything important, because clearing the browser's site data deletes saved designs.

This repository only holds the built app that GitHub Pages serves.

## Third-party software

Solid modelling uses [Open CASCADE Technology](https://dev.opencascade.org/) compiled to WebAssembly through [opencascade.js](https://github.com/donalffons/opencascade.js), in the `replicad-opencascadejs` build (version 1.2.1) from the [replicad](https://github.com/sgenoud/replicad) project. It is licensed under the GNU Lesser General Public License 2.1; the full text is in [LICENSE-opencascade-LGPL-2.1.txt](LICENSE-opencascade-LGPL-2.1.txt).

The engine is the file `assets/replicad_single-*.wasm`. It is used unmodified and loaded as a separate file, so it can be replaced with another compatible build. Its source code is available from the projects linked above, and from the npm package `replicad-opencascadejs@1.2.1`.
