# Grid Deep Dive

This document is meant primarily for developer onboarding and LLM indexing; it walks step-by-step through the Normal Mode `Grid` pipeline with cross references to `GridUtils.gd` and how `GameManager.gd` interacts with the grid.

## Table of contents
- Match flow overview
- Key files and responsibilities
- Match detection & grouping (GridUtils)
- Bomb creation algorithm
- Collapse & refilling (timers and pitfalls)
- Sinker mechanics (spawn & bottom triggers)
- Signals & event hooks for VFX & UI
- Hooks for tests and extension points

---

## Match flow overview (player-driven)
- Player calls `Grid.touch_input()` -> `Grid.swap_pieces()` -> this performs a swap (and records via `player_moves.store_move_info()`).
- `Grid.find_matches()` is called to see if the move created matches. It populates `current_matches` and starts `$destroy_timer`.
- `$destroy_timer` triggers `destroy_matched()` which marks pieces, spawns effects via `make_effect()` and `animated_explosion`, and calls `emit_signal("update_score", streak)`.
- After `destroy_matched()` `collapse_columns()` is scheduled via `$collapse_timer`. `collapse_columns()` compacts the grid by moving pieces down using `piece.move(GDM.grid.grid_to_pixel(i, write_pos))`.
- If matches remain, chaining continues; else, `$refill_timer` is started to fill empty spaces with `refill_columns()`.

This flow enforces a deterministic, timer-driven sequence that avoids heavy single-frame computations by spacing the work across timers.

---

## Key files & responsibilities
- `Grid.gd`: Implements the gameplay rules — swapping, matching, destruction, collapsing, refill, and goal & score management. Also has VS-mode specific hooks and sinker logic.
- `GridUtils.gd`: Helper utilities used by `Grid` — grid coordinate conversion, `match_at()`, match grouping, sequence detection, bomb rules (`simulate_bomb_creation()`), `get_random_positions()` for effect spawns, and `Moves` object for storing swap history.
- `GameManager.gd`: Orchestrates turn flow (VS), score/counter updates, checks `check_game_win()` and manages `turn_manager` for player/monster flow. In Normal Mode it's primarily invoked for `check_game_win()` and `update_counter()`.

---

## Match detection & grouping (GridUtils)
- `GridUtils.match_at()` is called from spawn logic to pick non-instant-match tiles during refills and spawning. It's a simple local look-ahead function to avoid accidental matches.
- `Grid.find_matches()` performs full board scans and collects matches into `current_matches`. It has separate horizontal and vertical passes with `while` loops to group matches efficiently and short-circuits queries when `query=true` to check existence.
- `GridUtils.group_contiguous_matches()` takes flat matches (list of coordinates) and clusters them into contiguous groups using BFS; this is used to determine bomb creation, chaining, and L/T shapes.

Best practice: If you need to tune performance, convert frequently-allocated arrays to `Packed*Array` or reuse arrays with `clear()` to avoid GC spikes.

---

## Bomb creation algorithm
- Bombs are created in `Grid.make_bomb()` (invoked via `process_match_group_for_bombs()` in `Grid.gd`). `GridUtils.get_longest_sequence_length()` and `GridUtils.has_intersection()` are used to decide bomb type.
- Bomb priority logic (GridUtils.simulate_bomb_creation, Grid.gd logic):
  - If a sequence of >=5 in any direction → `COLOR` bomb
  - If intersection (L/T) → `ADJACENT` bomb
  - If sequence of >=4 in column → `COLUMN` bomb
  - If sequence of >=4 in row → `ROW` bomb

- When the bomb position is ambiguous, the algorithm picks the intersection, or the moved tile's destination, or the moved tile's source as fallback. The last fallback is the center of the sorted match group.

Tip: `GridUtils.simulate_bomb_creation()` is used in tests and can be used by designers to preview bomb placement when creating levels.

---

## Collapse & refilling (timers and pitfalls)
- Collapse works column-by-column with a read/write pointer (`read_pos` and `write_pos`). The algorithm respects `obstacle_manager.restricted_fill()` which keeps some cells permanently blocked.
- `Grid.collapse_columns()` calls `_perform_collapse()` and repeats until sinkers are matched. Collapses lead to `$refill_timer` logic.

