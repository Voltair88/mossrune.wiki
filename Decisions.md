Short records of decisions that are expensive to reverse. Newest last. Each says what was decided, what else was considered, and why.

## 1. Engine: Godot 4.7 with GDScript

2026-11-05. **Considered:** Rust with macroquad, Rust with Bevy.

Godot can run headless, run a script with `-s`, and write frames to disk with `--write-movie`, so every feature can be checked from the command line, including how it looks. Macroquad has no headless rendering. Bevy breaks its API every few months. GDScript keeps iteration fast; a hot path can move to Rust through gdext if profiling ever shows a need.

## 2. Checks: GDQuest formatter plus Godot's own warnings

2026-11-05. **Considered:** gdtoolkit, gdstyle.

The GDQuest GDScript-formatter is one binary from winget, formats and lints, and handles 4.7 syntax. Dead code is caught by Godot itself: unused variables, parameters and signals, unreachable code and untyped declarations are raised to errors in `project.godot`. gdtoolkit has had no commit since October 2025 and needs Python. gdstyle is the fallback if the GDQuest linter turns out too thin. No tool finds a public function nothing calls; review covers that. See [[Dev Setup|Dev-Setup]].

## 3. Event bus: one `Events` autoload holding only signals

2026-11-05. **Considered:** direct references between nodes, a service locator, signals on each node.

Gameplay, UI and (later) audio talk through `Events` signals, so the UI never reaches into gameplay and gameplay never knows the UI exists. The autoload holds no state and no functions, which keeps it from turning into a god object. Run state lives in the `Run` class instead.

## 4. Waves: one file per wave, linear ramp, lulls as gaps

2026-11-05. **Considered:** a single formula for the whole run (base rate plus growth per minute), a director that reacts to the player.

Each `WaveData` file has a start, a duration, a start and peak spawn rate and an enemy mix. The gap before the next wave is the lull. One file per wave keeps content as data (add a wave by adding a file) and lets each wave be tuned on its own. The expected spawn count is the exact integral of the ramp, so the paper simulation and the spawner agree. A reacting director stays on the list for after the slice, if bot data shows flat or spiky waves.

## 5. Anti-kiting: spawns biased toward the player's heading

2026-11-05. **Considered:** a slow "leash" enemy that keeps following the player.

Spawning ahead of where the player is running stops a big circle from leaving the crowd behind, without adding an enemy type the player has to learn. The circle and wall-hug bots in phase 4 test whether it is enough.
