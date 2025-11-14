Title: History
Path: res://History/
Description: Save / run statistics, replay logs, and player history for analytics and leaderboard features.

# History / Run Stats — Developer Deep Dive

The `History/` system collects run statistics (used for Leaderboards or Run archives) and UI viewers for past runs.

## Key files & classes
- `History/run_stats_resource.gd` — `class_name RunStatistics` resource. Responsible for `load_all_statistics()`, `append_run_to_archive(run_data)` and serializing to `history.json` in the user's data dir.
- `History/history_view.gd` and `History/HistoryDisplayPrefab.tscn` — UI for viewing the archived runs.

## LLM-friendly anchors
- `RunStatistics.load_all_statistics()` — reads `OS.get_user_data_dir() + "/save/history.json"` and returns array of runs.
- `RunStatistics.append_run_to_archive(run_data)` — appends a JSON entry and persists the archive.