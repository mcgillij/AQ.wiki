# Documentation Index

This documentation is a centralized developer onboarding and architecture guide for the ymbag repository.
It's intended to be concise yet broad enough to act as a sitemap for contributor onboarding and to provide LLMs with an indexable overview of the project.

Contents:
- Table of Contents (manual list below, update when adding new docs)
- Overview
- Quick start (how to open and run in Godot 4)
- Project structure and scenes
- Game mode overviews
- `Documentation/gdm.md` — GDM global data manager and test patterns

## Table of Contents (manual)

- Overview
- Quick start
- Project structure & Scenes
- Game mode overviews
- Managers: `Documentation/managers.md`
- Combat & effects: `Documentation/combat.md`, `Documentation/combat_commands.md`, `Documentation/combat_vfx.md`
- Event bus & events: `Documentation/eventbus_reference.md`, `Documentation/events.md`
- Items & equipment: `Documentation/items.md`, `Documentation/equipment.md`, `Documentation/loot_manager.md`
- LLM & indexing: `Documentation/llm-indexing.md`, `Documentation/formatting_guidelines.md`
### TOC

- [Abilities](abilities) — Abilities
- [AI (VS Mode)](ai) — AI (VS Mode)
- [Backend Server](backend) — Backend Server
- [Buffs](buffs) — Buffs
- [Characters](characters) — Characters
- [Code Map](codemap) — Code Map — Project Overview
- [Combat](combat) — Combat
- [Combat Commands](combat_commands) — Combat Commands & Queues
- [Combat VFX](combat_vfx) — Combat Visual Effects (VFX)
- [Consumables](consumables) — Consumables
- [Dice Rolls](dice_rolls) — Dice Rolls
- [EffectResource](effect_resource) — EffectResource
- [Effects](effects) — Effects
- [Environmental Effects](environment) — Environmental Effects
- [Equipment](equipment) — Equipment
- [EventBus Reference](eventbus_reference) — EventBus Reference
- [Events](events) — Events
- [Formatting Guidelines](formatting_guidelines) — Formatting Guidelines
- [GDM](gdm) — GDM — Global Data Manager
- [Grid Deep Dive](grid_deep_dive) — Grid Deep Dive
- [Grid Optimizations](grid_optimizations) — Grid optimizations (Normal Mode)
- [History](history) — History
- [Items](items) — Items
- [Level Generation](level_generation) — Level Generation
- [LLM Indexing](llm-indexing) — LLM Indexing & Doc Metadata
- [Loot Manager](loot_manager) — LootManager
- [Managers](managers) — Managers
- [Monsters](monsters) — Monsters
- [Normal Mode (Puzzle)](normal_mode) — Normal Mode (Puzzle)
- [Patterns & Best Practices](patterns) — Patterns & Godot 4 Best Practices
- [Adventure Patterns](patterns_adventure) — Adventure Mode Patterns
- [project.godot & Autoloads](project_godot) — project.godot & Autoloads
- [PvP](pvp) — Player vs Player
- [Quests](quests) — Quests
- [Shaders](shaders) — Shaders
- [SkillChecks](skillchecks) — SkillChecks
- [Skills](skills) — Skills
- [Solitaire](solitaire) — Solitaire — Hidden game
- [Stats](stats) — Stats
- [Steamworks](steamworks) — Steamworks
- [Transmogrify](transmogrify) — Transmogrify
- [Tutorial](tutorial) — Tutorial
- [Vs Mode (Adventure)](vs_mode) — Vs Mode (Adventure)
- [WorldMap](worldmap) — WorldMap

To update the Table of Contents automatically from the repo, you can run:

```bash
python3 tools/generate_docs_toc.py > docs_toc.txt
# Review and paste into Documentation/index.md
```

Sync docs to GitHub wiki
- If you maintain a wiki at `git@github.com:mcgillij/AQ.wiki.git`, use `tools/update_wiki.py` to push the docs there. It will convert `Documentation/index.md` to `Home.md`, rewrite `Documentation/X.md` links to wiki-style, and copy image assets.

Example:

```bash
python3 tools/update_wiki.py --repo git@github.com:mcgillij/AQ.wiki.git --strip-metadata True
```

