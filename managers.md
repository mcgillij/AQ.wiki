# Managers — Overview

Key functions: GameManager, CombatManager, BuffManager, EffectManager, LootManager

This page collects "manager" classes/patterns across the codebase and explains their roles, typical usage, and where to find them. Use this as an onboarding reference and for LLM/embedding indexing.

---

## How managers are used here

- Managers are used to centralize responsibilities and state for a specific domain (combat, audio, loot, UI notifications, etc.).
- Some managers are autoload singletons (listed in `project.godot` under `[autoload]`), while others are created per scene (via `new()` in `GameManager.gd` or other nodes).
- Communication between managers and scenes is usually done via `EventBus` (see `Documentation/eventbus_reference.md`), or by direct references stored on `GDM`.
- Manager types vary: they can be `Node`, `Resource` (`class_name FooManager`), or `RefCounted`. The implementation style may depend on whether the manager needs to be a scene node.

---

## Autoload singletons (global managers)
These are registered in `project.godot` and are accessible via root autoloads (e.g., `GDM`, `ConfigManager`, `MusicManager`, `SoundManager`, `EventBus`, `UnlockManager`, `Achievements`).

- `ConfigManager`: `res://Scripts/config_manager.gd` — config load/save and app window handling.
- `MusicManager`: `res://Scripts/music_manager.gd` (instanced via `Scenes/music_manager.tscn`) — global music handling.
- `SoundManager`: `res://Scripts/sound_manager.gd` — global SFX player and volume control.
- `EventBus`: `res://Scripts/EventBus.gd` — event hub used throughout the project (see EventBus docs).
- `UnlockManager`: `res://Scripts/UnlockManager.gd` — global persistence for unlockable content.
- `Achievements`: `res://Achievements/achievements.gd` — achievement system manager.
- `CombatManager`: `res://Scripts/Combat/CombatManager.gd` — largely an autoload that centralizes combat resolution and command queue.
- `DoghouseManager`: `res://Scripts/DoghouseManager.gd` — autoload per-world meta progression/menus.

> Tip: The autoload list is in `project.godot` under the `[autoload]` section.

---

## Combat / gameplay managers
These coordinate gameplay logic and combat-specific state.

- `GameManager` — `res://Scripts/GameManager.gd`
  - Central game lifecycle for levels, combat setup, and manager wiring.
  - Creates and wires sub-managers like `CooldownManager`, `ClickableHighlightManager`, `TurnManager`, `CombatVisualEffectsManager`, and `BuffManager` for combat.

- `CombatManager` — `res://Scripts/Combat/CombatManager.gd`
  - Central combat rules, damage application, affinity calculations and command queue for effect sequencing. Declared as autoload.

- `BuffManager` — `res://Scripts/Combat/BuffManager.gd`
  - Manages buff lifecycle for an owner (player/monster), per-combat or persistent.

- `AbilityManager` — `res://Scripts/Combat/AbilityManager.gd`
  - Static helper to check ability usability and mana gate logic.

- `CooldownManager` — `res://Scripts/Combat/CooldownManager.gd`
  - Encapsulates cooldown state for ability names — instantiated per combat by `GameManager`.

- `ManaManager` — `res://Scripts/Combat/ManaManager.gd` (RefCounted)
  - Helpers for mana logic.

- `CombatVisualEffectsManager` — `res://Scripts/Combat/CombatVisualEffectsManager.gd`
  - VFX registry and pooling for combat-specific shader & scene effects.

- `EffectManager` — `res://Scripts/Combat/EffectsManager.gd`
  - Applies stat changes, modifier effects, and result of effect resources.

- `CombatLogManager` — `res://Scripts/Combat/CombatLogManager.gd`
  - Append combat text to UI + optional file logging.

- `ClickableHighlightManager` — `res://Scripts/Combat/ClickableHighlightManager.gd`
  - UI helper for highlighting interactive nodes.

- `TurnManager` — `res://Scripts/TurnManager.gd`
  - Centralized turn state machine; created by `GameManager`.

---

## UI, UX, and content managers
- `NotificationManager` — `res://Scripts/NotificationManager.gd`
  - Track menu notifications and highlights.

- `LootManager` — `res://LootManager/LootManager.gd`
  - Loot generation for victories, blacksmith, and victory events.

- `LevelManager` — `res://Scripts/LevelManager.gd`
  - XP and level-up handling.

