# Adventure Mode Patterns

Key patterns
- EventBus / global signals for decoupling.
- Resource-based data-driven design for Abilities, Monsters, Items.
- Pools for FX and large arrays.
- EffectResource system for linking gameplay logic and VFX.
 - EventBus / global signals for decoupling.
 - Resource-based data-driven design for Abilities, Monsters, Items.
 - Pools for FX and large arrays.
 - EffectResource system for linking gameplay logic and VFX.

## LLM-friendly anchors (authoring guidance)
- Add a single-line `Title: <Page Title>` and `Path: <res path>` at the top of each doc to make it easy for LLMs and search to index.
- Include `Key methods` or `Key files` sections that list important classes and method names (example: `QuestManager.update_quest_progress()`).
- Add short code snippets showing method usage — LLMs find matching usage patterns easily.

Key patterns details & code anchors
- Event/Signal bus (`res://Scripts/EventBus.gd`): global decoupled signals.
	- Prefer structured signals over ad-hoc functions when exposing cross-system events. For example, `EventBus.trigger_event.emit(event)` and `EventBus.quest_added.emit(quest)`.
	- When adding a signal, prefer `EventBus.my_signal` over ad-hoc workshop globals — keep all global signals indexed in `EventBus.gd`.

- Resource-based data-driven patterns: Abilities (`res://Abilities`), Monsters (`res://Monsters`), World nodes (`res://WorldMap/MapNodes/world_node.gd`), Items (`res://Item`).
	- Resources are serializable, easy to author in the editor, and allow test harnesses to load test data easily.

- Pooling & material caching: reuse expensive objects like `ShaderMaterial`, `Particle` instances, and high-frequency UI nodes.
	- Example (from `Block` in `res://Scripts/vs_mode_level_select/block.gd`) — shader material pool:
		```gdscript
		static var _material_pool: Array[ShaderMaterial] = []
		static func _get_pooled_material() -> ShaderMaterial:
				if _material_pool.size() > 0:
						return _material_pool.pop_back()
				else:
						return ShaderMaterial.new()

		static func _return_material_to_pool(mat: ShaderMaterial) -> void:
				if mat and _material_pool.size() < 20:
						mat.shader = null
						_material_pool.append(mat)
		```
	- Use `Reentrant` or manual pool sizes to avoid memory leaks in long-running scenes.

- Object pooling (UI views): `Solitaire/CardDisplay` pool example — prefer retrieving via `_get_card_display_from_pool()` and returning via `_return_card_display_to_pool()` to avoid instantiation spikes.

- EffectResource pattern (`res://Scripts/Combat/EffectResource.gd` + `res://Effects/*.tres`): Combine gameplay effects with VFX in a Resource.
	- Use `EffectResource.execute(context)` to return gameplay results and register VFX via `EventBus.ability_visual_effect_requested(effect, params)`.
	- Example usage (pseudocode):
		```gdscript
		var result = effect_resource.execute({"owner": player, "damage": 10})
		EventBus.ability_visual_effect_requested.emit(result.effect_name, result.params)
		```

Threading & off-main-thread patterns
- Offload heavy computations (e.g., AI pick_move) to threads where possible. Contract should be: `pick_move(available_moves, board_state, ai_data)` and then `call_deferred` to the main thread with results. See `MonsterAI` pages.

LLM anchors & indexable methods
- `EventBus.<signal>` — list any signal your docs rely on (for example: `EventBus.level_completed`, `EventBus.trigger_event`, `EventBus.inventory_item_added`).
- `LevelGenerator.generate_level(params)` — for world generation.
- `WorldState.regenerate_world_active_nodes(world_id, node_list)` — recompute active nodes with deterministic seed.
- `EffectResource.execute(context)` — apply effect logic and return structured logs for `CombatManager`.
- `Block._get_pooled_material()` / `Block._return_material_to_pool(mat)` — pooling for materials.

Testing & developer onboarding tips
- For pooling: write a debug method to `assert(_material_pool.size() <= pool_limit)` after certain scenes exit. Add calls to `WorldMap` or `Grid` cleanup to ensure all pooled objects are returned when leaving scenes.
- For event bus: add a small integration test that connects to a signal and asserts it was called in response to a game event. Example test harness:
		```gdscript
		var called = false
		EventBus.inventory_item_added.connect(func(item): called = true)
		LootManager.grant_loot_to_player([test_item])
		assert(called)
		```

Patterns & best-practices
- Signal handling: Connect with care — prefer `is_connected` checks and `connect(..., CONNECT_ONE_SHOT)` for one-time handlers to prevent leaks.
- Data-driven content: prefer storing `items`/`monsters`/`abilities` as Resource files for easier content updates.
- VFX/FX pooling: share Heavy GPU resources via a pool to reduce allocations. Reuse `ShaderMaterial` and reset shader parameters when returning to the pool.

Next docs to add
- `Documentation/patterns_adventure.md` — add small code examples for each pattern (done above), then reference these from `index.md`.
- `Documentation/llm-indexing.md` — map the key terms & signal names for LLM indexing.

