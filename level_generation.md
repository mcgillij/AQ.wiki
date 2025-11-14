# Level Generation

Overview
- `Scripts/vs_mode_level_select/` contains `LevelGenerator.gd` and `LevelNode` logic used for world and level generation.

Key files
- `Scripts/vs_mode_level_select/LevelGenerator.gd`
- `Scripts/vs_mode_level_select/LevelNode.gd`

## Deep dive — flow & patterns

Level generation is intentionally deterministic and seeded by `map_hash`. Re-running the generator with the same hash will reproduce the same layout and naming. The high-level flow is:

1. `LevelGenerator._init(map_hash)` — set RNG seed and name generator.
2. `generate_level(params)` — orchestrates a generation using these key phases:
	 - `_create_level_structure(max_depth)` — compute branching & convergence per depth using scalars like `CONVERGENCE_INTERVAL` and `ELITE_FREQUENCY`.
	 - `_build_pvp_pool_from_simple_cache()` — build PvP pool from `PvPCache` for player nodes.
	 - `_build_node_tree_with_params(structure, params)` — instantiate `LevelNode` objects for each depth and connect them.

### Important patterns
- Deterministic RNG: All randomness comes from `_rng` which is seeded by `map_hash`. This supports reproducible debugging and room-based seeds used by LLMs/tools.
- Param-driven generation: `params` may include overrides such as `scrub_levels`, `grunt_levels`, `elite_levels`, `boss_level`, `end_type`, and `monster_subtype` which influence node contents.
- Incremental scaling: `AscensionHelper` is consulted for `monster_count_multiplier`, `skill_check_multiplier`, `apply_to_monster`, and `apply_environment_chance` to scale the map to player progress.
- Data-driven node types: Node types are enumerated via `LevelNode.NodeType` and the generator uses probability thresholds (`EVENT_PROBABILITY`, `DEFAULT_PVP_PROBABILITY`, `BLACKSMITH_PROBABILITY`) to change node behavior.

### Node naming & consistent display
- `LevelGenerator._generate_node_names()` uses `LevelNameGenerator.generate_name_from_seed()` with a deterministic seed combining depth, index, and `_map_hash`. This guarantees consistent tile naming per map.

### PvP and cache
- Player nodes can be generated from `PvPCache` which holds pre-fetched opponent snapshots. `LevelGenerator` constructs `_local_pvp_pool` and consumes entries by popping off the pool. If empty, fallback to `PvPCache.get_opponent()`.

### Environmental & skill nodes
- `LevelGenerator._generate_environmental_effects()` selects deterministic environment themes with `GDM.env_manager` for unique tile modifiers.
- `LevelGenerator._generate_skill_check()` builds a `SkillCheckRes` that scales with depth and ascension.

## Node linking & path patterns
- `_connect_levels(current_level, next_level)` establishes links between depth arrays with even distribution and occasional extra parents to create richer path graphs.
- `PathManager.get_available_paths(current_node, all_nodes_by_depth, current_depth)` returns children for UI path picking.

### Branch & parent distribution — visual

```mermaid
flowchart TD
	Start([Start Node]) --> L1[Depth 1: 2 nodes]
	L1 -->|1 to 2| L2[Depth 2: 4 nodes]
	L2 -->|connects| L3[Depth 3: 3 nodes]
	L3 --> L4[Final Depth: 1 node (Boss)]

	%% Extra parent links (probabilistic)
	L1 -.-> L3
	L2 -.-> L4

	classDef default fill:#fff,stroke:#333,stroke-width:1px;
```

	If your renderer can't display Mermaid diagrams (some static renderers/previewers have limited support), here's an ASCII fallback showing the same branching and extra parent links:

	Start Node
		└─ Depth 1: 2 nodes
			 ├─ Depth 2: 4 nodes
			 │   └─ Depth 3: 3 nodes
			 │      └─ Final Depth: 1 node (Boss)
			 └─ Extra parent links: Depth 1 can link to Depth 3, Depth 2 can link to Final Depth (probabilistic)


