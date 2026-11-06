The game spec. Code is tested against this page, so a change to a rule or a number goes in the [changelog](#changelog) at the bottom.

How to read it:
- **MUST**, **SHOULD** and **MAY** mean what they do in an RFC. Every MUST has a GIVEN/WHEN/THEN scenario and the GUT test that proves it. Tests marked (phase 3) or (phase 4) don't exist yet; the phase that adds the feature adds the test.
- A number marked `[PLACEHOLDER]` is a first guess with its reason. It stays marked until a bot run or a capture confirms it.
- Every mechanic uses the same template: purpose, fantasy, input, output, success, failure, edge cases, tuning levers, dependencies.

Fun hypothesis, to be tested first in the gym (phase 3): **cutting through a crowd that closes in, and getting stronger fast enough to keep doing it, feels good.**

# Part 1: design and player experience

## Fantasy and setting

You are a lone warden holding a shrine in an overgrown ruin while the wilds take it back. The lore lives in the art (moss over carved stone, roots through the floor, the shrine's glow) plus one line on the game-over screen. No text walls.

## Pillars

1. **Readable chaos.** Hundreds of enemies, but you can always see what is about to hit you.
2. **Every hit feels good.** Hit-stop, flash and knockback on every kill.
3. **Choices change the run.** Upgrades change how you play, not only a number.
4. **Short and replayable.** One run is 10 minutes, restart is one key.

## Never

- Pay or grind gates.
- Text walls or tutorials with paragraphs.
- Information shown by colour alone.
- Damage you can't avoid (every attack is telegraphed or follows contact).
- Randomness the player can't read or counter.
- More than one screen of UI at once.

## Loops

- **Micro (under a second):** input, buffered up to 0.12 s, then swing, then hit-stop and flash on contact, then recovery. Enemies telegraph before they lunge.
- **Core (about 30 s):** survive the wave, kill, walk into the danger to collect gems, level up, pick an upgrade.
- **Macro (across runs):** best time and best level, and the player's own skill. Meta-progression (a shop, unlocks) is out of scope.

## Verbs

Move and attack. Dash is the first verb after the slice; the player state machine leaves room for it.

## Friction, win and loss

- Enemy density rises over the waves (see [Pacing](#pacing)).
- Gems drop where enemies die, so collecting means stepping into the crowd.
- HP is the only resource. Healing comes from a rare heart drop and the Regrowth upgrade.
- **Win:** survive to 10:00. **Loss:** HP reaches 0.
- **Anti-exploit:** enemies spawn on a ring just outside the camera, never inside walls, and biased toward the player's heading, so running in a big circle doesn't leave the crowd behind. The circle and wall-hug bots in phase 4 test this.

## Mechanics

### Movement
- **Purpose:** positioning is the main skill. **Fantasy:** light on your feet in a closing crowd.
- **Input:** move action (keyboard or left stick), 8 directions on keyboard, analog on stick.
- **Output:** the player moves at 5 tiles/s `[PLACEHOLDER: fast enough to outpace slimes at 2.5, slower than bats at 4, so bats must be fought]`. Half speed while attacking.
- **Success:** you reach the gap you aimed for. **Failure:** you get pinned.
- **Edge cases:** diagonal input is normalised (no faster diagonals); walls slide, they don't stop.
- **Tuning levers:** move speed, attack slow factor. **Dependencies:** InputMap, PlayerStats.

### Attack (swing)
- **Purpose:** the only way to kill. **Fantasy:** a wide blade sweep through a crowd.
- **Input:** attack action. Pressed during recovery, it is buffered for 0.12 s `[PLACEHOLDER: common buffer window in action games]`.
- **Output:** a 120° arc, reach 1.5 tiles `[PLACEHOLDER: hits a slime one step away, not across the room]`, 10 damage `[PLACEHOLDER: two hits per slime]`, 0.5 s cooldown `[PLACEHOLDER]`. Aim follows movement, with a 30° assist toward the nearest enemy `[PLACEHOLDER]`.
- **Success:** several enemies hit per swing. **Failure:** whiff while surrounded.
- **Edge cases:** an enemy hit once per swing, even if it overlaps the arc on several frames. Hurt interrupts an attack.
- **Tuning levers:** damage, cooldown, reach, arc, assist angle, buffer window. **Dependencies:** Hitbox, Hurtbox, Health, FeelTuning.

### Taking damage
- **Purpose:** the cost of a mistake. **Fantasy:** a hit hurts, then you get a moment to escape.
- **Input:** contact with an enemy hitbox. **Output:** HP loss, 80 ms hit-stop, screenshake, knockback, then 0.8 s invulnerability shown by blinking `[PLACEHOLDER: with 5 damage per slime hit, caps damage at 6.25 HP/s, see Onboarding]`.
- **Health:** the player starts with 100 HP `[PLACEHOLDER: 20 slime hits, enough to learn from mistakes in the first minutes]`.
- **Success (for the player):** escape during invulnerability. **Failure:** HP 0, game over.
- **Edge cases:** two hits on the same frame count once. Damage during the LevelUp pause is impossible because the game is paused.
- **Tuning levers:** invulnerability time, knockback strength. **Dependencies:** Health, Events.player_hit.

### XP and levels
- **Purpose:** turns kills into choices. **Fantasy:** growing stronger as the ruin fills.
- **Input:** walking within pickup radius 1.5 tiles `[PLACEHOLDER]` of a gem. **Output:** XP. When XP reaches `xp_to_next(level)` the game pauses and offers 3 upgrades.
- **Curve:** `xp_to_next(level) = floor(base + growth * (level - 1) ^ exponent)` with base 12, growth 1.5, exponent 1.3 (`data/tuning/xp_curve.tres`), tuned by the [paper simulation](#paper-simulation).
- **Edge cases:** several levels from one big pickup are offered one after another. More than 150 gems on the ground: the oldest merge into one gem holding their total.
- **Tuning levers:** curve parameters, gem XP per enemy, pickup radius, merge threshold. **Dependencies:** Run, Events.xp_collected, Events.level_up.

### Upgrades
- **Purpose:** choices that change the run. **Fantasy:** a build that is yours.
- **Input:** choose 1 of 3 on the level-up screen. **Output:** the upgrade's effect, applied through `Events.upgrade_chosen`.
- **Pool for the slice** (all values `[PLACEHOLDER]`):

| Upgrade | Effect per stack | Cap | Damage offer |
|---|---|---|---|
| Edge | +20% damage | 5 | yes |
| Tempo | -12% attack cooldown | 5 | yes |
| Sweep | +30° arc | 3 | yes |
| Reach | +15% reach | 4 | no |
| Swiftness | +10% move speed | 4 | no |
| Vigor | +20 max HP, heal 20 | 5 | no |
| Magnet | +40% pickup radius | 3 | no |
| Regrowth | +0.5 HP/s | 3 | no |

  Caps total 32, more than the 22 picks the simulation expects in a run, so the pool never runs dry before 10:00.
- **Offer rules:** 3 distinct upgrades, none capped. Weighted by a per-upgrade weight (all 1 for now). **Pity rule:** if no damage offer appeared in the last 3 offers, the next offer includes one.
- **Edge cases:** fewer than 3 uncapped upgrades left: offer what is left, plus Mend (heal 30 HP, never counted as a pick) to fill the slots. With everything capped, Mend is the only choice.
- **Interaction matrix:** every pair stacks additively except Edge with Tempo, which multiply (damage per second). Sweep with Reach widens and lengthens the same arc. No pair cancels another. `test_upgrades.gd::test_every_pair_of_capped_upgrades_gives_a_working_player` caps every pair, and then everything, and checks the player still swings. Tempo can push the cooldown below the 0.25 s attack pose, so the pose ends by the cooldown.
- **Dependencies:** UpgradeData files in `data/upgrades/`, PlayerStats, Run.

### Enemies

| Enemy | Speed (tiles/s) | HP | Contact damage | XP | Pattern | Appears from |
|---|---|---|---|---|---|---|
| Slime | 2.5 | 15 | 5 | 1 | Chases; at 2 tiles it squashes for 0.3 s (telegraph) and hops 1.5 tiles | wave 1 |
| Bat | 4 | 8 | 6 | 1 | Weaves in a sine path toward the player; one hit kills it | wave 3 |
| Mossback | 1.5 | 80 | 20 | 5 | Walks straight in; at 1.5 tiles it rears up for 0.5 s and slams a 1-tile circle | wave 5 |

All `[PLACEHOLDER: slimes die in two hits at base damage, bats in one, a mossback takes eight, so it is worth an Edge pick]`.

- **Behaviour rules:** a reaction delay of 0.2 to 0.4 s before an enemy changes target `[PLACEHOLDER]`. One readable pattern per type. The timing of a pattern varies, the pattern doesn't. Enemies keep apart (separation steering) so they don't stack into one sprite.
- **AI budget:** at most 2 ms per frame for all enemy logic with 300 enemies alive.

## Game feel

All values live in `data/tuning/feel.tres` (phase 3), all `[PLACEHOLDER]` until captures confirm them.

| Effect | Value |
|---|---|
| Hit-stop on enemy hit | 40 ms |
| Hit-stop on player hit | 80 ms |
| Screenshake | damped, only on player hit and mossback kill |
| Knockback | enemies 0.5 tiles, player 1 tile |
| Hit flash | white, 1 frame at 30 fps; a new flash starts at most every 0.34 s on the whole screen, and every enemy one swing hits flashes together |
| Invulnerability after a hit | 0.8 s, blinking 3 times a second |
| Input buffer | 0.12 s |
| Aim assist | 30° cone |

## Metrics

1 tile = 16 px. Arena 64 × 40 tiles with stone pillars and the shrine in the centre. The 640 × 360 view shows 40 × 22.5 tiles, so the arena is about 1.6 screens wide and 1.8 high: enough room to move, small enough that the crowd finds you.

## Pacing

Each minute is one wave: a 48 s build-up from a low to a peak spawn rate, then a 12 s lull. The last wave runs to 10:00 with no lull. Waves are files in `data/waves/`; the rules below are checked by `test/test_wave_data.gd`.

| Wave | Start | Spawns/s (start to peak) | Mix (slime : bat : mossback) |
|---|---|---|---|
| 1 | 0:00 | 0.4 to 0.8 | 1 : 0 : 0 |
| 2 | 1:00 | 0.9 to 1.4 | 1 : 0 : 0 |
| 3 | 2:00 | 1.2 to 1.8 | 3 : 1 : 0 |
| 4 | 3:00 | 1.5 to 2.2 | 3 : 1 : 0 |
| 5 | 4:00 | 1.8 to 2.6 | 3 : 2 : 0.3 |
| 6 | 5:00 | 1.9 to 2.8 | 3 : 2 : 0.3 |
| 7 | 6:00 | 2.2 to 3.2 | 3 : 2 : 0.4 |
| 8 | 7:00 | 2.5 to 3.6 | 3 : 2 : 0.4 |
| 9 | 8:00 | 2.8 to 4.0 | 3 : 2 : 0.5 |
| 10 | 9:00 | 3.0 to 4.5, for 60 s | 3 : 2 : 0.5 |

## Onboarding without text

- Controls respond within 5 seconds of the run starting (no intro screen).
- A player who does nothing can't die in the first 20 seconds: the first slime reaches the centre at about 6 s, and at 5 damage per hit with 0.8 s of invulnerability, 100 HP lasts at least 16 s of contact. The idle bot checks this, and also that idling still dies before 2 minutes.
- The first level-up comes at about 30 to 45 s, so the upgrade screen is learned early.
- Game over shows time, level and best records, and one key restarts.

## Economy

- **Faucet:** XP gems from kills, plus a green heart drop (heals 20) with 2% chance per kill `[PLACEHOLDER]`.
- **Sink:** none besides the XP curve itself. HP is spent by taking hits.
- **Failure modes watched by the bots:** one upgrade dominating, the pool running dry, levels coming too slowly in the second half.

## Accessibility

- Settings: screenshake off, reduced flashes.
- No full-screen flashes. At most 3 flashes per second on screen at once: `test_battle.gd::test_hit_flashes_stay_at_three_a_second_with_capped_tempo` swings as fast as capped Tempo allows (5 a second) into a ring of dummies. The invulnerability blink is 3 a second and the low-HP bar blinks twice a second.
- Every menu works with keyboard only and with gamepad only, with a visible focus highlight and no focus traps.
- Escape backs out of any menu. Pause works at any time.
- No information by colour alone (see [two channels](#two-channels)).

## What "broken" means

Defined before any balance test. A bot run (phase 4) that shows any of these is a bug:
1. The random-pick bot's median survival is under 3 minutes or over 9 minutes.
2. One upgrade dominates: among kite runs with at least 6 picks, the runs that took it twice or more in their first 6 picks survive more than 1.5 times longer (median) than the rest, with at least 5 runs on each side.
3. The idle bot survives past 2 minutes.
4. Any death happens in the first 20 seconds.

`tools/sim/balance.gd` checks all four after the bot runs in `tools/play-check.ps1`.

# Part 2: art direction and readability

## Colour roles

All colours come from Sweetie 16 (see [[Art Style|Art-Style]]).

| Share | Role | Colours |
|---|---|---|
| 60% | base: floor and walls | dark blues and greys |
| 30% | secondary: ruins and props | teal moss and mid greys |
| 10% | accents, gameplay only | red and orange: enemies and telegraphs; cyan: XP; green: healing; yellow: player and pickups; white: hit flashes only |

Accent colours never appear in tiles or props. The art test in phase 2 checks this.

## Value hierarchy

Actors have the strongest contrast against the floor, props sit in the middle, and the floor has the lowest contrast. Checked on a greyscale contact sheet.

## Two channels

Every signal differs in shape or motion as well as colour: XP is a diamond and a heart is a heart; each enemy has its own silhouette; a telegraph is a pose plus a flash; low HP shows on the bar and as a blink on the player.

# Part 3: technical architecture

- **`Events` autoload** with signals only: `enemy_hit`, `enemy_killed`, `player_hit`, `player_died`, `wave_started`, `time_changed`, `run_ended`. Phase 4 adds `xp_collected`, `level_up` and `upgrade_chosen`. No state, no functions.
- **`Run`**, a plain class owned by the main scene: timer, level, XP, chosen upgrades, RNG seed.
- **`StateMachine`**, a plain class with a transition table.
  - Player: Idle, Move, Attack, Hurt, Dead.
  - Enemy: Spawn, Chase, Windup, Attack, Recover, Knockback, Dead. Attack is the lunge or the slam; Recover is the pause after it, the opening to hit back.
  - Game flow: Playing, LevelUp, GameOver, Victory.
- **Rules without scenes:** `Battle` runs the fight (`PlayerBrain`, every `EnemyBrain`, `Health`, the swing, contact damage, knockback, the arena walls) with no nodes or physics bodies. Views only draw. `Drops` comes with gems in phase 4. See [[Architecture]].
- **UI** only reads, through `Events`. The level-up screen emits `upgrade_chosen` and nothing else.
- **Data schemas:** `XpCurve`, `WaveData`, `EnemyData`, `PlayerStats`, `FeelTuning` and `ArenaData` exist. `DropTable` and `UpgradeData` come in phase 4.
- **Pools:** hit sparks (phase 3), gems (phase 4). Damage numbers are optional (R13).

# Part 4: production and risk

- **Gym:** a greybox scene with the player and a training dummy, built first in phase 3, to test the fun hypothesis before the arena.
- **Risks:**
  - Enemy count against frame time. Mitigation: the 300-slime stress run with a 16.6 ms budget.
  - Enemies stacking into one blob. Mitigation: separation steering, tested over 500 seeds.
  - A level-up during hit-stop. Mitigation: hit-stop ends before the LevelUp state starts; adversarial test.
  - Save corruption. Mitigation: atomic write, version key, recovery test.
- **Vertical slice checklist:** 10-minute run, 3 enemy types, 8 upgrades, win and loss screens, 60 fps with 300 enemies.
- **Audio** is excluded from the slice (earlier decision). Hooks exist through `Events`.

# Requirements

| ID | Requirement | Test |
|---|---|---|
| R1 | The XP cost of a level MUST never be lower than the level before. | `test_xp_curve.gd::test_tuned_curve_never_gets_cheaper` |
| R2 | Waves MUST cover 0:00 to 10:00 with 10 to 15 s lulls between them. | `test_wave_data.gd::test_waves_fit_the_run_with_lulls_between` |
| R3 | Each wave's peak MUST be at least the previous wave's peak. | `test_wave_data.gd::test_each_wave_peaks_at_least_as_high_as_the_last` |
| R4 | The tuned data MUST meet every pacing target. | `test_progression_targets.gd::test_tuned_data_meets_pacing_targets` |
| R5 | A level-up MUST offer 3 distinct uncapped upgrades when 3 exist. | `test_upgrades.gd::test_offers_are_distinct_and_uncapped_over_500_seeds` |
| R6 | After 3 offers without a damage upgrade, the next offer MUST include one. | `test_upgrades.gd::test_no_more_than_three_offers_in_a_row_without_damage` |
| R7 | Two hits on the player in one frame MUST deal damage once. | `test_core_rules.gd::test_two_hits_in_one_frame_count_once`, `test_battle.gd::test_contact_hurts_once_then_invulnerability` |
| R8 | Enemies MUST spawn outside the camera and never inside a wall. | `test_world_rules.gd::test_spawns_are_off_screen_and_never_in_a_wall`, 500 seeds |
| R9 | The game MUST hold 60 fps with 300 enemies alive. | stress run in `tools/play-check.ps1` |
| R10 | Every menu MUST be usable with keyboard only and gamepad only. | `test_menus.gd` (level-up screen and pause menu, keyboard then gamepad) |
| R11 | A save MUST survive a crash mid-write. | `test_save.gd::test_a_half_written_temp_file_leaves_the_save_intact` |
| R12 | Attack input in recovery SHOULD be buffered for 0.12 s. | `test_core_rules.gd::test_input_buffer_keeps_a_press_for_its_window`, `test_battle.gd::test_buffered_attack_fires_when_the_cooldown_ends` |
| R13 | Damage numbers MAY be shown. | none needed |

Scenarios for each MUST:

- **R1.** GIVEN `data/tuning/xp_curve.tres`, WHEN `xp_to_next` is asked for levels 1 to 60, THEN no value is lower than the one before.
- **R2.** GIVEN the files in `data/waves/`, WHEN they are sorted by start, THEN the first starts at 0, the last ends at 600 s, and each gap is 10 to 15 s.
- **R3.** GIVEN the sorted waves, WHEN each is compared to the one before, THEN its peak rate is not lower.
- **R4.** GIVEN the tuned curve and waves, WHEN the paper simulation runs 10 minutes, THEN the first level-up is at 30 to 45 s, the level at 5:00 is 12 to 16, the level at 10:00 is 22 to 28, no two level-ups are more than 45 s apart, and no minute spawns more than 300 enemies.
- **R5.** GIVEN a pool with at least 3 uncapped upgrades, WHEN an offer is made, THEN it holds 3 different upgrades, none capped. Property test over 500 seeds.
- **R6.** GIVEN 3 offers in a row with no damage upgrade, WHEN the next offer is made, THEN it includes Edge, Tempo or Sweep.
- **R7.** GIVEN a player at full HP with no invulnerability, WHEN two enemies touch the player on the same frame, THEN HP drops by one hit's damage and invulnerability starts.
- **R8.** GIVEN any seed and any player position, including the arena corners, WHEN an enemy spawns, THEN its position is outside the camera rect and not inside a wall or pillar.
- **R9.** GIVEN 300 slimes alive, WHEN the game runs for 10 s at fixed fps, THEN the average frame time is under 16.6 ms and enemy logic under 2 ms.
- **R10.** GIVEN the pause, level-up and game-over menus, WHEN they are driven with only keyboard events, then only gamepad events, THEN every option can be reached and chosen, and focus is always visible.
- **R11.** GIVEN a save file, WHEN a write is interrupted after the temp file is written but before the rename, THEN the old save still loads.

Unverifiable, needs refinement: none so far.

# Paper simulation

`tools/sim/progression.gd` runs a run without a scene: spawns from the waves, an assumed share killed and collected, XP into the curve. Its assumptions, all `[PLACEHOLDER]` until the phase 4 bots replace them: 85% of spawns killed, 90% of gems collected, a 3 s walk-in before a kill, XP per kill as in the enemy table.

```
godot_console --headless --path . -s res://tools/sim/progression.gd
```

Result with the current data:

| Minute | Spawns | Kills | XP | Level at end |
|---|---|---|---|---|
| 1 | 29 | 24 | 22 | 2 |
| 2 | 55 | 47 | 42 | 5 |
| 3 | 72 | 61 | 55 | 7 |
| 4 | 89 | 75 | 68 | 9 |
| 5 | 106 | 90 | 99 | 12 |
| 6 | 113 | 96 | 106 | 14 |
| 7 | 130 | 110 | 129 | 16 |
| 8 | 146 | 124 | 145 | 18 |
| 9 | 163 | 139 | 170 | 21 |
| 10 | 225 | 180 | 221 | 23 |

First level-up at 0:33, then one every 19 to 37 s. Level 23 at 10:00, so a full run offers 22 upgrades.

# Out of scope

- **Meta-progression (shop, unlocks between runs).** It changes the game's shape; the slice has to be fun without it first.
- **Bosses and more arenas.** Each needs its own design pass; one arena proves the loop.
- **Sound and music.** Excluded from the slice by decision; `Events` leaves the hooks.
- **Dash.** The first verb after the slice, so movement can be judged on its own first.
- **Story and dialogue.** The setting is told by the art.
- **Online features.** Single-player only.

# Changelog

- 2026-11-05: ADDED the whole page, version 1. All numbers `[PLACEHOLDER]` except the XP curve and the waves, which the paper simulation tuned.
- 2026-11-05: MODIFIED colour roles. Healing is mid green (`6`), moss is teal (`7`), enemies use red and orange. Previously: healing was light green and moss was green; the art test found light green and the player's yellow look the same under deuteranopia, and Sweetie 16 has no brown.
- 2026-11-06: MODIFIED enemy states. Previously: Spawn, Chase, Windup, Lunge, Knockback, Dead. Now Lunge is called Attack (it is also the mossback's slam), and a Recover state follows it so an enemy doesn't attack again at once.
- 2026-11-06: MODIFIED Events. ADDED `enemy_hit` (hit-stop and sparks) and `time_changed` (the HUD clock). The phase 4 signals (`xp_collected`, `level_up`, `upgrade_chosen`) are added in phase 4, not declared early.
- 2026-11-06: MODIFIED architecture. Previously: Hurtbox and Hitbox components. Now the fight runs in plain classes with a spatial grid and no physics bodies, so it can be tested without scenes and stays inside the AI budget.
- 2026-11-06: ADDED values: aim assist cone 30 degrees in total (15 each side), enemy spawn fade 0.25 s, player hurt pose 0.2 s, swing live for the first 0.1 s of the 0.25 s attack pose. All `[PLACEHOLDER]`, in `data/tuning/`.
- 2026-11-06: ADDED the HUD layout. One dark strip along the bottom: clock on the left, HP bar in the middle, level on the right, so the top of the screen stays clear. Picked from three captured layouts (corners, bottom strip, side column).
- 2026-11-06: MODIFIED the second "broken" line. Previously: one upgrade in more than 60% of winning runs. A long run stacks nearly everything, so counting all picks only measured run length; now only the first 6 picks count, compared against the other kite runs.
- 2026-11-06: ADDED Mend, the filler choice (heal 30 HP) when fewer than 3 upgrades are left. It is not counted as a pick and has no cap.
- 2026-11-06: MODIFIED the attack pose. It now ends at the cooldown when Tempo makes the cooldown shorter than the pose.
- 2026-11-06: MODIFIED saves. Previously: a `version` key with migrations, written only at run end. There is only version 1, so a file with another version, or one that won't parse, loads as defaults instead of migrating. The file is also written when a setting changes in the pause menu. Runs with a bot or a debug switch don't set records.
- 2026-11-06: ADDED the level-up layout: three cards in a row (icon, name, effect), left and right to move, presses ignored for 0.4 s after it opens. Picked from three captured layouts (cards in a row, a list, one card at a time).
- 2026-11-06: ADDED bot data from 12 seeds: the kite bot with random picks survives 438 s (median), wins 4 of 12 and reaches level 14; with first picks it wins 10 of 12. The idle bot dies at about 30 s, past the 20 s limit. No broken line is crossed.
- 2026-11-06: ADDED the flash gap. Capped Tempo swings 5 times a second, so hit flashes broke the 3 a second rule. A new flash now starts at most every 0.34 s across the screen; a hit inside the gap still shows hit-stop, knockback and the hurt pose.
- 2026-11-06: MODIFIED the invulnerability blink. Previously 8 times a second, now 3, for the same rule.
- 2026-11-06: MODIFIED the end panel. The best line is hidden when there is no record yet (bot and debug runs).
