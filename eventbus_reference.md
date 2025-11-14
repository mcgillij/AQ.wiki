# EventBus Reference

Overview
- `EventBus.gd` is the central signal bus. Avoid adding ad-hoc global variables; prefer EventBus signals for cross-system communication. This page lists each signal with the canonical payload and typical publishers / subscribers.

Signal table

Below is a consolidated table generated from repository usages (`.emit`, `.connect`, `.is_connected`) to help developers find who emits a signal and who listens for it.

| Signal | Signature | Publishers (files) | Subscribers (files) | Used? | Usage count | Notes |
|---|---|---|---|---:|---:|---|
| `ability_visual_effect_requested` | `(effect_name: String, params: Dictionary)` | `Scripts/Combat/EffectResource.gd`, `Abilities/Ability.gd`, `Buffs/Resources/Berzerk.gd` | `Scripts/Combat/CombatVisualEffectsManager.gd` | Yes | 4 | Used to request screen-space or shader VFX for abilities/effects. |
| `publish_combat_log` | `(message: String)` | `Scripts/Combat/UniversalEffectCommand.gd`, `Scripts/Grid.gd`, `Scripts/Combat/CombatLogBus.gd`, `Buffs/*.gd`, `Scripts/GameManager.gd`, `Item/Consumables/Consumable.gd` | `Scripts/Combat/combat_log.gd`, `Scripts/Combat/CombatLogBus.gd` | Yes | 33 | Centralized combat log; prefer emitting structured events (publish_damage) and let `CombatLogBus` create final messages when possible. |
| `publish_combat_log_with_icon` | `(message: String, icon: Texture2D)` | `Scripts/Grid.gd`, `Scripts/Combat/UniversalEffectCommand.gd`, `Scripts/Combat/CombatLogBus.gd` | `Scripts/Combat/combat_log.gd` | Yes | 6 | Variant with icon for UI. |
| `publish_damage` | `(damage: int, reason: String, is_player: bool)` | `Scripts/Combat/CombatManager.gd`, `Scripts/Grid.gd` | `Scripts/Combat/CombatLogBus.gd` | Yes | 9 | Emitted for damage events to drive logs and VFX. |
| `publish_bypass_damage` | `(damage: int, _reason: String)` | `Scripts/Combat/CombatManager.gd` | `Scripts/Combat/CombatLogBus.gd` | Yes | 5 | Used when damage bypasses shields; UI may listen. |
| `publish_bonus_damage` | `(ability: Ability, effect: int)` | `Scripts/Combat/CombatManager.gd` | `Scripts/Combat/combat_log.gd` | Yes | 2 | For ability-specific bonus damage events. |
| `publish_crit` | `()` | `Scripts/Combat/CombatManager.gd` | `Scripts/Combat/floating_damage_numbers.gd`, `Scripts/Combat/CombatLogBus.gd` | Yes | 3 | Simple notification when a crit occurs. |
| `publish_evasion` | `(player_turn: bool)` | `Scripts/Combat/CombatManager.gd` | `Scripts/Combat/CombatManager.gd` (connect), `Scripts/top_ui2.gd` (connect) | Yes | 3 | Used to flag evasion UI/VFX. |
| `publish_damage_resist` | `(amount: int)` | `Scripts/Combat/CombatManager.gd` | `Scripts/Combat/CombatLogBus.gd` | Yes | 2 | Damage resisted notifications. |
| `publish_lifesteal` | `(amount: int, owner_is_player: bool)` | `Scripts/Combat/CombatManager.gd` | `Scripts/top_ui2.gd` (connect to lifesteal handler), `Scripts/Combat/CombatLogBus.gd` | Yes | 3 | Report lifesteal amounts for UI/VFX. |
| `publish_monster_used_ability` | `(ability: Ability)` | `Scripts/Combat/CombatManager.gd` | `Scripts/Combat/combat_log.gd` | Yes | 2 | Triggered when monster uses an ability. |
| `publish_tenacity_reduction` | `(amount: int)` | `Scripts/Combat/CombatManager.gd` | (subscribers not explicit) | Yes | 2 | Tenacity/stat-related notifications. |
| `do_player_regenerate` / `do_monster_regenerate` | `(amount: int)` | `Scripts/Combat/EffectResource.gd`, `Buffs/Buff.gd`, `Buffs/Resources/*` | `Scripts/top_ui2.gd` (connect: `_on_player_heal`, `_on_monster_heal`), UI components | Yes | 5 | Direct regeneration notification for UI/shimmer. |
| `do_player_gain_shields` / `do_monster_gain_shields` | `(amount: int, ability_texture: Texture2D, target_name: String)` | `Scripts/Combat/EffectResource.gd`, `Buffs/Buff.gd`, `Buffs/Resources/*` | `CombatantPrefab/CombatantPrefab.gd` may react via VFX handlers | Yes | 6 | Shield gain events for VFX/UI. |
| `do_player_gain_mana` / `do_monster_gain_mana` | `(mana_dict: Dictionary)` | `Scripts/Combat/EffectResource.gd`, `Scripts/Combat/CombatManager.gd` | `Scripts/top_ui2.gd` (update handlers) | Yes | 3 | Used alongside `update_mana`. |
| `update_mana` | `(mana_dict: Dictionary)` | `Scripts/Combat/EffectResource.gd`, `Scripts/Combat/CombatManager.gd`, `Scripts/GameManager.gd` | `Scripts/top_ui2.gd` (connect `_on_game_manager_2_update_mana`) | Yes | 7 | Updates UI mana bars. |
| `publish_mana_drain` / `do_mana_drain` | `(mana: Dictionary)` | `Scripts/Combat/EffectResource.gd`, `Scripts/Combat/CombatManager.gd` | `Scripts/top_ui2.gd` (do_mana_drain handler) | Yes | 3 | Mana drain and UI updates. |
| `publish_channel_mana` / `do_channel_mana` | `(mana: Dictionary, color: String, owner_is_player: bool, added: int)` / `(mana_dict: Dictionary, owner_is_player: bool)` | `Scripts/Combat/EffectResource.gd`, `Scripts/Combat/CombatManager.gd` | `Scripts/top_ui2.gd` (connect `_channel_mana`), `Scripts/top_ui2.gd` (do_channel_mana) | Yes | 1 | Channeling mechanics, used to animate mana transfer VFX. |
| `ability_preview_requested` / `ability_preview_cleared` | `(ability: Ability)` / `()` | `CombinedStatsAbilitiesScreen/*` (UI) | `Scripts/Grid.gd` (ability preview hookup), VFX manager | Yes | 7 | UI-driven ability previews; Grid listens to render preview. |
| `ability_hover` / `ability_unhover` | `(ability: Ability)` / `()` | UI code (CombinedStatsAbilitiesScreen) | UI prefabs (ability preview widgets) | Yes | 2 | Hover interactions for ability lists. |
| `trigger_roll` | `(level_name: String)` | `SkillCheck/SkillCheckLogic.gd`, `Transmogrify/transmogrify.gd`, `LootManager/roll_for_loot_panel.gd` | `DiceRoller3D/dice10.gd` (connect), `SkillCheck` logic (connect) | Yes | 5 | 3D dice trigger for skill checks and transmogrify flows. |
| `dice_roll_result` | `(result: int)` | `Scripts/GameManager.gd`, `Scripts/vs_mode_level_select/level_select2.gd` | `SkillCheck/SkillCheckLogic.gd` (connect), `LootManager/roll_for_loot_panel.gd` | Yes | 7 | Dice result broadcast for skill checks and loot. |
| `show_dice` / `hide_dice` | `()` | `SkillCheck/*`, `Transmogrify/*`, `LootManager/*` | `SkillCheck/SkillCheckLogic.gd`, `Transmogrify/transmogrify.gd`, UI viewports (connect) | Yes | 13 | Show/hide dice UI. |
| `consumable_clicked` / `consumable_used` / `consumable_slots_changed` | `(c: Consumable)` / `(consumable: Consumable)` / `()` | Inventory/Consumable UI (`Item/Consumables/*`) | `Inventory` and UI panels (`inventory_grid.gd`, `inventory_screen.gd`) | Yes | 8 | Inventory & consumable lifecycle events. |
| `equipment_added` / `consumable_added` / `inventory_item_added` / `inventory_changed` | `(equipment: Equipment)` / `(consumable: Consumable)` / `(item: Item)` / `()` | `LootManager/LootManager.gd`, `Item/InventorySlot.gd`, `Transmogrify/transmogrify.gd` | `MenuPanel/menu_panel.gd` (connect handlers), `NotificationManager.gd`, `Equipment/equipment_panel.gd`, UI grids | Yes | 37 | Inventory updates for UI and notifications. |
| `quest_added` / `quest_completed` / `quest_goal_completed` | `(quest)` / `(quest)` / `(quest, goal)` | `WorldMap` code, quest systems | `WorldMap/world_map.gd`, `MenuPanel/menu_panel.gd`, `NotificationManager.gd` | Yes | 28 | Global quest lifecycle events. |
| `ascension_triggered` | `(world_id: String)` | `WorldMap/WorldState.gd` (call_deferred emit) | `WorldMap/world_map.gd` (connect) | Yes | 1 | World ascension flow. |
| `combat_notification` | `(message_type: CombatNotification.message_type, custom_message: String)` | `Scripts/Grid.gd`, `Scripts/Grid.gd` (match detection) | `BattleNotificationScreen/combat_notifications.gd` | Yes | 6 | UI battle toast messages (bombs, combos, etc.). |
| `sinker_destroyed` / `publish_sinker_damage` | `(sinker_owner: Piece.OWNER, sinker_type: Ability)` / `(damage: int, reason: String, sinker_owner: Piece.OWNER)` | `Scripts/Grid.gd` | `Scripts/Combat/CombatManager.gd` (may react), UI | Yes | 3 | Sinker/tile destruction events used to trigger sinker abilities/effects. |
| `trigger_refill` / `start_of_player_turn` / `start_of_monster_turn` | `()` | `Scripts/TurnManager.gd` (emit), grid flows | `Scripts/Grid.gd` (connect), `booster_manager.gd`, `top_ui2.gd` | Yes | 21 | Turn lifecycle and refill triggers for Normal/Vs modes. |
| `monster_request_tile_move` | `()` | (grid/AI emit) | `Scripts/Grid.gd` (connect to start enemy AI) | Yes | 2 | AI movement requests for enemy pieces. |
| `play_sound_for_booster` / `gain_gold` / `roll_won` / `roll_lost` | `( )` / `( )` / `( )` / `( )` | `CombatManager.gd`, `LootManager/LootManager.gd`, `LootManager/roll_for_loot_panel.gd` | `Scripts/sound_manager.gd` (connects for SFX), `you_win2.gd` (loot results) | Yes | 16 | Audio and loot roll signals. |
| `player_add_buff` / `player_remove_buff` / `player_update_buff_bar` / `player_publish_buff_expire` | `(buff: Buff)` / `(buff: Buff)` / `()` / `(buff: Buff)` | `Buffs/*` (buff application code) | `Scripts/buff_bar.gd` (connects), UI components | Yes | 24 | Buff lifecycle updates for UI. |
| `monster_add_buff` / `monster_remove_buff` / `monster_update_buff_bar` / `monster_publish_buff_expire` | `(buff: Buff)` / `(buff: Buff)` / `()` / `(buff: Buff)` | `Buffs/*` | `Scripts/buff_bar.gd`, combat UI | Yes | 24 | Monster buff lifecycle. |

## Signal usage summary

Below is a quick, auto-generated summary describing whether a signal is currently used in the repository (as of the last scan in this document). This helps triage which signals are safe to deprecate or prune.

| Signal | Used? | Notes |
|---|---:|---|
| `do_craze_trigger` | No | Not found in repo — can be pruned if unused intentionally.
| `do_radiance_booster` | No | Not used in repo.
| `player_data_uploaded` | No | PvP upload success hook; not referenced in repo.
| `player_data_upload_failed` | No | PvP upload failure hook; not referenced.
| `opponent_downloaded` | No | Opponent finalization; not used.
| `opponent_download_failed` | No | Opponent download failure; not used.
| `publish_damage_over_time` | No | Never emitted — replace / remove if dead code.
| `debug_log` | No | Not used in repo; a convenient dev helper but unused.

> Note: "Used?" is determined by searching for `EventBus.<signal>` across the repo (calls to `.emit`, `.connect`, `.is_connected`, `.disconnect`). A small number of uses may not be detected if they are performed with string names (e.g., `EventBus.is_connected("publish_combat_log", ...)`), or via reflection; search for `EventBus.is_connected("<signal>"` separately to confirm.