Notes:
- If you prefer to keep `Title:` anchors, run with `--strip-metadata False`.
- Make sure your SSH key is configured to push to the wiki repo.


---

## Overview

This repo hosts multiple games and shared code. The core components are:

- Normal (puzzle): the main puzzle game; many gameplay mechanics and UI.
- Vs Mode (adventure): an adventure/level selection flow with shared game systems.
- Solitaire: an embedded hidden game with a separate `Solitaire` folder and reusable UI patterns.

There are shared systems across the repository: audio and sound manager, layout metrics and binding systems (for portrait/landscape), pooled UI objects (e.g., `CardDisplay`), and scripted scenes with clear MV* separation.

---

## Quick start

1. Install Godot 4.x (the project targets Godot 4). Recommended steps:

```bash
# Open Godot Editor and load workspace
godot4 /home/j/godot_stuff
```

2. The top-level `project.godot` is configured with `LayoutManager` references and the `Solitaire` layout; open scenes from the Godot editor to preview.

3. To run individual game scenes: open `res://Solitaire/Solitaire.tscn` for the Solitaire game, or use the `Play` button with the appropriate scene open for other games.

---

## Project structure & Scenes

- `res://Solitaire/` — all solitaire related scripts and scenes: `solitaire.gd` (main logic), `CardDisplay.gd` (pooled view nodes), `Card.gd`, `Deck.gd`, `Solitaire.tscn`, `SolitairePortrait.tscn`, `SolitaireLandscape.tscn`.
- vs_mode/level select: `LevelGenerator.gd`, `LevelEvents.gd`, `block.gd`, `LevelNode.gd`.
- `res://Scenes` & root-level scripts — shared scenes, UI widgets, effects, etc.

Each major feature is generally accompanied by:
- A scene (packed scene in `res://.../*.tscn`)
- A script that controls behavior (e.g., `* .gd`) and a matching scene binding (e.g., `LayoutBindings.gd`)

---

## Game mode overviews

### Normal (puzzle mode)
- Purpose: The primary puzzle-based gameplay experience.
- Files to look at: `res://Scenes/` (various puzzle states) for puzzle-specific logic.

### Vs Mode (adventure)
- Purpose: World map / level select + adventure style mechanics.
- Files to look at: `Scripts/vs_mode_level_select/` and `Level*` scripts. These host level generation, event handling, and block factories.
- Key patterns: LevelNode/LevelGenerator pattern, event-driven level flow (`LevelEvents.gd`), and `Block` as building-block class.

Documentation pages (Adventure mode):
- `Documentation/abilities.md`
- `Documentation/characters.md`
- `Documentation/monsters.md`
- `Documentation/events.md`
- `Documentation/effects.md`
- `Documentation/effect_resource.md` — deep-dive on EffectResource and combat logging contract
- `Documentation/buffs.md`
- `Documentation/stats.md`
- `Documentation/skills.md`
- `Documentation/consumables.md`
- `Documentation/dice_rolls.md`
- `Documentation/environment.md`
- `Documentation/history.md`
- `Documentation/equipment.md`
- `Documentation/items.md`
- `Documentation/loot_manager.md`
- `Documentation/managers.md` — Manager list & roles (new)
- `Documentation/backend.md`
- `Documentation/pvp.md`
- `Documentation/quests.md`
- `Documentation/level_generation.md`
- `Documentation/shaders.md`
- `Documentation/skillchecks.md`
- `Documentation/steamworks.md`
- `Documentation/transmogrify.md`
- `Documentation/tutorial.md`
- `Documentation/worldmap.md`
- `Documentation/patterns_adventure.md`
- `Documentation/combat.md` — Combat pipeline, commands, and effect resource contract
- `Documentation/combat_commands.md` — Command queue and DamageCommand details
- `Documentation/combat_vfx.md` — Combat Visual Effects Manager and `ability_visual_effect_requested`

