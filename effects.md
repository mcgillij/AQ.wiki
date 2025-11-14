# Effects

Overview
- Effects are implemented as resources and used by abilities and other code paths.
- `EffectResource` provides a consistent API to trigger visual effects and game logic like damage.

Deep dive: `EffectResource` & command queue
- `EffectResource` (see `res://Scripts/Combat/EffectResource.gd`) is the canonical way to implement effect logic (damage, heal, shields, sinker effects). It exposes `execute(context)` which contains logic performed by the command and populates `last_log_message` used later by `CombatManager`.
- `UniversalEffectCommand` wraps `EffectResource` for queuing: `CombatManager.apply_effect_resource(effect_path, amount, context)` calls `UniversalEffectCommand.new()` and enqueues it into `command_queue`. The `CombatManager` `process_queue()` ensures logs and effects are deterministic and serialized.

Example effect resource: `DamageOverTime.tres`
- Located at `res://Effects/DamageOverTime.tres` — check that file to see `effect_type` and `amount` used by `EffectResource.execute`.

Sequence of an EffectResource

```mermaid
sequenceDiagram
	actor CombatManager
	CombatManager->>UniversalEffectCommand: queue resource
	UniversalEffectCommand->>EffectResource: execute(context)
	EffectResource->>CombatManager: call apply_damage_with_checks
	CombatManager->>EventBus: publish_damage / do_mana_drain
	UniversalEffectCommand->>EventBus: publish_combat_log
```

VFX & context
- Effect resources should be given context with `grid_cells` (list of grid coords), `ability`, and `is_player_turn` so they can compute `target_position` for VFX. Use `EffectResource._compute_and_set_canonical_target()` to handle normalization.

How to author a new effect resource
1. Create a `.tres` resource and set `script_class = EffectResource` pointing to `res://Scripts/Combat/EffectResource.gd`.
2. Override or craft `execute(context)` behavior using the existing helpers (e.g., `CombatManager.apply_damage_with_checks`, `CombatManager.apply_buff_to_player`, `EventBus` events).
3. Use `last_log_message` and `last_log_icon` to set the combat log; avoid emitting logs directly from the resource.

Testing & telemetry
- To check ordering and log flows, add test resources and run `CombatManager.process_queue()` in a controlled test environment; ensure `last_log_message` is non-empty for commands that should produce logs.

Key files
- `Scripts/EffectResource.gd` or similar resource types (search for EffectResource)

VFX Tips
- For high-frequency effects, create pooled scene instances (see `grid_optimizations.md`).
- Use `EffectResource.execute(context)` to keep logic centralized.

Indexing
- Add short metadata for `EffectResource` and common effect names.