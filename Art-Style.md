## Rules

- Sprites are 16x16 pixels, seen from a top-down 3/4 view.
- Only the 16 colours of the [Sweetie 16](https://lospec.com/palette-list/sweetie-16) palette by GrafxKid. Nothing else, not even shades in between.
- Characters get a 1px dark outline. Tiles and effects don't need one.
- Animations: 2 frames for idle, 4 for walking.

## Display

The game renders at 640x360 and scales up by whole numbers only (stretch mode `viewport`, aspect `keep`, scale mode `integer`). Textures use nearest filtering, so pixels stay sharp. The window opens at 1280x720, which is exactly 2x.

## How art is made

The PNGs in `assets/` are generated and never edited by hand. Each sprite is a text grid in `tools/art/sprites/*.txt`, one character per pixel, where each character stands for one palette colour. A headless Godot script, `tools/art/build.gd`, turns the grids into PNG strips. To change a sprite, edit its text file and rebuild (see [[Dev Setup|Dev-Setup]]).

The pipeline is built in phase 2, and this page will get the character-to-colour table and the file format then.
