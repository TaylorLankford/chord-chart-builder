# tools

Source and build files for Chord Chart Builder. See the main [README](../README.md#for-developers) for how to build and how sync is set up.

- `source.html`: the app source.
- `build.sh`: `tools/build.sh tools/source.html <outdir>` builds `index.html` and `sw.js`.
- `sw.template.js`: service worker template used by the build.
- `manifest.webmanifest`, `icon.svg`, `icons.js`: install manifest and icon generation.
- `firestore.rules`: Firestore security rules.
