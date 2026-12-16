# Strata

Layer-based procedural texture lab (WebGL1, no dependencies). Live: https://snicker02.github.io/Strata/

Each layer is a generator (noise, ridged, cellular, warped flow, stripes, rings and more) that is shaped, colored by its own gradient (or an Iris gradient) and blended onto the layers below. Textures tile seamlessly, and the same stack exports as color, height, normal, roughness and ambient-occlusion maps.

Version 2.0.2

## Controls

Desktop uses the shared snicker02 controls (snicker-kit, loaded from the site root): the section list on the left opens **Layers**, **Layer** and **Texture** as floating palettes over the texture. Drag any value left or right to change it (Shift fine, Ctrl coarse), click to type, double-click to reset. Palettes fade while you drag so you can see the texture. Phones keep the docked preview with tabs under it.

The top bar has Presets (built-in looks, and save / load of your own as .json), Export (width × height with square presets up to 4096, single map or the full set of five maps), Undo / Redo, Random, Reset, Shelf, theme and Help.

## Changelog

- 2.0.2: Survives GPU context loss: the program and gradient texture are rebuilt and the texture redrawn when the browser restores the context (common on phones after switching apps).
- 2.0.1: Export panel has width × height and square size presets (512 to 4096, or any size you type).
- 2.0.0: Desktop now uses snicker-kit, the shared snicker02 controls. Floating palettes in place of the fixed side columns, compact drag fields, Undo / Redo for the whole document, Presets and Export in the standard top bar. Old .json saves still load.
- 1.x: Layer stack, gradients and Iris, map exports, shelf, themes, phone tabs.

## License

MIT (Copyright (c) 2026 Brad Stefanov (snicker02))
