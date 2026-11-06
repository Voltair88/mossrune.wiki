## Folders

The code is grouped by feature, not by file type, so everything about enemies sits together.

| Folder | Holds |
|---|---|
| `game/main.gd`, `game/main.tscn` | the run's flow: playing, level-up, game over and victory |
| `game/events/` | the `Events` autoload, signals only |
| `game/core/` | plain helpers: `StateMachine`, `SpatialGrid`, `Run`, `Session` (clock, waves, XP and level-up offers), `SaveStore`, `GameSettings`, `DebugArgs`, `PerfProbe` |
| `game/player/` | `PlayerBrain` (rules), `PlayerView` (drawing), `PlayerStats`, `InputBuffer`, `Bot` (moves and picks for tests and bot runs) |
| `game/enemies/` | `EnemyBrain`, `EnemyView`, `EnemyData`, waves, `WaveSpawner`, `SpawnPicker` |
| `game/combat/` | `Battle`, `Health`, `Swing`, `FeelTuning`, the hit-flash shader, the spark pool |
| `game/progression/` | the XP curve, `UpgradeData`, `UpgradePool` (offers, pity, stacks), `GemField` (gems on the ground), `DropTable` |
| `game/ui/` | the HUD with the end-of-run panel, the level-up screen, the pause menu, `UiStyle` |
| `game/world/` | `ArenaData`, `ArenaView`, `BattleView`, `PickupView`, the camera, the gym |
| `data/enemies/`, `data/waves/`, `data/arenas/`, `data/upgrades/` | content as `.tres` Resource files |
| `data/tuning/` | tuning values: XP curve, player stats, game feel, drops |
| `assets/sprites/` | generated PNGs |
| `tools/art/` | the art generator and sprite source grids |
| `tools/sim/` | the paper simulation, the bot runs and the balance summary (see [[Design]]) |
| `tools/check.ps1`, `tools/check_scripts.gd`, `tools/hooks/` | the checks run before every commit (see [[Dev-Setup]]) |
| `tools/play-check.ps1` | the slow checks that play the game, run at phase gates |
| `test/` | GUT tests, and `perf_baseline.json` for the stress run |
| `addons/gut/` | vendored test framework |

## How a frame runs

```
Main._physics_process      run flow; nothing below runs while the level-up screen is open
  Session.tick             clock, wave spawns, XP into levels
  a level pending?         LevelUp state, BattleView disabled, Events.level_up(offer)
  BattleView._physics_process
    reads input (InputMap actions, or a bot)
    Battle.step(delta, move)
      SpatialGrid rebuilt from enemy positions
      PlayerBrain.tick         state machine, swing start, aim assist
      EnemyBrain.tick (each)   chase, telegraph, attack, knockback
      swing hits, contact damage, dead enemies removed
      GemField.collect         gems pulled and taken, hearts
    hit-stop: if anything was hit, the actors freeze for 40 or 80 ms
PlayerView / EnemyView._process   copy position, pick animation, flash, blink
Hud                               listens to Events only
```

## Principles

- **Rules are plain classes, nodes only draw.** `Battle`, `PlayerBrain` and `EnemyBrain` are `RefCounted` classes with no scene. GUT runs whole fights through them without a scene tree. `PlayerView` and `EnemyView` read a brain each frame and never change it.
- **Content is data.** Enemy stats, waves, the arena, player stats and game feel are custom `Resource` classes saved as `.tres` files in `data/`. Adding an enemy needs a file, not code. See [[Adding Content|Adding-Content]].
- **State lives in state machines.** Player: idle, move, attack, hurt, dead. Enemy: spawn, chase, windup, attack, recover, knockback, dead. Run: playing, level-up, game over, victory. Each `StateMachine` has a transition table; a transition not in the table does nothing.
- **One autoload, signals only.** `Events` carries `enemy_hit`, `enemy_killed`, `player_hit`, `player_healed`, `player_died`, `wave_started`, `time_changed`, `xp_collected`, `level_up`, `upgrade_chosen`, `run_ended`, `settings_changed` and `restart_requested`. Gameplay emits; the HUD, camera shake and spark pool listen. The level-up screen and the pause menu emit only `upgrade_chosen`, `settings_changed` and `restart_requested`, and `Main` decides what happens. The UI never writes game state, and gameplay never references the UI (`test/test_scenes.gd` checks both). `game/events/` skips GDScript warnings, because the unused-signal warning is per class; `test/test_events.gd` checks instead that every signal is emitted somewhere in `game/`.
- **One source of truth for walls.** `ArenaData` lists the arena size and its solid blocks. Collision (`resolve`), spawn checks (`is_free`) and the tile map all read it. There are no physics bodies: circles are pushed out of rectangles in plain code.
- **Saves are written whole.** `SaveStore` writes `user://save.cfg` to a temp file and renames it over the old one, at run end and when a setting changes. A file it can't read loads as defaults.
- **No allocations per frame.** The spatial grid reuses its arrays, a swing remembers hits by a swing counter instead of a set, sparks come from a fixed pool, and the hit flash is one shared material.

## Performance

`tools/play-check.ps1` spawns 300 slimes on a god-mode player for 10 s and compares the timings with `test/perf_baseline.json`. More than 20% slower fails. On the dev machine (2026-11-06): enemy logic 1.5 ms per frame against a 2 ms budget, the whole step 1.9 ms, a frame 4.9 ms against 16.6 ms. The stress timing is the best of three runs, since identical runs vary by up to 40%. Separation from neighbours is refreshed for half the enemies each frame, alternating, to stay inside the budget.

## Godot 4 only

Use Godot 4 names and syntax: `CharacterBody2D`, `TileMapLayer`, `AnimatedSprite2D`, `@export`, `@onready`, `await`, and `signal.connect(callable)`. The Godot 3 versions of these (`KinematicBody2D`, `TileMap`, `export var`, `yield` and so on) must not appear.
