Title: Equipment
Path: res://Equipment/
Description: Equipment generation, prefix/suffix affixes, inventory integration, and Transmogrify interaction.

# Equipment — Developer Deep Dive

Equipment is the primary equipable items for characters; they may modify stats and grant passive or active abilities. `EquipmentGeneratorV2` and `EquipmentAffixManager` handle procedural generation.

## Key files & classes
- `Equipment/Equipment.gd` — core equipment resource and fields (type, rarity, effects, gold_value).
- `Equipment/EquipmentGeneratorV2.gd` — generator produces items with rarity and affixes.
- `Equipment/EquipmentAffixManager.gd` — manages prefixes/suffixes and metadata; includes `prefixes.json` and `suffixes.json` for generation.
- Inventory & UI integration:
	- `Inventory/inventory_screen.gd`
	- `Equipment/EquipmentInventorySlot.gd`

## LLM-friendly anchors
- `EquipmentGeneratorV2.generate_equipment(rarity)` — create a resource for the RNG rarity; used in `Transmogrify`.
- `EquipmentFactory.create_equipment_with_luck(luck: float)` — influences affix rarity and generation probability.
- `EquipmentFactory.create_equipment(desired_rarity, equipment_type)` — main entrypoint used by `EquipmentGeneratorV2`.

Key methods (developer anchors)
- `EquipmentGeneratorV2.generate_loot_for_blacksmith(luck)` — endpoint used by `LootManager` to populate blacksmith inventory.
- `EquipmentGeneratorV2.generate_loot_for_victory(luck)` — endpoint used for victory drops; usually returned by `LootManager.generate_loot_for_victory()`.
- `Equipment.affects` / `Equipment.effects` — apply binding between equipment and `Character` runtime via the `Buff` system.

## Transmogrify & equipment
- Transmogrify uses `EquipmentGeneratorV2` in `Transmogrify/transmogrify.gd` to create new equipment outcomes based on input materials and roll results.

## Best Practices
- Seed equipment generation for deterministic outcomes; use `GDM` or seeded RNG for reproducible item generation in tests.