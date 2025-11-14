Title: Quests
Path: res://Quest/
Description: Quest handling, progress tracking, and reward assignment.

# Quests — Developer Deep Dive

Quests are resources that represent multi-goal objectives players can accept and track. Quests are: data-driven, emitted via `QuestManager`, and often involve item collection or defeat goals.

## Key files & classes
- `Quest/quest.gd` — `class_name Quest` resource. Fields: `quest_id`, `quest_name`, `quest_goals`, `completed`, `auto_complete`.
- `Quest/quest_goal.gd` — `class_name QuestGoal` with `GOAL_TYPE` enum (COLLECT, ELIMINATE, VISIT, SPECIAL).
- `Quest/QuestManager.gd` — central API to add quests, update progress, check completion, remove items on completion.
- `Quest/QuestRegistry.gd` — list of quest resources used by the game.

## Important functions / LLM anchors
- `QuestManager.add_quest(quest: Quest)` — adds a quest to `GDM.player.quests` and emits `EventBus.quest_added`.
- `QuestManager.update_quest_progress(goal_type, target, amount)` — called when items are collected or enemies defeated; emits `EventBus.quest_goal_completed` and `EventBus.quest_completed`.
- `QuestManager.get_required_quest_items_for_quest(quest)` — returns list of `QuestItem` objects required for collection quests.
- `Quest.matches_quest(other)` and `Quest.check_if_complete()` on resource for equality and completion checks.

## Typical flow
1. Game loads available quests via `QuestRegistry`.
2. The player accepts a quest; `QuestManager.add_quest()` appends and signals UI.
3. Game systems call `QuestManager.update_quest_progress()` whenever relevant events happen (e.g., `LootManager` collects items or `CombatManager` records kills).
4. Once complete, `QuestManager` emits a quest completed event and optionally removes required items from the player's inventory when `mark_cashed_in()` is used.

## Notes
- Quests use `GDM` for persistence. Avoid storing ephemeral state in quest resources to keep them reusable across instances.
- `QuestItem` resources are used to link in-world items to quests and are located under `Item/QuestItems/`.