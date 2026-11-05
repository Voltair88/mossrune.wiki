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
| Run all checks | `pwsh -NoProfile -File tools/check.ps1` |
| Run the tests only | `godot_console --headless -s addons/gut/gut_cmdln.gd --path . -gdir=res://test -ginclude_subdirs -gexit` |
| Build the art | `godot_console --headless --path . -s res://tools/art/build.gd`, then the import command |
| Contact sheet for review | `godot_console --headless --path . -s res://tools/art/contact_sheet.gd` (writes `captures/`) |
| Capture frames | `godot_console --path . --write-movie captures/frame.png --fixed-fps 30 --quit-after 90` |
| Paper simulation | `godot_console --headless --path . -s res://tools/sim/progression.gd` |

The test command exits with 0 when every test passes.


## Checks

One command runs every fast check, in this order, and stops at the first failure:

```
pwsh -NoProfile -File tools/check.ps1
```

| Step | What fails it |
|---|---|
| format | a script that `gdscript-formatter` would change. Fix with `gdscript-formatter game test tools data` |
| lint | a `gdscript-formatter lint` rule, such as comparing a value with itself or an `else` after `return` |
| import | Godot failing to import the project. This also refreshes the `class_name` cache, which a fresh clone needs before the scripts parse |
| parse | a parse error, or one of the warnings raised to errors in `project.godot`: unused variable, constant, parameter, signal or private member, unreachable code or pattern, shadowed variable, untyped declaration. `tools/check_scripts.gd` loads every script outside `addons/` in one Godot process |
| anti-patterns | a Godot 3 name or API (the list is in `tools/check.ps1`) |
| magic numbers | a number other than 0, 1 or 2 in `game/` that isn't on a `const` line, or an `@export` line in a Resource script |
| tests | a failing GUT test |

The whole run takes a few seconds. It needs the formatter:

```
winget install GDQuest.GDScript.Formatter
```

Turn on the pre-commit hook once per clone, so the checks run before every commit:

```
git config core.hooksPath tools/hooks
```

No tool finds a public function that nothing calls. Look for those when reviewing.

## Tests

Tests use [GUT](https://github.com/bitwes/Gut) 9.7.1, vendored in `addons/gut`. Test files go in `test/` and are named `test_*.gd`. Game rules (damage, XP curve, wave schedule) are kept in plain classes so they can be tested without running a scene.

## Git

- Commit the `*.uid` files Godot creates next to scripts and resources. If you move a script, move its `.uid` with it.
- `.godot/` is a cache and is ignored.
- Line endings are LF (`.gitattributes`).
