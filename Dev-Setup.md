## Install

Godot 4.7.2 standard build (not .NET), installed with winget:

```
winget install -e --id GodotEngine.GodotEngine
```

Winget puts two aliases on PATH: `godot` (the normal editor) and `godot_console` (the console build). Use `godot_console` from a terminal or a script, because it prints to stdout and returns a real exit code. The executable itself ends up in `%LOCALAPPDATA%\Microsoft\WinGet\Packages\GodotEngine.GodotEngine_Microsoft.Winget.Source_8wekyb3d8bbwe\`.

Check it with `godot_console --version`, which should print `4.7.2.stable.official`.

## Commands

Run these from the repo root.

| Task | Command |
|---|---|
| Play | `godot --path .` (or open the folder in the editor and press F5) |
| Import assets, rebuild the `.godot/` cache | `godot_console --headless --path . --import` |
| Run the tests | `godot_console --headless -s addons/gut/gut_cmdln.gd --path . -gdir=res://test -ginclude_subdirs -gexit` |
| Build the art | `godot_console --headless --path . -s res://tools/art/build.gd`, then the import command |
| Capture frames | `godot_console --path . --write-movie captures/frame.png --fixed-fps 30 --quit-after 90` |

The test command exits with 0 when every test passes. The art build doesn't exist until phase 2.

## Tests

Tests use [GUT](https://github.com/bitwes/Gut) 9.7.1, vendored in `addons/gut`. Test files go in `test/` and are named `test_*.gd`. Game rules (damage, XP curve, wave schedule) are kept in plain classes so they can be tested without running a scene.

## Git

- Commit the `*.uid` files Godot creates next to scripts and resources. If you move a script, move its `.uid` with it.
- `.godot/` is a cache and is ignored.
- Line endings are LF (`.gitattributes`).