Example anchor line (always use at the top):

```
Title: <Page Title>
Path: res://<folder>
Description: One-line explanation
```

## Advanced Patterns & Examples

### EventBus — global signals & lifecycle
- Use `EventBus` for cross-system decoupling. Keep event signatures structured and small (example: `EventBus.inventory_item_added(item: Item)`).
- Use `CONNECT_ONE_SHOT` for single-use handlers (e.g., one-time UI acknowledgment) to avoid leaks.
- Disconnect or use `is_connected()` checks before reconnecting in repeatable `_ready()` hooks.

Example: subscribe to inventory changes safely

```gdscript
# Safe connect in _ready()
if not EventBus.is_connected("inventory_item_added", Callable(self, "_on_inventory_added")):
	EventBus.inventory_item_added.connect(_on_inventory_added)

func _on_inventory_added(item: Item) -> void:
	# Update UI or Quest state
	InventoryUI.add_item(item)
	QuestManager.update_quest_progress(QuestGoal.GOAL_TYPE.COLLECT, item, 1)

# Use connect with one-shot if you only need once
EventBus.some_temporary.connect(_one_time_handler, CONNECT_ONE_SHOT)
```

Best practice: prefer small, behavior-specific signals and avoid broadcasting complex objects; use resource paths to minimize copying.

### Deterministic RNG & Seeds
- Avoid `randf()` and `randi()` for tests — prefer `RandomNumberGenerator` with seeded values for reproducible behavior.

Example pattern for deterministic loot and level gen

```gdscript
var rng := RandomNumberGenerator.new()
rng.seed = 123456789
var loot := LootManager.generate_loot_for_victory(my_monster)  # if generate_loot_for_victory is RNG-aware
```

If the generator doesn’t accept RNG, call `rng.seed` and then `RandomNumberGenerator.global_seed = rng.seed` (or refactor generator to accept RNG param for testability).

### Pooling — UI & Materials
- For expensive nodes and materials: keep a small pool and reuse. Clean resources before returning.
- Material pool example (used in `block.gd`): keep a small pool and reset shader when returning.

Edge case: if pooled materials are used across different shaders, ensure shader-specific parameters are reset before reassigning.

Example: pooled shader usage

```gdscript
# Request material
var mat = Block._get_pooled_material()
mat.shader = _get_cached_shader("res://Shaders/panel_glow.gdshader")
mat.set_shader_parameter("glow_strength", 0.5)

# Use material, then:
Block._return_material_to_pool(mat)
```

### EffectResource & Combat -> VFX pattern
- `EffectResource` is the preferred contract for linking a game effect and visuals; it should be pure (no UI) and return an execution result that `CombatManager` consumes.
- `EffectResource.execute(context)` should be usable on any thread as long as it doesn't mutate the scene tree; VFX requests should be emitted via `EventBus` on the main thread.

Example: effect execution contract

```gdscript
# In EffectResource.gd
func execute(context: Dictionary) -> Dictionary:
	# apply logic, compute results
	var result = {"damage": 12, "effect_name": "hit_spark"}
	return result

# In CombatManager
var out = effect_res.execute(ctx)
EventBus.ability_visual_effect_requested.emit(out["effect_name"], {"position": pos})
```

### WorldMap & Level Generation Patterns
- Prefer lazy-loading heavy resources (monsters/events) only when entering a level. Keep `WorldNode` small (metadata) to avoid high memory usage in the map view.
- Use `WorldState` to persist player choices and unlocks; `LevelGenerator` should read `WorldState` params for deterministic regens.

### LLM Anchors — list of important pattern files
- `res://Scripts/EventBus.gd` — all global signal definitions
- `res://Effects/` — `EffectResource` resource files
- `res://WorldMap/WorldState.gd` — persistence for world nodes
- `res://Scripts/vs_mode_level_select/LevelGenerator.gd` — generation logic & RNG anchoring
- `res://Scripts/vs_mode_level_select/PathManager.gd` — path selection and linking
- `res://Scripts/vs_mode_level_select/block.gd` — pooled material usage & view binding

### Testing & Diagnostic Hooks
- Add small runtime CLI helpers in `res://Tools/` (e.g., `res://Tools/debug_pool_checker.gd`) that assert pool sizes and inspect debug flags.
- Connect debug toggles to `EventBus` (e.g., `EventBus.debug_log`) so you can observe runtime events without enabling global logs.

Example: material pool checker

```gdscript
func debug_check_material_pool():
	assert(Block._material_pool.size() <= 20, "Material pool leak detected")
```

## Common pitfalls & mitigations
- Signals left connected when nodes are freed: prefer `connect(..., CONNECT_ONE_SHOT)` for transient handlers or call `disconnect` in `_exit_tree()`.
- Heavy GPU effects on map view: disable expensive shaders for off-screen nodes and restore only for current/focused tiles (see `_disable_expensive_effects()` in `block.gd`).
- RNG test fragility: refactor heavy RNG consumers to accept an RNG instance (dependency injection) to make tests local and deterministic.