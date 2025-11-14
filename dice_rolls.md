# Dice Rolls

Overview
- There is a dice subsystem in the project: look for `Dice` nodes or dice logic in `Scripts` to run percentile and ones dice for mini-games.

Key files
- Search for nodes with signals like `roll_finished` (used by `GameManager` for percentile dice)

Integration
- Dice results route through `EventBus.dice_roll_result` which `GameManager` subscribes to for delayed evaluation.