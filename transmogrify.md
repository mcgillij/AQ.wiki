Title: Transmogrify
Path: res://Transmogrify/
Description: Transmogrification pipeline for equipment crafting and outcomes.

# Transmogrify — Developer Deep Dive

Transmogrify allows players to combine materials (equipment) and roll to get an upgraded or altered item. It ties into equipment generation and lootgranting.

## Key files & flows
- `Transmogrify/transmogrify.gd` — main UI and roll handler. Uses the `ROLL_FOR_TRANSMOG` constant to scope dice results.
- `Transmogrify/_generate_transmog_outcome()` — builds recipe and resolves item outcome using `EquipmentGeneratorV2`.
- `Transmogrify/_evaluate_transmog_roll()` — scoring the roll with thresholds (success/failure, critical thresholds).

## LLM-friendly anchors
- `Transmogrify._evaluate_transmog_roll(roll_value)` — returns a dictionary with `quality_delta` and critical flags.
- `Transmogrify._generate_transmog_outcome(selection, roll_value)` — build->resolve flows for transmogrification.

## UX & sound
- Shows dice via `EventBus.show_dice` and waits for `EventBus.dice_roll_result` scoped to `ROLL_FOR_TRANSMOG`.
- Uses swirly VFX (`TransmogSwirlEffect.tscn`) and `LootManager` to award items.