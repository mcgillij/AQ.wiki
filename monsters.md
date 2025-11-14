# Monsters

Overview
- Monsters are defined as resource `res://Monsters/monster.gd` and used during VS Mode.
- Contains stats, abilities, and optionally an `ai_type` handled by `MonsterAI`.

Key files
- `Monsters/monster.gd` (Monster_Resource)
- `MonsterAI/MonsterAI.gd` (AI selectors and strategy)
- `Scripts/Combat/CombatManager.gd` for combat interactions

Monster Lifecycle & AI
- Monster resources are `Monster_Resource` files in `res://Monsters/`. They contain `abilities`, `ai_type`, and `stats`.
- The `LevelGenerator` will pick a `Monster_Resource` and `AscensionHelper` can modify it at generation time.
- Monsters are created in `GameManager.create_mob()` which sets up `VFX` manager registration and initializes their `MonsterAI` selector.

AI and Move Selection (VS Mode only)
- Monsters use `MonsterAI` classes (e.g., `RandomSelector`, `SentientSelector`, `BomberSelector`, `SelfAwareSelector`) to pick a tile movement during monster turns.
- Grid-based AI flow:
	1. `EventBus.monster_request_tile_move` triggers `Grid._start_enemy_ai_thread()` to start the AI off-thread.
 2. Grid serializes a small `board_state` and `available_moves`, then starts `_enemy_ai_thread_func()`.
 3. Monster AI `pick_move(available_moves, board_state, ai_data)` returns a single `move` dictionary `{x, y, direction}`.
 4. Grid validates the move with `_is_move_still_valid()` and executes it by `swap_pieces(x,y,direction)`.

AI selector chaining
- Move selectors chain by setting `next_selector` field (see `MoveSelector` parent class). For example, `SentientSelector` delegates fallback to `RandomSelector` or other selectors.
- To add a new monster AI strategy:
	1. Create a new MoveSelector that extends `MoveSelector` and implements `pick_move()`.
	2. Register it on a monster resource by setting `monster.ai_type` and set `next_selector` as a fallback.

Tips for designing AI
- Keep heavy computations off the main thread (as the current design shows) and keep board snapshot small. Use `MonsterAI.copy_array()` to duplicate a board for local simulation.
- Return `null` or `{}` if no move is chosen.

Combat integration
- `CombatManager` listens for ability use and VFX triggers from monsters. `EventBus` is used to decouple animation and log rendering.

Patterns
- Use data-driven resources for monster definition; use `MonsterAI` selectors to pick a move or ability.

Integration
- `GameManager.create_mob()` instantiates monsters for VS matches.