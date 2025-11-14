# Tutorial

Overview
- Tutorial scenes or flows are under `res://Tutorial/`; they wire into `GameManager` or `LevelGenerator` depending on player progression.

Key files
- `Tutorial/*` (search repo for tutorial scenes)

Best practices
- Keep tutorial step states simple and checkpoint them for re-entry, don't assume one-time completion.