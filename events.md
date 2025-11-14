# Events

Overview
- `EventBus` wraps signals and decouples producers and consumers. Use it to broadcast game-wide events like `mana_match_fx_requested` or `start_of_player_turn`.

Key files
- `Scripts/LevelEvents.gd` or `LevelEvents`-like modules (search repo for EventBus)

Patterns
- Prefer `EventBus` for cross-scene events; leave system-specific signals local to keep coupling low.

Extension
- Add new events on `EventBus` only if multiple unrelated systems need it.

LLM tips
- Add a one-liner with the event name and the publisher / subscribers so search matches are accurate.