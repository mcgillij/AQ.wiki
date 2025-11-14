# EffectResource (Deep Dive)

Overview
- Purpose: `EffectResource` is the canonical composable resource for representing single combat effects (damage, heal, shields, buffs, tile effects). It follows a contract where `execute(context)` performs state mutations via `GDM`/`CombatManager` and populates `last_log_message` and `last_log_icon` for deterministic queued logging.
- Contract: Resources MUST NOT directly emit final UI/log signals; instead they fill `last_log_message` / `last_log_icon` and callers (for example `UniversalEffectCommand`) publish them to `EventBus` in queue order so logs/VFX are ordered.

Key fields & usage
- `name`: user-friendly name for the effect.
- `log_message`: optional template for combat log (see `get_formatted_log_message(vars)` for templating rules).
- `texture`: visual icon used for log icon display and VFX requests.
- `effect_type`: string indicating the effect category (damage/heal/shield/mana_gain/...)
- `effects`: Dictionary for nested data (e.g., `lifesteal_percent`, `shield_percent`, `buff_path`, etc.).
- `bypass_shields` and `force_crit`: booleans used by damage pipelines.

Templating & Logging contract
- `get_formatted_log_message(vars)` constructs a human-readable log entry.
  - It merges context-derived defaults (attacker/target/effective_target/amount) with the given `vars` argument.
  - If `log_message` is present, it uses Godot's built-in `.format(dictionary)` templating on this string.
  - Otherwise it falls back to `_generate_default_message(vars)` which maps simple `effect_type` strings to readable sentences.
- `last_log_message` and `last_log_icon` MUST be set by `execute()` (or its helper methods) to ensure the command queue can publish logs in order. This preserves event order and log coherence.

Execution flow
1. `CombatManager` (or another caller) creates a `UniversalEffectCommand` which holds a reference to an `EffectResource` and `context` (turn owner, grid cells, position, ability info, etc.).
2. `UniversalEffectCommand.execute()` calls `EffectResource.execute(context)`.
3. `EffectResource.execute(context)` does state mutations (uses `GDM.effect_manager`, `CombatManager.apply_damage_with_checks`, etc.) and updates `last_log_message` accordingly.
4. After the command finishes, the `UniversalEffectCommand` reads `last_log_message` and publishes `EventBus.publish_combat_log` with the message so log ordering is preserved across queued commands.

Effect types and important helpers
- Damage/heal: `damage`, `heal`, `damage_with_lifesteal` and `damage_with_shields` use centralized `CombatManager.apply_damage_with_checks(...)` and then use GDM to heal or grant shields.
- Channel and mana effects: `channel`, `mana_gain`, `mana_gain_formatted` modify `GDM.game_manager.mana`, emit `EventBus` events (`publish_channel_mana`, `do_mana_drain`), and request VFX where appropriate.
- Sinker / grid effects: `sinker_explosion`, `sinker_damage`, `sinker_random_tiles`, `sinker_column_clear`, `sinker_row_clear`, `sinker_v_formation` — these interact with `Grid` methods and set `context["grid_cells"]` so `CombatVisualEffectsManager` can choose accurate projection coordinates.
- `get_formatted_log_message(vars)` + `_compute_and_set_canonical_target(context)` are helper methods vital for producing localized log messages and VFX canonical targets.

VFX and canonical target
- Visual effects often need a single projection target. `EffectResource` computes a canonical grid_cell and a normalized `target_position` in screen-space by averaging the tile positions.
- `context` keys used for VFX: `grid_cells`, `grid_cell`, `position`, `target_position`, `sinker_ability`.
- Resources preserve the original sinker position for specific VFX even after multiple tile changes.

Examples
- Simple damage effect (data-only):
```
EffectResource.new().set({
  name: "Hit",
  effect_type: "damage",
  amount: 10
})
```
- Sinker explosion hooked to ability: set `effects["damage"]` and the sinker explosion will call `GDM.grid.apply_sinker_explosion` and prepare `context["grid_cells"]`.

Testing & validation
- Unit tests should validate:
  - `get_formatted_log_message()` returns the expected string for both templated and default messages.
  - `execute(context)` with `effect_type == "damage"` calls `CombatManager.apply_damage_with_checks` as expected (stubbed replacement or a test CombatManager).
  - `UniversalEffectCommand` publishes the message found in `last_log_message` after `EffectResource.execute()`.

Common pitfalls & best practices
- Do not emit `EventBus.publish_combat_log` from within `EffectResource`. The queue order will be broken and log semantics will degrade.
- Ensure `last_log_message` is set for every code path in `execute()` that should produce logs; otherwise logs will silently be omitted.
- Use `context` to provide `grid_cells` when targeting multi-tile events so visual effects choose correct targets.

Related docs
- `Documentation/combat.md` — higher-level pipeline
- `Documentation/combat_commands.md` — command queue details
- `Documentation/combat_vfx.md` — `CombatVisualEffectsManager` player for VFX

---

Mermaid sequence for `EffectResource` flow

```mermaid
sequenceDiagram
    participant CM as CombatManager
    participant Queue as CommandQueue
    participant Cmd as UniversalEffectCommand
    participant Res as EffectResource
    participant GDM
    participant VFX as CombatVisualEffectsManager

    CM->>Queue: queue_command(Cmd(Res, ctx))
    Queue->>Cmd: process
    Cmd->>Res: execute(ctx)
    Res->>GDM: apply state (damage, heal, shields)
    Res->>VFX: prepare grid_cells/target_position
    Cmd->>EventBus: publish_combat_log(Res.last_log_message)
```