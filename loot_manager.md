# LootManager

Overview
- `LootManager/LootManager.gd` is the centralized item drop and reward manager for chests, enemy drops, and level rewards.

- Deep-dive: Loot manager internals & drop tables
- `LootManager` is responsible for random/deterministic drops. It uses seed-based RNG to ensure reproducibility when `LevelGenerator` needs deterministic loot.

Tip: deterministic loot for testing & achievements
- When you want consistent loot for replay or seeded runs, pass a `map_hash` or `seed` to `LevelGenerator` and rely on that to seed both `LevelGenerator` and `LootManager`.
- Internally `LootManager` currently uses global RNG helpers (e.g., `randf()` / `randi()`) and `EquipmentGeneratorV2` uses `EquipmentFactory` with randomness in `_set_base_properties` and `affix_manager`. For fully reproducible results in tests, set up a `RandomNumberGenerator` with a seed and either:
	- call the generator functions through a deterministic wrapper that accepts an RNG instance, or
	- temporarily set the `RandomNumberGenerator` seed at the start of a test and reset after.

Example deterministic wrapper pattern (pseudo-GDscript):
```gdscript
var rng := RandomNumberGenerator.new()
rng.seed = map_hash
RandomNumberGenerator.randomize() # restore global RNG in production as required
var loot := LootManager.generate_loot_for_victory(monster)
```

Common patterns
- Spread loot items across categories (common, rare, epic) and weight the roll using probability arrays. Use `LootManager.get_random_item(category)` to return a `Item` resource.

Integration & UI
- `LootManager` usually publishes events via `EventBus` to spawn UI popups for rewards, or writes reward entries to `GDM.player.inventory`.

Key usage & anchors
- `LootManager.generate_loot_for_victory(monster: Monster_Resource) -> Array[Item]` — drop table for slain monsters. Hooks in `you_win2.gd` and other victory screens.
- `LootManager.generate_loot_for_blacksmith() -> Array[Equipment]` — populates blacksmith vendor inventory via `EquipmentGeneratorV2`.
- `LootManager.grant_loot_to_player(loot: Array)` — grants the generated items and emits `EventBus` signals for UI/analytics.
- `LootManager.sweet_loot() -> Equipment` — utility to spawn an epic item (useful for debug and transmogrification flows).

LLM-friendly anchors
- `EquipmentGeneratorV2.generate_loot_for_blacksmith(luck: float)` — how vendor slots are filled.
- `EquipmentGeneratorV2.generate_loot_for_victory(luck: float)` — used by `LootManager` to add equipment to monster drops.
- `EquipmentFactory.create_equipment_with_luck(luck: float)` — details on how luck affects rarity.

Example: grant loot and notify systems (real usage pattern)
```gdscript
var loot = LootManager.generate_loot_for_victory(monster)
LootManager.grant_loot_to_player(loot)

# This will:
# 1) Add items to `GDM.player.inventory` or apply gold directly
# 2) Emit `EventBus.inventory_item_added` / `EventBus.equipment_added`
# 3) Call `QuestManager.update_quest_progress` for quest-linked items
```

Extendability
- To add new loot: create an `Item` resource under `res://Item/`, add to the loot tables in `LootManager` config, and set probability weight. Consider `LootSet` resources to describe a bundle of drops.

Integration with Quest & Equipment flow
- Quest flow: If an item is a quest item, `LootManager.grant_loot_to_player` calls `QuestManager.update_quest_progress(QuestGoal.GOAL_TYPE.COLLECT, item, 1)` which triggers `EventBus.quest_goal_completed` if relevant.
- Equipment flow: `EquipmentGeneratorV2` uses `EquipmentFactory` to build `Equipment` with affixes and rarity. This means that to extend the equipment system you should:
	1) Update `EquipmentConfig` with new type data or textures
	2) Add affixes to `EquipmentAffixManager` so they can be rolled for new equipment
	3) Add names to `EquipmentNameGenerator` for new combinations

Quick example: Blacksmith inventory generation
```gdscript
var blacksmith_items := LootManager.generate_loot_for_blacksmith()
for item in blacksmith_items:
	# `item` is Equipment, append to vendor inventory UI
	vendor_inventory.append(item)
```

Key files
- `LootManager/LootManager.gd`
- `Equipment/EquipmentGeneratorV2.gd` (wraps `EquipmentFactory`)
- `Equipment/EquipmentFactory.gd` (affix & rarity logic)
- `Quest/QuestManager.gd` (quest integration)

Patterns
- Prefer deterministic seed for loot in levels if replayability requires it.
- Prefer `EventBus` decoupling for UI spawn and analytics: `EventBus.inventory_item_added` is useful for logging and popups.