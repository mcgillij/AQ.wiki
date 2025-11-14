# Buffs

Overview
- `BuffManager` keeps track of buffs on both player and monster sides and exposes APIs to add, update, and clear combat buffs.

Deep-dive: `BuffManager` & Buff lifecycle
- `BuffManager` stores active buffs in `active_buffs` keyed by instance_id and exposes `add_buff`, `add_combat_only_buff`, `process_turn`, `notify_damage_taken`, `clear_combat_only_buffs` and `remove_buff`.

Buff lifecycle
- `add_buff` duplicates the `Buff` resource and sets `owner_type` to the manager meta (`player` or `monster`). Buff is activated via `buff.activate()` and queued via `active_buffs`.
- `process_turn` is called each item's owner turn and runs `buff.apply_per_turn_effects()`, decrementing `duration_left` and removing expired buffs. `BuffManager` emits `player_update_buff_bar` or `monster_update_buff_bar` to update UI.

VFX & signal contract
- Buff changes and expiry are signaled through EventBus: `player_add_buff`, `player_remove_buff`, `player_update_buff_bar`. Register listeners to display buff icons on the player/monster bars.
- `Buff.on_damage_taken(amount)` and `Buff.on_evasion()` are hooks to react to combat events.

Best practices
- Treat buff `activate()` and `on_expire()` as idempotent. When testing, use `add_combat_only_buff` for temporary debug buffs that auto-clear after combat.

Debugging
- Adding `print` logs inside `Buff.activate()` is often useful when confirming buff stacking order. Use `GDM.debug` or `EventBus` to capture buff lifecycle events.

Key files
- `Scripts/Combat/BuffManager.gd`
- Buff resources found under `Abilities/` or `Effects/`

Patterns
- Buffs are added as short-lived effects and cleared after combat or upon reset; use `add_combat_only_buff` for transient buffs.

Best practices
- Keep buff operations idempotent to avoid duplicate buff stacking unless explicitly allowed.