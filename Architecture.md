## Folders

The code is grouped by feature, not by file type, so everything about enemies sits together.

| Folder | Holds |
|---|---|
| `game/player/` | the player scene and its scripts |
| `game/enemies/` | enemy scenes and behaviour |
| `game/combat/` | attacks, hitboxes, damage |
| `game/progression/` | XP, levels, upgrades |
| `game/ui/` | HUD, level-up screen, game over |
| `game/world/` | the arena, tiles, camera |
| `data/enemies/`, `data/upgrades/`, `data/waves/` | content as `.tres` Resource files |
| `data/tuning/` | tuning values as `.tres` files, such as the XP curve |
| `assets/sprites/` | generated PNGs |
| `tools/art/` | the art generator and sprite source grids |
| `tools/sim/` | the paper simulation of a run (see [[Design]]) |
| `tools/check.ps1`, `tools/check_scripts.gd`, `tools/hooks/` | the checks run before every commit (see [[Dev-Setup]]) |
| `test/` | GUT tests |
| `addons/gut/` | vendored test framework |

`game/main.tscn` is the main scene. For now it's empty, and most folders are still empty too.

## Principles

- **Content is data.** Enemy stats, upgrades and wave schedules are custom `Resource` classes saved as `.tres` files in `data/`. Adding an enemy or an upgrade shouldn't need new code. See [[Adding Content|Adding-Content]].
- **Rules are plain classes.** Damage, the XP curve, the wave schedule and spawn positions live in classes that don't depend on the scene tree, so GUT can test them directly.
- **One autoload.** A `Game` autoload is planned for phase 3. It will hold the run state and the shared signals (`player_died`, `enemy_killed`). Nodes talk to each other through it instead of through hard paths.

## Godot 4 only

Use Godot 4 names and syntax: `CharacterBody2D`, `TileMapLayer`, `AnimatedSprite2D`, `@export`, `@onready`, `await`, and `signal.connect(callable)`. The Godot 3 versions of these (`KinematicBody2D`, `TileMap`, `export var`, `yield` and so on) must not appear.
