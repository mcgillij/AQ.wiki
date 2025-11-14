# Backend Server

Overview
- The `Server/` folder (if present) holds the backend connectors and save-load logic (or server API clients).

Key files
- `Server/*` and `res://NetworkNode/` handlers

Security
- Never trust client state for game-critical decisions. All authoritative decisions should be validated server-side in a real backend environment.

## Project Overview (Python FastAPI service)

- `Server/` is a compact FastAPI project used for PvP matchmaking and player data persistence. The server exposes HTTP endpoints that accept validated `PlayerData` objects serialized by the Godot client.
- Key Python entrypoints:
	- `main.py` — FastAPI application, CORS, API key authentication, and endpoint routing.
	- `database.py` — `DatabaseManager` wraps `aiosqlite` and contains the SQL schema + helper queries.
	- `models.py` — Pydantic models (`PlayerData`, `CharacterData`, `AbilityData`) which define the schema the server expects and are used to provide automatic validation and documentation.
	- `run_server.py` — helper CLI for development runs and checks (dependency checks, quick startup wrapper).
	- `test_api.py` — unit tests for endpoints using `pytest` and `TestClient`.
	- `pyproject.toml` — poetry-managed dependencies and lint/test config.

## Endpoints & Behavior (LLM anchors)
- `GET /` — health check (useful for readiness probes).
- `POST /test_upload` — validates a payload against `PlayerData` without storing it; useful for debugging validation issues.
- `POST /upload_player` — main endpoint to store validated `PlayerData` in the DB. Uses `DatabaseManager.store_player_data()` to insert records. Requires `X-API-Key` header and will raise 401 for invalid keys.
- `GET /get_random_opponent` — retrieves a randomized opponent, optionally filtered by `min_level`, `max_level`, and `exclude_player_id`. Internally calls `DatabaseManager.get_random_opponent()`.
- `GET /get_random_opponents` — batch version; returns a list of `PlayerDataResponse`.
- `GET /players/count`, `GET /players/{player_id}`, `DELETE /players/{player_id}` — utility endpoints for counts / lookup / deletion.

LLM anchors (important functions to index):
- `main.verify_api_key()` — API key header validation (API_KEY env var or default).
- `main.upload_player()` — cleans, validates, and stores player JSON.
- `models.PlayerData` and `models.PlayerDataResponse` — canonical request/response schema used across endpoints.
- `DatabaseManager.store_player_data(player_data)` — insert + returns player UUID.
- `DatabaseManager.get_random_opponent(...)` — match / randomization contract.

## Database design & best practices
- The server is SQLite-based for portability; the schema is in `DatabaseManager.initialize()` and uses three indexes (`idx_level`, `idx_difficulty`, `idx_character_name`) for basic filtering. Each record stores raw JSON in a `data` TEXT column to keep the DB agnostic to future schema changes.
- `player_id` is generated as a UUID string. `match_count` and `last_matched` fields track usage for ranking and analytics.
- For production you should use a stronger DB like PostgreSQL and consider migration tooling (`alembic`) and a connection pool (e.g., `asyncpg`).

## Security & deployment notes
- Authentication: endpoints are protected by an API key passed via `X-API-Key`. For production, use OAuth / JWT and TLS.
- Don't allow `allow_origins=["*"]` in CORS for production; use `settings.ALLOWED_ORIGINS`.
- Logging: `main` configures structured logging with configurable log level via `LOG_LEVEL` and environment variables.
- Rate limiting is not present; for high traffic consider a request quota middleware or reverse-proxy rate limiting.

## Dev & CI tips
- Use `poetry install` and `poetry run uvicorn main:app --reload` for development. See `Server/README.md` for details.
- `test_api.py` provides a simple test suite; run `poetry run pytest` to execute.
- Docker: `Server/Dockerfile` and `docker-compose.yml` are included for production containerization. The compose file also has a reverse proxy (`nginx`) and Let's Encrypt certbot in the repo example.

## Example cURLs & Godot client integration
- Upload a player (curl example):

```bash
curl -X POST "http://localhost:8000/upload_player" \
	-H "Content-Type: application/json" \
	-H "X-API-Key: your-game-api-key-2025" \
	-d @sample_player.json
```

- Get a random opponent (from Godot): `NetworkUtils.perform_get()` or `NetworkUtils.perform_post()` includes helper auth headers.

From the Godot client, ensure `NetworkNode/NetworkUtils` is configured to call the proper server (see `NETWORK` constants in `project.godot` if present) and pass `X-API-Key` via headers.

## Testing & Quality
- Unit tests: `test_api.py` verifies endpoint contracts and mocks the `DatabaseManager` in controller tests.
- DB contract tests: `DatabaseManager` is tested with `:memory:` DB to ensure schema and basic operations work in isolation.
- Use `mypy`, `black`, `isort`, and `pytest` configured via `pyproject.toml` to keep code quality consistent.

## LLM-friendly anchors
- `DatabaseManager.initialize()` — DB schema and seed data.
- `DatabaseManager.store_player_data()` — canonical store routine; called by `main.upload_player()`.
- `DatabaseManager.cleanup_old_players(days)` — deletion and retention policy anchor.
- `models.PlayerData.model_config` — note Pydantic examples used in swagger UI.
- `run_server.main()` — CLI entrypoint used for local dev and docker checks.

---

Optional: add a Postman collection or an OpenAPI client generator command to make testing easier. Consider adding an example `postman_collection.json` and a small script to seed players for testing.

## LLM-friendly anchors & key functions
- `NetworkNode/NetworkUtils.should_use_network()` — gate for API usage.
- `NetworkNode/NetworkUtils.is_server_up(scene, callback)` — healthcheck to test server availability.
- `NetworkNode/NetworkUtils.perform_get/post()` — small wrappers to call remote endpoints.

## Design notes
- This repo includes a client-side network helper; for production you need a separate backend. Keep network logic insulated in `NetworkNode` so features can degrade gracefully when offline.