# Code Map — High Level
This file briefly maps the main game subsystems to the canonical scripts & docs. Use this as a first stop for onboarding contributors.

## Project-wide Globals (autoloads)
- `project.godot` autoloads — see `project_godot.md`
  - `GDM` — `res://Scripts/GDM.gd` (game data & current state)
    - `Documentation/gdm.md` — fields, setup, test mocks, & usage patterns
  - `EventBus` — `res://Scripts/EventBus.gd` (signal bus)
  - `CombatManager` — `res://Scripts/Combat/CombatManager.gd` (combat command queue)

## Core Gameplay Systems
- Grid & Normal Mode (Match-3)
  - Read: `res://Scripts/Grid.gd`, `res://Scripts/GridUtils.gd`
  - Doc: `Documentation/grid_deep_dive.md`, `Documentation/grid_optimizations.md`
  - Key: swap/match/ collapse/ refilling, bombs, sinkers

- Abilities & Combat
  - Read: `res://Abilities/Ability.gd`, `res://Scripts/Combat/CombatManager.gd`, `res://Scripts/Combat/EffectResource.gd`
  - Doc: `Documentation/abilities.md`, `Documentation/combat.md`, `Documentation/effects.md` and `Documentation/combat_commands.md`
  - Key: EffectResource queuing, damage calculations, VFX via `CombatVisualEffectsManager` and logs via `CombatLogBus`/`CombatLogManager`
    - `Documentation/effect_resource.md` — deep-dive on EffectResource, templating, & multi-tile VFX canonical targets

- Level Generation & Vs Mode
  - Read: `res://Scripts/vs_mode_level_select/LevelGenerator.gd`, `res://Scripts/vs_mode_level_select/LevelNode.gd`, `res://Scripts/vs_mode_level_select/Block.gd`
  - Doc: `Documentation/level_generation.md`, `Documentation/vs_mode.md`

- AI & Monsters
  - Read: `res://MonsterAI/MonsterAI.gd`, `res://MonsterAI/*Selector.gd`
  - Doc: `Documentation/ai.md`, `Documentation/monsters.md`

## UI & Layout
- Layout & Input
  - `res://Solitaire/LayoutManager.gd` — layout metrics and binding (portrait/landscape)
  - `res://Scripts/ScreenRotator.gd` — rotates scenes/resolutions

- UIs
  - `res://Scenes/` — top-level screens, look here for main menu, settings, and overlays
  - `CombinedStatsAbilitiesScreen` — combining complex UI widgets, look for `combined_stats_abilities_screen.gd` for interactions

## Items & Economy
- LootManager: `res://LootManager/LootManager.gd` — drop tables and vendor logic
- Equipment: `res://Equipment/EquipmentGeneratorV2.gd` — generator & factory
- Transmogrify: `res://Transmogrify/transmogrify.gd` — equipment fusion and dice flow

## Networking & Backend
- `res://NetworkNode/` — client helpers (NetworkUtils)
- `Server/` — simple FastAPI server for PvP testing (see `Documentation/backend.md`) 

## Tools & Testing
- `res://Tools/` — add sandbox tools & harnesses for performance tests