Key functions: GameState.* (global logic), SkillCheck.* and Ability resources

# Normal Mode (Puzzle)

This section contains a birds-eye summary of the main puzzle game - the core game mode in this project.

## Key architecture
- Puzzle scenes live under `res://Scenes/` and `Abilities/` holds resource definitions for special gameplay mechanics.
- Abilities and skills are data-driven via Godot `Resource` objects (similar to Scriptable Objects), making them easy to author.
- `GameState` style components control high-level loop and undo/redo. Check `GameState.gd` for move tracking and `perform_undo()` flow.

For more detail on the `Grid` specific flow, including matching, bombs, sinkers, timers and VFX hooks see `Documentation/grid_deep_dive.md` which walks those functions step-by-step and includes dev-oriented extension points.

## Core Normal Mode flow (high level)

- Players and AI interact with the central `Grid` node. The typical move lifecycle is:
	1. Player or AI performs a `swap_pieces()` call on `Grid`.
 2. `Grid.find_matches()` checks for groups of 3+ and marks matched tiles.
 3. `Grid.destroy_matched()` runs destruction VFX/sfx and uses `match_and_dim()`, then starts the collapse timer.
 4. `Grid.collapse_columns()` drops tiles down, then `refill_columns()` fills empty spaces.
 5. `GameManager.update_counter()` and `GameManager.check_game_win()` handle move counters, scoring, and win conditions.

This chain is threaded through these central functions: `swap_pieces()`, `find_matches()`, `destroy_matched()`, `_perform_collapse()`, and `refill_columns()`.

## Patterns
- Use small, reusable scenes for block/pixel elements and instantiate them through factories where needed.
- Keep net or multiplayer-exclusive logic behind `NetworkNode` or other runtime gates.

## Signals & event hooks

Grid and GameManager connect via signals heavily; these make it easy to hook VFX, loggers, and analytics:

- `Grid` signals of interest:
	- `update_score` — emitted by `destroy_matched()` to inform `GameManager` about streaks
	- `update_counter` — updates UI counters and the moves left
	- `check_goal` — for goals; triggers `GameManager.check_goals()`
	- `update_mana` — send mana match info for VS mode
	- `play_sound` / `play_bomb_sound` / `play_sinker_sound` — attach SFX
	- `place_camera` / `camera_effect` — camera shakes / zoom
	- `end_player_turn` / `end_monster_turn` — used in VS mode

- `GameManager` signals: `game_won`, `game_lost`, `player_turn`, `enemy_turn`, `grid_change_move` — these are the high-level orchestration signals used by UI and turn manager.

Use these signals to register VFX, UI updates, or analytics. For example: `EventBus.mana_match_fx_requested` is used by the `ManaMatchVFXController` to animate tiles to mana.

## Testing & debugging
- There are helper debug functions in many scripts. Use `Debug.set_level()` at the top of `solitaire.gd` / other main scenes to view logs.

### Quick runtime checks
- To force a refill and check collapse behavior in the editor, open the scene tree and run: `Grid.refill_columns()` from the remote inspector.
- To test the match detection logic without playing moves: call `Grid.find_matches(true)` to query whether a valid swap exists.
- To test bomb creation codepaths: create L/T shapes or use `Grid.make_bomb()` with arguments from the console and verify the `create_bomb_pulse_effect` visuals.

### Timers & flows
- The `Grid` uses several Timers to orchestrate the sequenced flow: `$destroy_timer`, `$collapse_timer`, and `$refill_timer`. Pausing or tweaking these timers is a quick way to debug multi-step behaviors.

### Unit-style tests (developer harness)
- Simulate a player move via `Grid.swap_pieces(col, row, dir)` and observe the `update_score` and `update_counter` signals. In headless tests, you can call, e.g., `Grid.find_matches()` and assert that `current_matches` grows when a match exists.

## Suggested further documentation
- Per-ability documentation in `Documentation/abilities.md` (if needed), listing how to build and wire new `Resource`-based abilities.

## Notes: VS Mode & Adventure

Normal Mode is a purely player-driven puzzle experience — there is no AI controlling tiles in Normal Mode. If you open `res://Scenes/` and run a normal level, the board only responds to player input and the grid logic described above.

If you are interested in AI (for using the grid as a match-3 combat mechanic) see `Documentation/vs_mode.md`. That document covers the AI flow and adventure-specific uses of the grid (including threaded AI move selection and ability previews).
 - `EventBus.ability_preview_requested` / `ability_preview_cleared` are used for ability UI previews.

## VFX & particles

- Use `Grid.make_effect()` to spawn tile-based VFX (e.g., `destroy_particle.tscn`) at a grid coordinate. `Grid.create_bomb_pulse_effect()` demonstrates adding highlight overlays and sequenced tweens for dramatic bomb bursts.
- For tile->mana movement in VS, look at `EventBus.mana_match_fx_requested` and `ManaMatchVFXController` — it shows how to pick colors, compute world positions, and animate sprites to the mana UI.

### Orientation & layout

- Grid logic is screen-agnostic: it uses grid-to-pixel conversions to work with `GDM.grid.grid_to_pixel()`. For layout/portrait/landscape safe UI placement, rely on the `LayoutBindings` & `SolitaireLayoutMetrics` patterns used across the repo.

## Example: Common Sequence Diagram

Mermaid-style sequence that illustrates a normal move flow:

```mermaid
sequenceDiagram
	participant Player
	participant Grid
	participant GameManager
	Player->>Grid: swap_pieces(col,row,dir)
	Grid->>Grid: find_matches()
	Grid-->>Grid: mark matches, current_matches
	Grid->>Grid: destroy_matched() (FX, queue_free)
	Grid->>Grid: collapse_columns()
	Grid->>Grid: refill_columns()
	Grid->>GameManager: update_counter/streak
	GameManager->>GameManager: check_game_win()
	GameManager->>UI: emit set_score/set_counter
```

This visual helps when modifying or adding new effects so you can understand where to insert visuals or modify timers without breaking game flow.

## Where to extend

- Add new per-tile effects by creating `Scenes/` visual effects and calling `Grid.make_effect()` with a grid coordinate.
- For new ability patterns, prefer use of `EffectResource` and `GameManager` integration so combat and UI can stay consistent.

## Next docs to add (Normal mode deep dive)

- `Documentation/grid_optimizations.md` — tips for mobile performance: reduce `particles` emission, share textures, and pool animated sprites.
- `Documentation/ai.md` — explain thread safe AI, fallback strategies, and how to add new selectors.

---

Developer tip: Add headless test scripts to automate match detection and refill; document these tests in `Documentation/tests.md` to make them discoverable for other developers.