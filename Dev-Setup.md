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
| Bot runs | `godot_console --headless --path . -s res://tools/sim/bots.gd -- --seeds=20 --out=captures/bots.jsonl` (`--policy=kite/random` plays one policy only) |
| Balance summary | `godot_console --headless --path . -s res://tools/sim/balance.gd -- captures/bots.jsonl` (exit 1 if a [[Design]] "broken" line is crossed) |
| The gym (player and training dummies) | `godot --path . res://game/world/gym.tscn` |
| Slow checks that play the game | `pwsh -NoProfile -File tools/play-check.ps1` (add `-Captures` for frames, `-UpdateBaseline` after an intended speed change) |

The test command exits with 0 when every test passes.

## Debug arguments

Put them after `--`, for example `godot --path . -- --seed=7 --god --wave=5`.

| Argument | Effect |
|---|---|
| `--seed=N` | fixed random seed, so a run repeats exactly |
| `--god` | the player takes no damage |
| `--wave=N` | start the clock at wave N |
| `--level=N` | start at level N |
| `--spawn=<enemy>:<count>` | spawn extra enemies off screen at the start, e.g. `--spawn=slime:300` |
| `--show-states` | a label with the current state above every actor |
| `--bot=idle\|circle\|kite\|wall_hug` | play without input; the bot also picks upgrades at random |
| `--perf-out=<path>` | write timings and run stats as JSON on quit |

## Play checks

`tools/play-check.ps1` runs at phase gates, not before every commit. It plays the real game headless at a fixed 60 fps:

| Step | What fails it |
|---|---|
| smoke | any `ERROR` line in 60 s with the circle bot, or the run stopping early |
| onboarding | an idle player dying in the first 20 s |
| stress | 300 slimes, played three times with the best time kept, because identical runs vary by up to 40% on a desktop: a frame over 16.6 ms, enemy logic over 2 ms, or either more than 20% slower than `test/perf_baseline.json` |
| bots | 12 seeds of the kite bot with random picks and with first picks, 3 each of circle, wall-hug and idle, run in parallel. Fails on a script error or when `balance.gd` finds a broken line |

The whole script takes a few minutes, most of it the bot runs. Godot sometimes needs a second try at `--import` after many files change; a crash there once is not a project error.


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
