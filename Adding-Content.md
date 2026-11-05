Enemies, upgrades and waves are `.tres` Resource files in `data/`. The plan is that adding one means adding a file, not writing code.

`WaveData` exists. `EnemyData` comes in phase 3 and `UpgradeData` in phase 4. This page will get the exact fields and an example of each once they do. The intended workflow is:

## A new enemy

1. Draw its sprite as a text grid in `tools/art/sprites/` and rebuild the art (see [[Art Style|Art-Style]]).
2. Create `data/enemies/<name>.tres` from the `EnemyData` class and fill in its stats and sprite.
3. Add its id to `enemy_ids` in a wave in `data/waves/`.

## A new upgrade

1. Create `data/upgrades/<name>.tres` from the `UpgradeData` class.
2. Set the stat it changes and by how much.

The level-up screen picks from every file in `data/upgrades/`, so nothing else needs registering.
## A new wave

`WaveData` exists (`game/enemies/wave_data.gd`). Add `data/waves/wave_NN.tres`:

```
[gd_resource type="Resource" script_class="WaveData" format=3]

[ext_resource type="Script" path="res://game/enemies/wave_data.gd" id="1_wave"]

[resource]
script = ExtResource("1_wave")
start_sec = 540.0
duration_sec = 60.0
spawns_per_sec_start = 3.0
spawns_per_sec_end = 4.5
enemy_ids = Array[StringName]([&"slime", &"bat", &"mossback"])
enemy_weights = PackedFloat32Array(3.0, 2.0, 0.5)
```

The rate ramps linearly from start to end over the wave. The gap to the next wave is the lull, and `test/test_wave_data.gd` requires it to be 10 to 15 s. Then run the paper simulation (`godot_console --headless --path . -s res://tools/sim/progression.gd`) and check the pacing targets on the [[Design]] page still hold; the check script fails if they don't.
