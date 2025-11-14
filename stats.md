Title: Stats
Path: res://Stats/
Description: Stat resources and runtime stat systems used by both players and monsters.

# Stats — Developer Deep Dive

Stats are small resources stored under `res://Stats/` and used by UI viewers and `CombatManager`. They are designed to be treated as base configuration data which is then applied to runtime instances.

## Key files & classes
- `Stats/stat.gd` — `class_name Stat` resource with metadata and description.
- `CombinedStatsAbilitiesScreen/combined_stats_abilities_screen.gd` — UI to view player stats and skills; preloads stat resources by name.
- `Combat/CombatManager.gd` or `Combatant` — runtime stat manipulation during combat or non-combat checks.

## LLM-friendly anchors
- `Stat` class fields: `stat_name`, `stat_image`, `int_or_float`, `description`.
- `CombinedStatsAbilitiesScreen.setup_stats(old_stats, modified_stats)` — updates visuals and breakdown by stat.

## Patterns & tips
- Keep stat definitions descriptive; use human-friendly names and canonical lowercased keys when used by logic.
- Avoid altering `Stat` resource runtime; use a runtime `Combatant` copy for temporary effects and buffs.