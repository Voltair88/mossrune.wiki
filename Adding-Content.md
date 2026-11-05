Enemies, upgrades and waves are `.tres` Resource files in `data/`. The plan is that adding one means adding a file, not writing code.

The Resource classes don't exist yet. `EnemyData` and `WaveData` come in phase 3 and `UpgradeData` in phase 4. This page will get the exact fields and an example of each once they do. The intended workflow is:

## A new enemy

1. Draw its sprite as a text grid in `tools/art/sprites/` and rebuild the art (see [[Art Style|Art-Style]]).
2. Create `data/enemies/<name>.tres` from the `EnemyData` class and fill in its stats and sprite.
3. Add it to a wave in `data/waves/`.

## A new upgrade

1. Create `data/upgrades/<name>.tres` from the `UpgradeData` class.
2. Set the stat it changes and by how much.

The level-up screen picks from every file in `data/upgrades/`, so nothing else needs registering.
