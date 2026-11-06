Enemies, upgrades, waves and arenas are `.tres` Resource files in `data/`. Adding one means adding a file, not writing code.

`EnemyData`, `WaveData`, `ArenaData` and `UpgradeData` exist.

## A new enemy

1. Draw its sprite as a text grid in `tools/art/sprites/<name>.txt` and rebuild the art (see [[Art Style|Art-Style]]). It needs a move animation, and may have a windup and an attack pose.
2. Add `data/enemies/<name>.tres`. The file name must match `id`:

```
[gd_resource type="Resource" script_class="EnemyData" format=3]

[ext_resource type="Script" path="res://game/enemies/enemy_data.gd" id="1_enemy"]

[resource]
script = ExtResource("1_enemy")
id = &"slime"
sheet = "slime"
anim_move = &"move"
anim_windup = &"windup"
anim_attack = &"lunge"
speed_tiles = 2.5
hp = 15
contact_damage = 5
xp = 1
radius_px = 6.0
pattern = "lunge"
attack_range_tiles = 2.0
windup_sec = 0.3
attack_sec = 0.25
recover_sec = 0.5
lunge_tiles = 1.5
```

3. Add its id to `enemy_ids` in a wave in `data/waves/`.

`pattern` picks the behaviour: `lunge` (windup, then a hop of `lunge_tiles`), `slam` (windup, then damage in `slam_radius_tiles`), `weave` (no attack, a sine path toward the player using `weave_tiles` and `weave_hz`) or `none` (stands still, like the gym's training dummy). Every field and its default is in `game/enemies/enemy_data.gd`. `radius_px` can be at most 8 (`Battle.MAX_ENEMY_RADIUS`); `test/test_world_rules.gd` checks that, and that the sprite files exist.

Try it in the gym: `godot --path . res://game/world/gym.tscn -- --spawn=<name>:5`.

## A new arena

`data/arenas/<name>.tres` from `ArenaData`: `size_tiles` (the outer wall ring included), `blocks` (solid rectangles in tiles), `block_props` (the prop sprite drawn on each block, such as `props_pillar`) and `player_start_tile`. Collision, spawning and the tile map all read this one file.

## A new upgrade

1. Draw a 16×16 icon as `icons_<name>` in `tools/art/sprites/` and rebuild the art.
2. Add `data/upgrades/<name>.tres`:

```
[gd_resource type="Resource" script_class="UpgradeData" format=3]

[ext_resource type="Script" path="res://game/progression/upgrade_data.gd" id="1"]
[ext_resource type="Texture2D" path="res://assets/sprites/icons_edge.png" id="2"]

[resource]
script = ExtResource("1")
id = &"edge"
title = "EDGE"
text = "+20% DAMAGE"
icon = ExtResource("2")
stat = &"damage"
per_stack = 0.2
percent = true
cap = 5
raises_damage = true
heal = 0
```

`stat` is a `PlayerStats` property. `per_stack` is a share of the base value when `percent` is true, otherwise a flat amount. Stats are rebuilt from the base on every pick, so stacks add up exactly and the order doesn't matter. `raises_damage` counts for the pity rule, `weight` (default 1) changes how often it is offered, and `heal` heals on pick. `filler = true` marks the one upgrade that only fills empty slots (Mend). Title and text are upper case, because the pixel font has no lower case.

The level-up screen picks from every file in `data/upgrades/`, so nothing else needs registering. `test/test_upgrades.gd` checks the new file (icon, glyphs, stat name, cap and weight) and caps it together with every other upgrade.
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
