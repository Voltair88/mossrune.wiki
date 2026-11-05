## Rules

- Sprites are 16x16 pixels, seen from a top-down 3/4 view, facing right. The game flips them for left.
- Only the 16 colours of the [Sweetie 16](https://lospec.com/palette-list/sweetie-16) palette by GrafxKid. Nothing else, not even shades in between.
- Actors and pickups get a 1px dark outline, added by the build. Tiles, props and effects don't.
- Animations: 2 frames for idle, 4 for walking.
- Effects live in their own `fx_*` sheets, never inside a body sheet.

## Colours

Each colour is written in the grids as its palette index in hex. `.` is transparent.

| Key | Hex | Role |
|---|---|---|
| `0` | `1a1c2c` | outline (added by the build), deep cracks |
| `1` | `5d275d` | dark purple: boots, slime underside |
| `2` | `b13e53` | **accent, enemy:** red |
| `3` | `ef7d57` | **accent, enemy:** orange |
| `4` | `ffcd75` | **accent, player and pickups:** yellow |
| `5` | `a7f070` | **accent, healing highlight** |
| `6` | `38b764` | **accent, healing:** green |
| `7` | `257179` | teal: moss |
| `8` | `29366f` | dark blue: floor seams |
| `9` | `3b5dc9` | blue: unused so far |
| `a` | `41a6f6` | light blue: XP shading |
| `b` | `73eff7` | **accent, XP:** cyan |
| `c` | `f4f4f4` | **accent, hit flash only:** white |
| `d` | `94b0c2` | light grey: armour, stone highlights |
| `e` | `566c86` | grey: stone |
| `f` | `333c57` | dark grey: floor |

Accent colours never appear in tiles or props. The full colour roles are on the [[Design]] page.

Light green (`5`) is only a highlight for healing, because on its own it looks the same as the player's yellow under deuteranopia. The art test checks that the four signal accents (enemy red, player yellow, healing green, XP cyan) stay apart under protanopia, deuteranopia and tritanopia.

## Display

The game renders at 640x360 and scales up by whole numbers only (stretch mode `viewport`, aspect `keep`, scale mode `integer`). Textures use nearest filtering, so pixels stay sharp. The window opens at 1280x720, which is exactly 2x.

## How art is made

The PNGs in `assets/` are generated and never edited by hand.

Each sheet is a text grid in `tools/art/sprites/<file>.txt`:

```
# comment
! kind actor          one of: actor, item, tile, prop, fx
@ idle                starts a sheet; optional size, e.g. "@ pillar 16x32"
................      16 rows of 16 keys = one frame
....4444444.....
...
                      a blank line ends the frame; the next one follows
```

The sheet is saved as `assets/sprites/<file>_<anim>.png` with its frames side by side, so `player.txt` with `@ walk` gives `player_walk.png`. Actors and items need a 1px empty margin, because the build draws the outline there.

Other generated art:
- `fx_swing.png`: the swing arc, drawn by code in `tools/art/build.gd` (3 frames, 32x32).
- `assets/fonts/pixel.png`: a 5x7 pixel font from `tools/art/font.txt`, characters 32 to 95 (uppercase only), imported as a font through `pixel.png.import`.
- `game/combat/hit_flash.gdshader`: the shared hit flash. Set `flash` from 0 to 1 on the sprite's material.

To change art, edit the text file, then:

```
godot_console --headless --path . -s res://tools/art/build.gd
godot_console --headless --path . --import
godot_console --headless --path . -s res://tools/art/contact_sheet.gd
```

The last one writes `captures/contact.png` and `captures/contact_grey.png`: every sheet on the floor tile, in colour and in greyscale. A bad grid makes the build exit 1 with the file and line.

## What the art test checks

`test/test_art.gd`, run by `tools/check.ps1`:
- every PNG matches its grid (so a forgotten rebuild fails) and every pixel is a palette colour;
- no accent colour in tiles or props;
- the frame edge of actors and items holds only outline;
- the feet row is the same in every frame of an actor, across all its animations;
- actors and pickups reach 3:1 contrast against the floor, props sit between 1.2:1 and the weakest actor, and the floor's own luminance spread stays under 0.1;
- the signal accents stay apart under the three colour-blindness simulations;
- the font imports with its glyphs and the hit-flash shader loads.
