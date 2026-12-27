# PageScribe 0.12.2

Current documentation for `main` at `1203c27`. This update explains existing behavior; it does not change plugin code, release assets or version numbers.

Version 0.12.2 improves marketplace discovery and version tracking. It includes 0.12.1's gesture-dispatch fix, keeping native bookmark actions reachable while the floating handwriting toolbar is visible.

- Use the floating pen launcher to open the drawing controls. The normal mode is **Pen writes · Finger selects**, so finger selection remains available for native highlights and dictionary lookup.
- Pen and Marker have separate saved colors and widths. Notes can be exported through the notebook/export tools described in the README.
- Dictionary Audio is optional and installed separately; its shortcut appears only when that plugin is loaded.
- When combined with DogEarBooks, use PageScribe 0.12.1 or later.

The runtime folder and plugin identity remain **fingerink.koplugin / fingerink**. Update that existing folder rather than installing another handwriting copy. Preserve settings, book sidecars and exported notes. This is the continuation of handwriting development from the older FingerInk fork.

See [README](README.md) for setup and the existing changelog, where available, for historical changes. Original author credits and licenses remain applicable.