- `LayoutManager` — `res://Solitaire/LayoutManager.gd` (autoload)
  - Solitaire-specific layout manager.

- `DoghouseManager` — `res://Scripts/DoghouseManager.gd` (autoload)
  - Doghouse / forge / garden logic and gating.

- VS mode helpers and managers (level select / UI):
  - `PathManager` — `res://Scripts/vs_mode_level_select/PathManager.gd` (class_name: PathManager)
  - `ViewportManager` — `res://Scripts/vs_mode_level_select/viewport_manager.gd`
  - `UIBlockManager` — `res://Scripts/vs_mode_level_select/ui_block_manager.gd`
  - `LineDrawingManager` — `res://Scripts/vs_mode_level_select/line_drawing_manager.gd`

---

## Audio managers
- `SoundManager` — `res://Scripts/sound_manager.gd` (autoload)
- `MusicManager` — `res://Scripts/music_manager.gd` (autoload / scene)

---

## Equipment & loot managers
- `LootManager` — `res://LootManager/LootManager.gd` (see UI managers above)
- `EquipmentAffixManager` — `res://Equipment/EquipmentAffixManager.gd`
  - Rolls affixes and prefixes and sets ranges used by equipment generator.
- `EquipmentRarityManager` — `res://Equipment/EquipmentRarityManager.gd`
  - Rarity table for equipment generator.

---

## World & level managers (obstacles, environment)
- `ObstacleManager` — `res://Obstacles/ObstacleManager.gd` — spawn / manage obstacles per level.
- `EnvironmentManager` — `res://Scripts/EnvironmentManager.gd` — environment effect sampling; used by the map & levels.

---

## PvP / Networking managers
- `PlayerDataManager` — `res://Scripts/pvp_cache/PlayerDataManager.gd` — upload/download PvP player data, gateway to caching.

---

## Misc / Utility managers
- `UnlockManager` — `res://Scripts/UnlockManager.gd` — progression/character unlocks.
- `QuestManager` — `res://Quest/QuestManager.gd` (autoload) — quest flow & state (not always named "Manager" but behaves like one).
- `StatsManager` — `res://Scripts/StatsManager.gd` — stat aggregation and bonuses.

---

## Design patterns / consistency observations
- Naming: Most managers are either Node `class_name` definitions or `RefCounted`/`Resource` types with `class_name`:
  - `class_name FooManager` is used for many (ex: `BuffManager`, `LootManager`).
  - Files that are autoload are often plain nodes (so they can easily connect signals and get added to the scene tree) — e.g., `AutoPauseManager`, `ConfigManager`.

- Instantiation: Some managers are autoloaded; others are created by `GameManager` per-combat. For example:
  - `CooldownManager` instances are created in `GameManager._ready()` and assigned to `player_cooldown_manager` / `monster_cooldown_manager`.
  - `BuffManager` is created for each combatant and attached to `GDM.player` / `GDM.monster_to_fight`.

- Communication: `EventBus` is used extensively for decoupled signaling between managers and UI.

- Resource vs Node: If a manager needs a node in the scene tree or timers, it derives from `Node`; otherwise `RefCounted`/`Resource` is preferred. Example: `MusicManager` extends `AudioStreamPlayer` (acts like a Node) while `StatsManager` is a `Resource`.

- Single-source-of-truth: Centralized systems like `CombatManager` and `EffectsManager` are used as the single writer for combat-related state changes (damage, shields, cooldowns) — this pattern is consistent across combat subsystems.

---

## Onboarding tips & indexing hints (LLM-friendly)
1. Start with `GameManager` (`res://Scripts/GameManager.gd`), then `CombatManager` and `EffectManager` — these coordinate many manager flows.
2. For combat UI, read `CombatVisualEffectsManager.gd` (VFX registry) and `CombatLogManager.gd` (log). Both use `EventBus` heavily.
3. For example flows, search for "Manager.new()" to find dynamic manager instantiation (some managers are not autoloaded):
   - `CooldownManager.new()`, `ClickableHighlightManager.new()`, `CombatVisualEffectsManager.new()`.
4. When indexing, prefer `class_name` and `project.godot` autoloads as anchors — they indicate canonical usage and lifecycle.

---

## See also
- `Documentation/eventbus_reference.md` — event-based communication used across managers.
- `project.godot` — autoload declarations for globally-available managers.
- `Documentation/llm-indexing.md` — if you want to generate an index for LLM training, consider the `class_name` values + file path + short doc string from this page.