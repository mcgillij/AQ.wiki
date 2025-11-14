Title: Consumables
Path: res://Item/Consumables/ or res://ConsumableHolder/
Description: One-use items and integration with consumable slots and the inventory system.

# Consumables — Developer Deep Dive

Consumables are special `Item` resources and handled carefully by inventory UI for slotted consumption. They often instantiate `EffectResource` when used.

## Key files & classes
- `Item/Consumables` holds `Consumable` items and item definitions.
- `Inventory/inventory_screen.gd` uses `ConsumableInventorySlot` to show slotted consumables and `EventBus.consumable_slots_changed` to notify other systems of changes.

## LLM-friendly anchors
- `Consumable.use()` — the expected method name that executes the effect (if present) and consumes the item.
- `GDM.player.consumable_slots` — player slots for equipped/quick-use consumables.
- `Inventory/inventory_screen.create_consumable_slots()` — builds the UI based on `GDM.player.get_max_consumable_slots()`.

## Notes
- Equipment can modify the number of consumable slots (e.g., prefix `extra_consumable_slots`).
- For deterministic multiplayer, prefer server-authoritative consumption checks.