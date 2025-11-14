# Items

Overview
- `Item/Item.gd` is the base item definition used across the project and is referenced by `LootManager`.

Deep dive: Item schema & runtime usage
- `Item.gd` defines a minimal item resource with `name`, `item_type` (equipment, consumable, etc.) and `texture` for UI. Items are thin data carriers.

Equipment vs Consumables
- Equipment items will typically be a subclass of `Item` or be recognized by `item_type == Item.ITEM_TYPE.EQUIPMENT`, and may attach `stats` or `effects` via `Ability` or `EffectResource`.
- Consumables usually call `use()` from the Inventory or `ConsumableHolder` to trigger `EffectResource` type behavior.

Serialization & UI
- Items are saved as `Resource` references in `GDM`/`world_state` for persistence. Use `Item` uid field or `get_instance_id()` if you need a cheap key for ephemeral references.

Integration with `LootManager`
- Items are distributed by `LootManager` and `Inventory` code; `LootManager` chooses from drop tables and can use deterministic seeds for reproducible loot.

Best practices
- Keep item logic data-driven and let `Inventory` or `LootManager` handle effects — avoid having Items directly manipulate combat state.

Key files
- `Item/Item.gd`
- `LootManager/LootManager.gd`

Patterns
- Use `Item` prefabs and script overrides to add special effects or on-use behaviors. Avoid putting UI code into item classes to keep them reusable.