### Solitaire (hidden game)
- Purpose: Hidden solitaire with full gameplay; uses card pooling and auto-complete features.
- Key files: `Solitaire/solitaire.gd` (main logic), `CardDisplay.tscn`, `CardDisplay.gd`, `Card.gd`, `Deck.gd`, `GameState.gd`, `GameStats.gd`, `LayoutBindings.gd`.
- Key features implemented: object pooling, card tweening with async tween handling, auto-complete process with move sequencing, animation hooks (e.g., `flip_card_animation`, `_create_card_tween`), orientation-aware layout metrics via `SolitaireLayoutMetrics.gd`.

---

## Key patterns & Godot 4 best practices used

Below are important patterns & best-practices used across the codebase; these are good to surface as separate doc pages later.

- Scene + script separation (composition): Scenes remain data/structure while scripts control behavior.
- Object pooling: `card_display_pool` with `_get_card_display_from_pool()` reduces runtime instantiation.
- Async tweens: `create_tween()` + `await tween.finished` used to chain animations; `CARD_TWEEN_META_KEY` is used to cancel/track tweens.
- Layout binding & metrics: `LayoutBindings` and `SolitaireLayoutMetrics` allow orientation-aware layouts.
- Signal usage: card drag signals and asynchronous callbacks for Tween completion.
- Audio & SFX centralization: `SoundManager` is used for consistent audio calls and to escalate pitch during auto-complete.
- GameState as undo history: A `GameState` object records moves with minimal data for easy undo.
- Godot 4 particle choices: `CPUParticles2D` for mobile-friendly visual FX (used in the game for victory effects, fountains, etc.).

---

## LLM / repository indexing guidance

When creating LLM indices (or adding text metadata) for this repository, prefer short, consistent headings and include these types of entries:

- Top-level scenes (with path): `res://Solitaire/Solitaire.tscn`
- Core scripts: `solitaire.gd`, `CardDisplay.gd`, `Deck.gd`, `GameState.gd`, `LevelGenerator.gd`
- Key classes and their responsibilities: Card, Deck, GameState (undo), CardDisplay (view & pool), LayoutManager
- Notable design patterns: object pooling, layout metrics, signal-driven UI, async tween chaining

LLM-friendly metadata tips:
- Add clear one-line descriptions at top of each script (use `#` comments) — particularly in `GameState`, `LevelGenerator`, and `solitaire.gd`.
- Include README-style anchor lines in `Documentation/` every time you add a detailed doc page — those headings improve contextual anchoring when indexing.

Example LLM index metadata to add to each page:

```
Title: <Page Title>
Path: res://Scripts/<...>
Description: One-sentence purpose
Key functions: foo(), bar()
```

Additional LLM-friendly tips:
- Put the `Title:` / `Path:` anchor at the top of each page for fast indexing.
- Add a `Key functions:` section listing method names and class names (e.g., `QuestManager.update_quest_progress`).
- Where possible include small usage snippets (`var r = await SkillCheckLogic.perform_skill_check_async(skill_res, level_id)`), LLMs pattern-match on usage examples and anchor code to real behavior.

---

## Suggested next pages

1. `Documentation/solitaire.md` — detailed layout, input, auto-complete algorithm, and animations.
2. `Documentation/vs_mode.md` — level generation, blocks, and event flow.
3. `Documentation/patterns.md` — detailed write-ups on pooling, layout metrics, and async tweens.
4. `Documentation/grid_deep_dive.md` — Grid deep-dive: match detection, bomb creation, sinkers, and timers.
5. `Documentation/grid_optimizations.md` — Normal Mode performance deep-dive: grid algorithm improvements, pooling patterns, particle LOD and MultiMesh tips.
6. `Documentation/llm-indexing.md` — explicit mapping of keywords and classes to aid LLM indexing.
7. `Documentation/codemap.md` — high level code map of subsystems and files to read for onboarding.
8. `Documentation/project_godot.md` — `project.godot` autoloads and global singletons map.
9. `Documentation/formatting_guidelines.md` — doc style guide and LLM indexing anchors (new)
7. `Documentation/abilities.md` — Abilities / AbilityManager overview for VS Mode.
8. `Documentation/monsters.md` — Monsters overview and AI patterns.
9. `Documentation/ai.md` — VS Mode AI deep-dive (threading, selectors and pick_move contract).
10. `Documentation/loot_manager.md` — Drop logic and reward distribution.
11. `Documentation/level_generation.md` — Level generator & world map templates.