## Folders

The code is grouped by feature, not by file type, so everything about enemies sits together.

| Folder | Holds |
|---|---|
| `game/main.gd`, `game/main.tscn` | the run: waves, the clock, victory and game over |
| `game/events/` | the `Events` autoload, signals only |
| `game/core/` | plain helpers: `StateMachine`, `SpatialGrid`, `Run`, `DebugArgs`, `PerfProbe` |
| `game/player/` | `PlayerBrain` (rules), `PlayerView` (drawing), `PlayerStats`, `InputBuffer` |
| `game/enemies/` | `EnemyBrain`, `EnemyView`, `EnemyData`, waves, `WaveSpawner`, `SpawnPicker` |
| `game/combat/` | `Battle`, `Health`, `Swing`, `FeelTuning`, the hit-flash shader, the spark pool |
| `game/progression/` | the XP curve (levels and upgrades come in phase 4) |
| `game/ui/` | the HUD and the end-of-run panel |
| `game/world/` | `ArenaData`, `ArenaView`, `BattleView`, the camera, the gym |
| `data/enemies/`, `data/waves/`, `data/arenas/` | content as `.tres` Resource files |
| `data/tuning/` | tuning values: XP curve, player stats, game feel |
| `assets/sprites/` | generated PNGs |
| `tools/art/` | the art generator and sprite source grids |
| `tools/sim/` | the paper simulation of a run (see [[Design]]) |
| `tools/check.ps1`, `tools/check_scripts.gd`, `tools/hooks/` | the checks run before every commit (see [[Dev-Setup]]) |
| `tools/play-check.ps1` | the slow checks that play the game, run at phase gates |
| `test/` | GUT tests, and `perf_baseline.json` for the stress run |
| `addons/gut/` | vendored test framework |

## How a frame runs

```
Main._physics_process      clock, wave spawns, win and loss
  BattleView._physics_process
    reads input (InputMap actions, or a bot)
    Battle.step(delta, move)
      SpatialGrid rebuilt from enemy positions
      PlayerBrain.tick         state machine, swing start, aim assist
      EnemyBrain.tick (each)   chase, telegraph, attack, knockback
      swing hits, contact damage, dead enemies removed
    hit-stop: if anything was hit, the actors freeze for 40 or 80 ms
PlayerView / EnemyView._process   copy position, pick animation, flash, blink
Hud                               listens to Events only
```

## Principles

- **Rules are plain classes, nodes only draw.** `Battle`, `PlayerBrain` and `EnemyBrain` are `RefCounted` classes with no scene. GUT runs whole fights through them without a scene tree. `PlayerView` and `EnemyView` read a brain each frame and never change it.
- **Content is data.** Enemy stats, waves, the arena, player stats and game feel are custom `Resource` classes saved as `.tres` files in `data/`. Adding an enemy needs a file, not code. See [[Adding Content|Adding-Content]].
- **State lives in state machines.** Player: idle, move, attack, hurt, dead. Enemy: spawn, chase, windup, attack, recover, knockback, dead. Run: playing, game over, victory. Each `StateMachine` has a transition table; a transition not in the table does nothing.
- **One autoload, signals only.** `Events` carries `enemy_hit`, `enemy_killed`, `player_hit`, `player_died`, `wave_started`, `time_changed` and `run_ended`. Gameplay emits; the HUD, camera shake and spark pool listen. The UI never writes game state, and gameplay never references the UI (`test/test_scenes.gd` checks both). `game/events/` skips GDScript warnings, because the unused-signal warning is per class; `test/test_events.gd` checks instead that every signal is emitted somewhere in `game/`.
- **One source of truth for walls.** `ArenaData` lists the arena size and its solid blocks. Collision (`resolve`), spawn checks (`is_free`) and the tile map all read it. There are no physics bodies: circles are pushed out of rectangles in plain code.
- **No allocations per frame.** The spatial grid reuses its arrays, a swing remembers hits by a swing counter instead of a set, sparks come from a fixed pool, and the hit flash is one shared material.

## Performance

`tools/play-check.ps1` spawns 300 slimes on a god-mode player for 10 s and compares the timings with `test/perf_baseline.json`. More than 20% slower fails. On the dev machine (2026-11-06): enemy logic 1.5 ms per frame against a 2 ms budget, the whole step 1.9 ms, a frame 4.9 ms against 16.6 ms. Separation from neighbours is refreshed for half the enemies each frame, alternating, to stay inside the budget.

## Godot 4 only

Use Godot 4 names and syntax: `CharacterBody2D`, `TileMapLayer`, `AnimatedSprite2D`, `@export`, `@onready`, `await`, and `signal.connect(callable)`. The Godot 3 versions of these (`KinematicBody2D`, `TileMap`, `export var`, `yield` and so on) must not appear.