Pitfalls:
- Collapsing and refilling in the same frame could create a micro-stutter; the timers are used explicitly to defer actions to the next frames and hide computational cost.
- Avoid doing heavy `for` loops in `_process()` and instead rely on timers or segmented async flows.

Design choice: collapse is iterative to accommodate sinkers and cascading matches; the pipeline is built to let the player perceive chaining and score accordingly before final board stability is determined.

---

## Sinker mechanics
- Sinker pieces exist in the grid and only trigger when they reach the bottom of the board (y=0). `Grid.find_and_match_sinkers_at_bottom()` is called during collapse; on hitting bottom it triggers ability or damage effects.
- When a sinker triggers, it calls `emit_signal("sinker_destroyed", owner, type)`, and if available, `ability.trigger_visual_effects("on_sinker_bottom", context)` is called. The `EffectResource` system is used to apply sinker effects.

Sequence (sinkers -> effect -> visuals)
```mermaid
sequenceDiagram
  participant Grid
  participant GDM
  participant Effect as EffectResource
  participant VFX
  Grid->>Effect: call apply_sinker_explosion(context)
  Effect->>GDM: apply damage/heal/shields via CombatManager
  Effect->>VFX: set context["grid_cells"] for projection
  Effect-->>Grid: return result (tiles destroyed)
  VFX->>EventBus: ability_visual_effect_requested("...", params)
```

Make sure sinker spawning is balanced: `spawn_sinkers()` uses available columns and can be forced to overwrite top-row pieces (VS mode) or fail if no columns are valid.

---

## Signals & EventBus hooks for VFX/UI
- `Grid` emits signals used by other modules:
  - `update_score` — scoring increment for matches
  - `update_counter` — match counter used by `GameManager`
  - `check_goal` — goal updates
  - `update_mana` — used by VS mode's `ManaMatchVFXController`
  - `play_sound`, `play_bomb_sound`, `play_sinker_sound` — SFX triggers
  - `place_camera`, `camera_effect` — camera zooms/shakes

- EventBus (global event emitter) is used to decouple VFX & UI from Grid code. For example:
  - `EventBus.mana_match_fx_requested` includes `match_fx_tiles` which the `ManaMatchVFXController` uses to animate tiles to a UI mana pool.
  - `EventBus.ability_preview_requested` / `ability_preview_cleared` is used to preview ability effects. These are not part of Normal Mode core flow but VS Mode uses them.

Best practice: keep `Grid` decoupled from animation details. Use signals to let `VFXManager` or `GameManager` decide how to present UI feedback.

---

## GameManager integration (Normal Mode)

The `Grid` communicates with `GameManager` through a few key signals and functions in Normal Mode. These are the main touchpoints:

- `emit_signal("update_score", streak)` — listened to by `GameManager` in `_on_grid_update_score()` where it updates `scoreboard.score` and emits `set_score_info`.
- `emit_signal("update_counter", streak)` — `GameManager` listens via `_on_grid_update_counter()` which uses `update_counter()` to decrement the move counter, display UI changes, and call `check_game_win()`.
- `emit_signal("check_goal", piece.color)` — `GameManager` listens via `_on_grid_check_goal()` calling `check_goals()`; `check_goals()` will emit `game_won` if all goals are met in Normal Mode.

Additional touchpoints:
- `GameManager` triggers `change_board_state()` on grid state changes; Grid uses `emit_signal("change_move_state", can_move)` to inform the `GameManager` about whether moves are allowed.
- `GameManager` calls `check_game_win()` and listens for `game_won` and `game_lost` to process level completion flow.

These interactions are intentionally lightweight to keep `Grid` reusable across modes.

---

## Hooks for tests and extension points
- `Grid.find_matches(true)` — use this query-only mode in tests to check if a move will cause a match.
- `Grid._stake_and_swap(piece_A, piece_B)` (internal) — improves atomicity for swap operations; if you add features to swap logic, ensure match lookups are done with a consistent temporary board copy.
- `Grid.make_effect()` — wrapper around VFX instantiation: modify this to call into `FXPool` instead of instantiating.

Test ideas:
- Unit test `GridUtils.simulate_bomb_creation()` with corner cases: L/T shapes, color bombs, and multi-group matches.
- Stress test `Grid.refill_columns()` with many simultaneous sinkers; ensure `spawn_sinkers()` uses `force_overwrite` correctly when VS mode is active.