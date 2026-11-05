What the project uses, and what was looked at and set aside. The rule for adopting something: it has to help build the game from the command line (code, art, tests, checks). Editor conveniences and overlays don't count. When the game grows, check the "Later" table before writing a system an addon already solves.

Researched 2026-11-05. Stars and activity are from that day.

## In use

| Tool | What for |
|---|---|
| [GUT](https://github.com/bitwes/Gut) 9.7.1 | Unit and scene tests, including input simulation with `InputSender`. Vendored in `addons/gut`. |
| [GDQuest GDScript-formatter](https://github.com/GDQuest/GDScript-formatter) | Formatting and style lint. A single Rust binary, installed with winget. Used by `tools/check.ps1` for the format and lint steps (version 0.27.0). |
| Godot's GDScript warnings, raised to errors | Unused variables, parameters, signals and private members, plus unreachable code. Nothing to install. |

## Later, if the game grows

| Tool | What it does | Adopt when |
|---|---|---|
| [godot-ci](https://github.com/abarichello/godot-ci) (1.1k stars) | Docker image with Godot for GitHub Actions, plus export templates | CI is added, or builds are published to itch.io or GitHub Pages |
| [LimboAI](https://github.com/limbonaut/limboai) (3.1k) | Behaviour trees and state machines, as a C++ GDExtension | Enemies need more than "walk toward the player": bosses, phases, ranged attackers that keep distance |
| [Beehave](https://github.com/bitbrain/beehave) (3.3k) | Behaviour trees in plain GDScript | Same trigger as LimboAI. It's lighter, but slower with many agents |
| [Phantom Camera](https://github.com/ramokz/phantom-camera) (3.6k) | Camera follow, framing, transitions and shake | Several cameras, cutscenes or zones with different framing |
| [G.U.I.D.E](https://github.com/godotneers/G.U.I.D.E) (433) | Input remapping, gamepad support and on-screen input prompts | Players should be able to rebind keys or play with a gamepad |
| [Dialogue Manager](https://github.com/nathanhoad/godot_dialogue_manager) (4k) | Branching dialogue written in a text format | NPCs, story or a hub town |
| [gdstyle](https://github.com/atelico/gdstyle) (77) | Rust linter and formatter with 57 rules, including member ordering | The GDQuest linter turns out too thin, or fails on new syntax |
| [gdUnit4](https://github.com/godot-gdunit-labs/gdUnit4) (1.3k) | Alternative test framework with mocking and scene runners | GUT stops supporting a new Godot version |
| [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp) (6.5k) | Lets an AI client drive a running editor | Something can only be done in the editor and not headless. So far nothing needs it |
| [Edit Resources as Table](https://github.com/don-tnowe/godot-resources-as-sheets-plugin) (1k) | Edits many `.tres` files as one spreadsheet | A person starts balancing enemy and upgrade numbers by hand |

## Rejected

| Tool | Why |
|---|---|
| [gdtoolkit](https://github.com/Scony/godot-gdscript-toolkit) | No commit since 2025-10-09, so support for Godot 4.6 and 4.7 syntax is uncertain. Needs Python |
| [Godot Doctor](https://github.com/codevogel/godot_doctor) | Its headless mode depends on a `--quit-after` timing hack. A GUT test that loads every `data/*.tres` does the same check |
| [Godot Debug Menu](https://github.com/godot-extended-libraries/godot-debug-menu) | An FPS overlay only helps someone watching the screen. The headless smoke run reads `Performance` monitors instead |
| [Aseprite Wizard](https://github.com/viniciusgerevini/godot-aseprite-wizard) | Art is generated from text grids, not drawn in Aseprite |
| Paid MCP bridges (GDAI MCP, Godot MCP Pro) | Closed source, and nothing in this project needs the editor |
