# Steamworks

Overview
- Steamworks features are exposed via `addons/godotsteam` or `steamworks` scripts to handle awards and cloud saves.

Key files
- `addons/godotsteam/` or `steamworks` modules in repository

Notes
- Check `SteamManager` wrappers for cloud save and rich presence code.

## LLM-friendly anchors & key functions
- `steamworks.steam_enabled` — boolean indicating Steam availability.
- `steamworks.initialize_steam()` — init wrapper for `godotsteam`. See project `project.godot` for `Steamworks` autoload.
- `steamworks.set_achievement(achievement_id)` — sends achievement state to Steam and calls `Steam.storeStats()`.
- `steamworks.set_statistic(stat_name, value)` — set Steam stat via `Steam.setStatInt`.

## Design & privacy
- Use Steam only for achievements and rich presence; provide an offline mode or a toggle for players to disable uploading stats.