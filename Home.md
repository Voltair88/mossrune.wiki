Mossrune is a small 2D top-down arcade game with RPG elements, set in overgrown ruins. You survive waves of enemies, collect XP, level up and pick upgrades. It's built with Godot 4.7.2 and GDScript.

## Pages

- [[Dev Setup|Dev-Setup]]: installing Godot, and the commands for running, testing and building art
- [[Art Style|Art-Style]]: palette, sprite size, outline and animation rules
- [[Architecture]]: folder layout, how the code is split, and where content lives
- [[Adding Content|Adding-Content]]: adding a new enemy, upgrade or wave
- [[Tools and Addons|Tools-and-Addons]]: tools in use, and community addons set aside with the reason to adopt each later
- [[Design]]: the game spec: mechanics, numbers, pacing, requirements and their tests
- [[Decisions]]: short records of decisions that are hard to reverse

## Status

| Phase | What | State |
|---|---|---|
| 1 | Toolchain, project skeleton, repo, wiki | done |
| 1b | Checks: format, lint, warnings as errors, pre-commit hook | done |
| 1c | Design page and paper simulation | waiting for review |
| 2 | Art pipeline (sprites generated from text grids) | done |
| 3 | Core loop: movement, combat, waves, HUD | in progress: HUD layout to pick |
| 4 | RPG layer: XP, levels, upgrades, saves | planned |
| 5 | Final verification | planned |
