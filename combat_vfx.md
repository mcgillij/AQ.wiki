# Combat Visual Effects (VFX)

Overview
- `CombatVisualEffectsManager` is the canonical manager to register and play both shader and scene-based VFX for combat and ability events. It listens to `EventBus.ability_visual_effect_requested` and plays registered effects.

Key parts
- `register_ability_visual_effect(res)` — register an `AbilityVisualEffect` resource or dictionary.
- `play_effect(effect_name, params)` — play a registered effect with `params` (e.g., `grid_cells`, `target_position`, `duration`). Returns a handle.
- `overlay_fade_in` / `overlay_fade_out` — screen overlay helpers for burst screen tints.

Integration signals
- `EventBus.ability_visual_effect_requested(effect_name, params)` — use this signal to request an effect from the ability or grid.
- `EventBus.ability_preview_requested` — used for UI previews of abilities (you may also show FX for previews).

Common params
- `grid_cells` — Array of Vector2 grid cells, used to auto-generate positions for shader effects.
- `grid_cell` — single grid cell
- `target_position` — normalized Vector2 (0..1 within viewport) for shader-targeted position
- `duration` — seconds for automatic removal

See `Documentation/effect_resource.md` for the canonical `EffectResource` usage and how `grid_cells` / `grid_cell` / `target_position` are populated by effect resources to enable accurate projection.

Optimization patterns
- Reuse overlays via `_vfx_overlays` pool to reduce node churn.
- Prefer `shader` type effects for cheap overlays; use `scene` type for complex 3D/2D scenes.
- Preload `AbilityVisualEffect` with `preload_effects([...])` during combat initialization to avoid first-frame hitches.

LLM Anchors
- `CombatVisualEffectsManager.register_ability_visual_effect()` — registers VFX definitions and shader params
- `CombatVisualEffectsManager.play_effect()` — entrypoint for playing an effect
- `AbilityVisualEffect.tres` — resource used by many ability VFX references

Example: request a channel effect with golden color
```gdscript
EventBus.ability_visual_effect_requested.emit("channel_filter", {"target_position": Vector2(0.5, 0.3), "duration": 1.2})
```

Where to add new effects
- Put reusable Effect resources under `res://Abilities/Resources/vfx/` so `CombatVisualEffectsManager._attempt_auto_registration` can find them by name.
- For one-off scene effects, pass a scene `PackedScene` to `register_ability_visual_effect` (manager will store it and instantiate at `play_effect`).

Testing
- Use `CombatVisualEffectsManager.get_vfx_status()` to assert that active/available overlays do not exceed `MAX_OVERLAYS` under a VFX stress test.
- Add `preload_effects` call in `LevelGenerator` or combat setup to avoid hitches.