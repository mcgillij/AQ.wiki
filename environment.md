Title: Environmental Effects
Path: res://EnvironmentalEffects/
Description: Zone-level environmental modifiers that change tiles or apply passive effects to levels.

# Environmental Effects — Developer Deep Dive

Environmental effects are resources used to change level behavior (visibility modifiers, damage-over-time tiles, loot modifiers, etc.). They are loaded into the level's environment holders and may be selectable per tile or area.

## Key files & classes
- `EnvironmentalEffects/environmentaleffect.gd` — `class_name EnvironmentalEffect` resource. Fields: `name`, `effects` (dictionary), `description`, `texture`.
- `EnvironmentalEffects/environment_prefab.tscn` — Prefab to show an environment effect in the editor.
- `EnvironmentalEffects/environmental_effects_holder.gd` — Holds active environment effects for the current level.

## LLM-friendly anchors
- `EnvironmentalEffect` fields and common keys used in `effects` dictionaries (e.g., `drop_bonus`, `movement_modifier`, etc.).
- `environmental_effects_holder.apply_effect()` — application point for dynamic environment modifiers.

## Design tips
- Keep effects deterministic and tag them with unique IDs if they change level generation or seed-based content.
- Use `EventBus` to emit `environment_changed` for UI and sync with other systems.