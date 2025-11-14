# project.godot & Autoloads

This file documents every important `autoload` entry in `project.godot` and explains the contracts each autoload expects to satisfy. It helps new contributors understand the global singletons and where to look to find runtime state and cross-system hooks.

## Why autoloads matter
- Autoloads are globally accessible singletons in Godot. They are used throughout the codebase for shared state (GDM), global event dispatch (EventBus), sound & music control, level generation, and more.
- When adding new systems, be mindful whether they should be autoloads (shared global state) or local scene nodes (encapsulated and testable).

## Autoload list (from `project.godot`)
- `AutoPauseManager` — res://Scripts/AutoPauseManager.gd
  - Purpose: Handles global pause logic (likely toggles, persistent pause on focus loss, safe pausing for mobile, etc.)

- `ConfigManager` — res://Scripts/config_manager.gd
  - Purpose: Centralizes user & runtime settings (VFX toggles, sound options, debug toggles). Many components read config here to decide LOD.

- `NetworkUtils` — res://NetworkNode/NetworkUtils.gd
  - Purpose: Helper wrappers to talk with the server, perform GET/POST, handle json/curl wrappers, and add game-specific tokens/headers.

- `Steamworks` — res://steamworks/steamworks.gd
  - Purpose: steamworks wrapper used for achievements, cloud saves, stats and presence; check `steamworks.md`.

- `GDM` — res://Scripts/GDM.gd
  - Purpose: Global game data manager. Heavy-use autoload containing runtime state: current player, current level, env_manager, game_manager. This is the most *critical* autoload for most game flows.
  - Common usage: `GDM.player`, `GDM.monster_to_fight`, `GDM.grid`, `GDM.effect_manager`

- `MusicManager` — res://Scenes/music_manager.tscn
  - Purpose: Manage background music, track changes per scene, fade when switching.

- `SoundManager` — res://Scripts/sound_manager.gd
  - Purpose: Centralized SFX calls. Use `SoundManager.play('fx_name')` rather than creating audio players throughout the code.

- `ScreenRotator` — res://Scripts/ScreenRotator.gd
  - Purpose: handles orientation & rotating of fullscreen overlays or devices where rotation changes the UI orientation.

- `LayoutManager` — res://Solitaire/LayoutManager.gd
  - Purpose: Layout metric utilities for portrait vs landscape and visual binding for UI. Used by many scenes to adapt layout.

- `EventBus` — res://Scripts/EventBus.gd
  - Purpose: application-wide signal bus for decoupling publishers and subscribers (e.g., abilities, VFX, UI). See `Documentation/eventbus_reference.md` for an annotated list of signals.
  - Example usage:
    - Subscribe: `EventBus.publish_combat_log.connect(Callable(self, "_on_log_message"))`
    - Emit: `EventBus.ability_visual_effect_requested.emit("explosion", params)`

- `UnlockManager` — res://Scripts/UnlockManager.gd
  - Purpose: Tracks unlocks (features / levels) and long-term progress.

- `Achievements` — res://Achievements/achievements.gd
  - Purpose: Tracks user-achievements, triggers slide-in UI on completion.

- `QuestManager` — res://Quest/QuestManager.gd
  - Purpose: Signals and state for quests. Integrates with `LootManager` for rewards.

- `AchievementSlideIn` — res://Achievements/AchievementSlideIn.tscn
  - Purpose: Top-level scene for showing achievement popups. Autoloaded so it can be called anywhere.

- `CombatManager` — res://Scripts/Combat/CombatManager.gd
  - Purpose: Central combat orchestration and the command queue. See `Documentation/combat.md`.

- `DoghouseManager` — res://Scripts/DoghouseManager.gd
  - Purpose: Doghouse system (pet management). Global so it's available in menu scenes without injection.

## Best practices
- Avoid emitting `EventBus` signals inside deep library code; instead, front-load events in systems so they can be intercepted at the UI layer.
- Autoloads should avoid tight coupling between each other — use `EventBus` or small interfaces where possible.
- Keep heavy logic performance-preferred: autoloads stay alive across scenes; don't allocate large arrays on _process() without care.

## How to add autoloads safely
1. Prefer adding modules as autoloads only if they are truly global and small (10–200 lines of controller code). Large scene graphs are okay if their lifecycle belongs to the game (e.g., `MusicManager`).
2. Add `Title:`, `Path:` headers to the top of new autoload scripts to help LLM indexing.
3. Keep the autoload interface small; provide functions that compose smaller utilities instead of exposing internal mutables directly.

## Useful LLM anchors to index
- `EventBus` — all signals and who publishes them
- `GDM` — core fields: `player`, `monster_to_fight`, `grid`, `env_manager`.
- `SoundManager` & `MusicManager` — centralized audio calls
- `LayoutManager` and `ScreenRotator` — orientation & layout bindings