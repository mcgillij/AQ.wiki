# GDM (Global Data Manager)

Overview
- `GDM.gd` is autoloaded via `project.godot` and contains the following responsibilities:
  - Global references to current data (player, current_info, level_manager)
  - Manager instances (effect_manager, env_manager, notification_manager)
  - Helper methods for save/load and world generation
  - Convenience flags and game mode enums (Normal vs/solitaire)

Key fields (readers & writers)
- `player: Player` — the current `Player` resource. Access with `GDM.player`.
- `level_manager: LevelManager` — used in vs-mode for level generation and selection.
- `monster_to_fight: Monster_Resource` — current monster used in VS combat.
- `env_manager: EnvironmentManager`, `effect_manager: EffectManager` — central managers referenced by combat and environment logic.
- `current_info: VSCurrentInfo` — struct-like object with `level`, `world`, `level_to_generate` data for VS mode.
- `world_state: WorldState` — persistent world data used by levels and the world map.
- `game_mode` — enum with values Normal, Vs and Solitaire.

Utilities & common patterns
- Setup & tear-down
  - `setup_worldstate()` initializes `current_info`, `env_manager`, `effect_manager`, `notification_manager` and calls `load_run_seed()`.
  - `setup_level_manager()` constructs the `level_manager` using the `player` reference.
- Persistence
  - `save_world_data()`, `load_level_data(map_hash)` and `vs_save()` handle VS data; `save_data()` and `load_data()` handle normal mode save.
- Game flow helpers
  - `get_or_generate_level()` — generates level data or returns cached data; used by VS level select.
  - `generate_new_level(map_hash, params)` — wraps the level generator and stores generation params into `world_state`.
- Effect usage
  - Combat & abilities use `GDM.effect_manager` for stat changes, healing, shields, and `CombatManager` integrates with it via `apply_damage_with_checks`.

Example usage snippets
- Read-only property access
```
var player_stats = GDM.player.stats
print(GDM.player.character.name)
```

- Applying an EffectManager operation
```
GDM.effect_manager.heal_player(10)
EventBus.do_player_regenerate.emit(10)
```

Test & mocking patterns
- Resetting GDM state for unit tests
  - Create a helper script in `res://Scripts/tests/` that resets GDM singletons to known defaults.
  - Example:
```
# res://Scripts/tests/test_gdm_utils.gd
func setup_gdm_minimal():
    GDM.player = Player.new()
    GDM.current_info = GDM.VSCurrentInfo.new()
    GDM.world_state = WorldState.new()
    GDM.effect_manager = EffectManager.new()
    GDM.env_manager = EnvironmentManager.new()
```
- Stub CombatManager functions (e.g., `apply_damage_with_checks`) to avoid side effects during unit tests. Use `@tool` or simple monkey-patches if necessary during test phases.

Common pitfalls & tips
- Avoid heavy work in `_ready()` that depends on other singletons not yet initialized; prefer `setup_worldstate()` for explicit initialization.
- When writing tests, always restore `GDM` references after each test to avoid cross-test contamination.
- Use `GDM.save_world_data()` sparingly; prefer in-game save flows to maintain deterministic behaviors in tests.

Next steps & linkages
- Add `Documentation/gdm.md` entries to `Documentation/index.md` and `Documentation/codemap.md`.
- Add a `gdm.mock.tres` (resource) for typical test cases if desired.