## LLM-friendly anchors (index these for quick lookup)
- `LevelGenerator.generate_level(params)` — top-level call; use for consistent re-generation and tests.
- `LevelGenerator._create_level_structure(max_depth)` — how branches are computed (used by unit tests to assert branching).
- `LevelGenerator._build_node_tree_with_params()` — node instantiation with `monster`, `event`, `player` or `blacksmith` selection.
- `LevelGenerator._create_complete_node_with_params(depth,index,...)` — full node build including `monster` or `player` selection and environment effects.
- `LevelGenerator._connect_levels(current_level, next_level)` — canonical graph linking logic.
- `LevelNode.set_player_data()` / `LevelNode.get_player_data()` — PVp serialization/deserialization contract.

## Mermaid sequence diagram — generation flow

```mermaid
sequenceDiagram
		participant UI as LevelSelect
		participant LG as LevelGenerator
		participant PM as PvPCache
		participant NM as RandomMonster
		UI->>LG: generate_level(params)
		LG->>LG: _create_level_structure(max_depth)
		LG->>PM: _build_pvp_pool_from_simple_cache()
		LG->>LG: _build_node_tree_with_params(structure, params)
		LG->>NM: RandomMonster.get_random_monster_static()
		LG->>LG: _generate_environmental_effects()
		LG->>LevelNode: instantiate nodes
		LG->>LG: _connect_levels(levels[i], levels[i+1])
		UI->>PathManager: get_available_paths(root, nodes_by_depth, depth)
		PathManager->>UI: return available path candidates
```

## Example of generator parameters
- Common `params` keys used by `LevelGenerator` and `GDM.current_info.level_to_generate`:
	- `max_depth` (int)
	- `scrub_levels`, `grunt_levels`, `elite_levels`, `boss_level` (int): explicit level type layouts
	- `monster_subtype` (string): restrict which monster subtype to generate
	- `pvp_probability`, `event_probability`, `blacksmith_probability` (float) — override global probabilities for special levels
	- `max_blacksmiths` (int) — restrict blacksmiths

## Patterns & testing suggestions
- To unit test branch generation, call `_create_level_structure()` with a fixed `map_hash` and assert branch counts per depth are within expected ranges.
- For PvP testing, mock `PvPCache` state and ensure `_build_pvp_pool_from_simple_cache()` returns expected entries.
- Use `LevelGenerator.collect_nodes_by_depth(root)` to verify path integrity and depths.

## Extending & maintenance
- To add a new node type (e.g., `TREASURE`), update `LevelNode.NodeType` and add generation logic in `_create_complete_node_with_params` including naming and associated data.
- Keep `GDM` seed/state usage explicit — avoid ad-hoc RandomNumberGenerator use to preserve determinism.

## Where it's used
- `level_select2.gd` — uses generator results to display world map and query `PathManager` for available options.
- `WorldMap` & `LevelNameGenerator` — used for world integration and naming.


Deep-dive: `LevelGenerator` internals
- `LevelGenerator._init(map_hash)` uses `map_hash` as RNG seed ensuring determinism for the generated level structure. Re-running the generator with the same hash yields the same layout.
- `generate_level(params)` builds a branching structure using `_create_level_structure` and then `_build_node_tree_with_params()` where each `LevelNode` is created with monster, event or PvP type.

Patterns
- Level generation is data-driven by node lists and world maps created in editor; favor test mode generation for procedural debugging.

Probability & tweaks
- `LevelGenerator` exposes constants and per-generation tunables: `EVENT_PROBABILITY`, `BLACKSMITH_PROBABILITY`, `DEFAULT_PVP_PROBABILITY`, and branch/convergence logic. These determine node counts and type choices.

Node types & connections
- Node types: `STARTING`, `MONSTER`, `PLAYER`, `EVENT`, `BLACKSMITH` and `BOSS`.
- `_connect_levels()` uses even distribution and probabilistic extra parent links (`EXTRA_PARENT_PROBABILITY`) to introduce non-deterministic branching while maintaining deterministic `map_hash` seed.

How to extend the generator
- Add a new node type by editing `LevelNode` and adding new logic to the generator for probabilities and name templates.
- Use `GDM.current_info.level_to_generate` to pass per-run overrides (e.g., `event_probability`, `pvp_probability`), which makes automated test generation easier.

World map integration
- `PathManager` stores and tracks traversal; `LevelNode` attaches `env_effects` and `skill_check` assets for fog and challenge.
- Use `LevelEvents.generate_random_event()` to place event nodes in the map.