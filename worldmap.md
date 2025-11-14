Title: WorldMap
Path: res://addons/worldmap_builder/ or res://WorldMap/
Description: World map and level node flow for adventure mode.

# World Map — Developer Deep Dive

World maps are built using the `worldmap_builder` add-on and a lightweight LevelNode structure. The map chooses levels and routes players via `LevelGenerator` when entering a node.

## Key files & features
- `addons/worldmap_builder/nodes` — contains Level Node scene definitions and helpers.
- `Scripts/vs_mode_level_select/LevelGenerator.gd` — level generation logic used when a `LevelNode` is opened.
- `WorldMap/LevelNode` — nodes may have events and branching logic.
Key files
- `res://WorldMap/world_map.gd` — main UI & input wiring for the map, menu handling, and screen transitions.
- `res://WorldMap/MapNodes/world_node.gd` — `WorldNode` resource type (properties: `name`, `type`, `mission_params`, `npc_id`, `world_hash`, `menu_entries`).
- `res://WorldMap/WorldState.gd` — save state & per-world active node selection (deterministic generation anchors).
- `res://Scripts/vs_mode_level_select/LevelGenerator.gd` — level generation used by `WorldMap` when entering missions.
- `res://Scripts/vs_mode_level_select/LevelNode.gd` — in-memory LevelNode used by `LevelGenerator`.
- `res://Scripts/vs_mode_level_select/PathManager.gd` — path picking logic for open nodes displayed on the world map.

## LLM-friendly anchors
- `LevelGenerator._create_level_structure()` — orchestrates branch/tiles creation (seeded via `map_hash`).
- `LevelNode` meta fields: `node_type`, `neighbor_nodes`, event spawn data.

LLM-friendly anchors & key methods
- `WorldMap.set_player_position_on_map()` — set and update the player's paw on the map based on `GDM.current_info.level_to_generate.map_hash`.
- `WorldMap._on_world_node_level_button_pressed(world_node)` — entrypoint triggered by clicking world map nodes; typical wiring is from `world_map.tscn` connections.
- `WorldState.regenerate_world_active_nodes(world_id, node_list)` — recomputes visible nodes for a world using `current_seed`.
- `WorldState.get_world_active_nodes(world_id)` — returns nodes the player can interact with on the map; used to persist active map state.
- `WorldNode.menu_entries` / `MenuEntryData` — menu options on a node; typically includes `transmogrify_shop`, `blacksmith`, or `special_event` keys.

Common tasks & how to author nodes
- Add a new node type: create a new `.tres` resource under `res://WorldMap/MapNodes/` and set fields: `name`, `type`, `menu_entries`, `mission_params`.
- If you need a custom map node scene, inherit `MapNodes/world_node_prefab.tscn` and override visuals, then reference it in `worldX.tscn` assets.
- Use `mission_params` to supply `LevelGenerator` overrides (e.g., `max_depth`, `pvp_probability`) for specialized missions.

Saving & persistence
- `WorldState` is the single source of truth for what nodes are active and what has been completed; use `WorldState.update_node_cleared()` and `WorldState.update_fog_cleared()` to persist node completion and fog-cleared state.
- To regenerate an active node set (for debugging), call `WorldState.regenerate_world_active_nodes(world_id, node_list)` with a known `GDM.world_state.current_seed` to reproduce the same active set.

Example: Flow for clicking a world node
1. Player clicks `WorldNode` widget in `world_map.tscn` (connected signal `_on_world_node_level_button_pressed`).
2. `WorldMap` methods check `GDM.world_state` for active nodes and set `GDM.current_info.level_to_generate` with selected node `map_hash` and `mission_params`.
3. `WorldMap` calls `ScreenRotator.change_scene("res://Scenes/level_select2.tscn")` to show mission details and generate the level using `LevelGenerator.generate_level()`.

Testing suggestions
- To unit test: create a small runner scene that sets `GDM.world_state.current_seed = your_seed` then call `WorldState.regenerate_world_active_nodes("world1", node_list)` and assert active node IDs.
- For integration tests: run `WorldMap._ensure_loot_screen()` or simulate `EventBus.trigger_event.emit(event)` to validate UI transitions and `GDM.vs_save()` behavior.

Where to extend
- Add new `MenuEntryData` keys under `WorldMap/MenuEntries` and implement handling in `WorldMap.map_node_clicked()` to route behavior (e.g., `transmogrify_shop`).
- If you add new interactive systems (e.g., a Shop type), ensure menu keys call `GDM.npc_to_load = preload("res://Characters/... .tres")` and then call the proper `ScreenRotator` or `EventBus` signal.