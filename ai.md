# AI (VS Mode)

This page contains the VS Mode AI deep dive — acquisition of board state, off-thread AI invocation, and examples of selectors.

Core files
- `MonsterAI/MonsterAI.gd` - framework and helpers. Use `affinity_to_colors()` and helper `copy_array()`.
- `MonsterAI/RandomSelector.gd`, `SentientSelector.gd`, `BomberSelector.gd`, `SelfAwareSelector.gd` - different strategies.

Threading & Grid interaction
- `Grid.gd._start_enemy_ai_thread()` serializes a lightweight `board_state` array and `available_moves` then spawns a new `Thread` that runs `_enemy_ai_thread_func()` to compute a move in background.
- The thread calls `GDM.monster_to_fight.ai.pick_move(available_moves, board_state, ai_data)` and `call_deferred` back to the main thread with the result.
- Main thread: `_on_enemy_ai_thread_done()` sets `pending_enemy_move` and `ai_move_ready = true`. `_on_enemy_move_timer_timeout()` waits for thread completion and then validates the move before executing.

pick_move contract
- Signature: pick_move(monster_moves: Array, board_state: Array, ai_data: Dictionary) -> Dictionary | null
- `monster_moves` -> list of {x:int, y:int, direction:Vector2} candidate moves.
- `board_state` -> 2D array using `MonsterAI.copy_array()` semantics. Each entry can be string ("red:color_bomb"), object or null. The tile's color and bomb type can be accessed with `MonsterAI.get_color()` and `MonsterAI.get_bomb_type()`.
- `ai_data` -> contains `affinity_colors` and any prefetched helper data. Monster `pick_move` implementations may read AI-config values from `ai_data`.

Add a new selector
1. Create a new script in `MonsterAI/` that extends `MoveSelector`.
2. Implement `pick_move()` returning a move dictionary or `null`.
3. Optionally set `next_selector` to fallback.

Testing & fallback
- Provide a `RandomSelector` fallback to avoid `null` moves. If `pick_move` returns `{}` or `null`, Grid will call fallback selectors or end the turn.
- Validate the move on the main thread with `_is_move_still_valid()` before executing to avoid race conditions with board state changes.

Examples & patterns
- `SentientSelector` tries to pick affinity-based matches first, then largest matches, and then falls back.
- `BomberSelector` focuses on bomb-creation and activation, returning `color_bomb` moves first.

Design notes
- Keep pick_move CPU inexpensive; heavy simulation of many hypothetical board states can increase latency. Use the thread offloading approach to allow complex thoughts without stalling the main game loop.

LLM & indexing tips
- Index pick_move signature, `MonsterAI.*` helpers, and the thread call sites in `Grid._start_enemy_ai_thread()` so models can spot how to hook new selectors.