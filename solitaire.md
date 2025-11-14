Key functions: initialize_game(), _get_card_display_from_pool(), move_card_to_foundation_animated(), _auto_complete_next_card(), celebrate_victory()

# Solitaire — hidden game

This page explains the architecture and mechanisms used by the Solitaire implementation, including layout binding, card display pooling, auto-complete, and victory animations.

## Quick path mapping
- Scene: `res://Solitaire/Solitaire.tscn` is the top-level playable scene for Solitaire
- Core script: `res://Solitaire/solitaire.gd`
- Displays: `res://Solitaire/CardDisplay.gd` + `res://Solitaire/CardDisplay.tscn` (pooled)
- Data: `res://Solitaire/Card.gd` and `res://Solitaire/Deck.gd`

## Key subsystems

### Object pooling
- `card_display_pool` pool reduces instantiation runtime cost. Use `_get_card_display_from_pool()` to fetch and `_return_card_display_to_pool()` to recycle.
- Good for mobile targets — avoids spikes in frame time when many cards are shown.

### Layout metrics & orientation
- `LayoutBindings` and `SolitaireLayoutMetrics` are used to support PORTRAIT and LANDSCAPE layouts.
- Scene bindings are applied at runtime with `bind_layout()` which reconfigures `card_container` and slot sizes.

### Animations (Godot 4 best practice)
- Async tweens are created with `create_tween()` and tracked on displays via `CARD_TWEEN_META_KEY`. This ensures safe cancellation.
- Card moves call `_create_card_tween` and `await tween.finished` so logic can happen after animation.

### Auto-complete
- `start_auto_complete()` sets `auto_complete_in_progress` and disables interactions.
- `_auto_complete_next_card()` drives the process and calls `_auto_complete_move_card_to_foundation()` (animated, not instant).
- Sound escalation via `SoundManager` improves perceived response.

### Auto-complete deep-dive (how it works)
	- Updates the game state (removes the card from stock/waste/tableau)
	- Adds the card to the foundation data structure (`foundations[f_idx]`)
	- Creates a real movement tween so visual effects (trails, particles) can follow the motion

Note: If your renderer can't display Mermaid diagrams, here's an ASCII fallback for the auto-complete sequence:

- Player clicks auto-complete button
- `Solitaire` sets `auto_complete_in_progress = true` and disables input
- `_auto_complete_next_card()` finds a playable card and gets its `CardDisplay`
- `Solitaire` calls `_auto_complete_move_card_to_foundation()` which updates state and creates a tween
- Tween animates card to foundation and on finish `check_win()` runs and the loop repeats
Example: `_auto_complete_move_card_to_foundation(card_display, f_idx)` (see `res://Solitaire/solitaire.gd`)
```gdscript
_auto_complete_move_card_to_foundation(display, f_idx):
	# Moves the card (animated), plays SFX, and triggers particle trails
	_add_card_trail(display, target_pos)
	_add_sparkle_particles(display, target_pos)
	var tween = _create_card_tween(display)
	tween.tween_property(display, "position", target_pos, 0.4)
	await tween.finished
	check_win()
```

Why this matters
- The `move_card_to_foundation_animated()` function used by user drag/double-click previously *snapped* the card to the foundation to avoid display overlaps; for auto-complete we now animate so our trails and particles can be visible and feel epic.

### Victory
- `celebrate_victory()` disables interactions, plays sound, shows win screen, does a `win_label` tween and particle effects.
- A fountain of cards and particle bursts run via `_victory_card_fountain()`.

### Victory & visual effects: how to add new effects
- `celebrate_victory()` sets `victory_animation_playing` and adds `active_win_tweens`. To add effects:
	- Add a new helper function (e.g., `_create_confetti()`), call it from `celebrate_victory()` after the initial `win_label` animation and before `waiting_for_win_dismiss` toggles off.
	- Keep heavy GPU effects behind a settings toggle. Use `CPUParticles2D` for mobile-friendly performance.

Example particle burst (already in code): `_create_particle_burst(position)` defined in `res://Solitaire/solitaire.gd` — call it to spawn a one-shot, CPU-side effect.

## Tips for maintainers
- Keep visual effects in separate helper functions so they can be toggled for performance.
- Add short metadata near top of `solitaire.gd` (e.g., `Title:` and `Key functions:`) for LLM readability.

## Code examples & patterns

### Object pooling: `card_display_pool`
Get a display from the pool:
```gdscript
var display = _get_card_display_from_pool()
display.card = my_card
display.position = _tableau_position(col, row)
card_displays.append(display)
```

Return to pool:
```gdscript
_return_card_display_to_pool(display)
card_displays.erase(display)
```

### Async tweens and cancellation (pattern)
Use `_create_card_tween(display)` to get a tracked tween, then `await tween.finished` for sequencing. When you need to stop/override a tween quickly, call `_cancel_active_card_tween(display)`.

Snippet:
```gdscript
var tween = _create_card_tween(display)
tween.tween_property(display, "position", target_pos, 0.2)
await tween.finished
display.refresh()
```

### Layout & orientation (portrait/landscape)
Call `bind_layout(layout_node, reset=true)` to switch layout metrics. This will call `LayoutBindings` to resolve UI nodes and apply metrics. Use `CardDisplay.set_layout_preset()` to change orientation-aware rotation.

### Adding a custom card particle effect
1. Create a helper like `_create_sparkle(position)` in `solitaire.gd`. The project already includes `_create_particle_burst(position)` and `_add_sparkle_particles`. Copy and tweak the particle parameters (gravity, initial velocity, amount).
2. Wire the helper into the move or victory sequences, e.g. add a small burst in `_auto_complete_move_card_to_foundation()` or call it before launching a fountain card from `_fountain_launch_card()`.

Example: to add a confetti effect on win:
```gdscript
func _create_confetti(position: Vector2):
	var p = CPUParticles2D.new()
	card_container.add_child(p)
	p.position = position
	p.one_shot = true
	p.amount = 50
	p.lifetime = 2.0
	p.emitting = true
```

## Where to look in the code
- `res://Solitaire/solitaire.gd` — primary flow, auto-complete, victory animations
- `res://Solitaire/CardDisplay.gd` — the pooled visual representation; states for drag, drop and layout metrics
- `res://Solitaire/GameState.gd` — undo history `Move` object and recording
- `res://Solitaire/GameStats.gd` — per-game and global statistics with persistent storage
- `res://Solitaire/LayoutBindings.gd` — automatic layout binding into `solitaire.gd` nodes
- `res://Solitaire/drag/solitaire_drag_controller.gd` — drop detection and draggable rules

## Next steps for this page
1. Add sequence diagrams for auto-complete, win celebration, and card dealing.
2. Add developer debug flow and examples for force-running auto-complete.
2. Expand to include a developer-focused debug guide (how to simulate auto-complete and test particle loads).
3. Add a test harness to run auto-complete programmatically for CI (headless) so we can validate that `is_auto_completable()` triggers properly.

## Sequence diagrams & call flows

Below are lightweight sequence diagrams (mermaid) and actionable call flow descriptions for contributors. These are designed to help you reason about code paths and add instrumentation or tests.

### Auto-complete sequence (high level)
```mermaid
sequenceDiagram
	participant UI as UI Button
	participant S as Solitaire
	participant Auto as _auto_complete_next_card
	participant Display as CardDisplay
	participant Tween as Tween
	participant Sound as SoundManager
	participant Part as ParticleManager
	UI->>S: _on_auto_complete_pressed()
	S->>S: start_auto_complete() (set flag, disable inputs)
	S->>Auto: _auto_complete_next_card()
	Auto->>S: find playable card (waste or tableau)
	Auto->>Display: get_display_for_card(card)
	Auto->>S: _auto_complete_move_card_to_foundation(display, idx)
	S->>Sound: _play_autocomplete_move_sound()
	S->>Display: _add_card_trail() / _add_sparkle_particles()
	S->>Tween: _create_card_tween(Display)
	Tween->>Display: animate position
	Tween-->>Display: (tween finishes)
	Display->>S: (callback) check_win()
	S->>Auto: _auto_complete_next_card()
```

Notes:
- `start_auto_complete()` sets `auto_complete_in_progress = true` and disables UI interactions.
- `_auto_complete_move_card_to_foundation()` does the state change and then animates the display; since it waits on the tween, effects track it.
- Sound & particle hooks are small helper calls in `solitaire.gd` (search for `_add_card_trail` / `_play_autocomplete_move_sound`).

### Drag-to-foundation (user-initiated) — double-click or drag and drop
```mermaid
sequenceDiagram
	participant C as CardDisplay
	participant D as DragController
	participant S as Solitaire
	C->>D: card_drag_started
	D->>S: on_drag_started()
	C->>D: card_drag_moved (mouse)
	D->>S: find drop target
	alt valid foundation target
		D->>S: on_drag_ended
		S->>S: move_card_to_foundation(card_display, f_idx)
		S->>GameState: record move
		S->>Display: position = _foundation_position(f_idx)
		S->>Tween: pop animation (scale + sound)
	else invalid
		S->>Display: animate_invalid_move()
	end
```

Notes:
- `move_card_to_foundation()` is used by user actions; it updates the `foundations` array and uses `_create_card_tween(console)` to pop the card into re. This method may hide/replace previous foundation cards.

### Victory celebration flow
```mermaid
sequenceDiagram
	participant S as Solitaire
	participant UI as win_label
	participant Tween as Tween
	participant P as Particles
	S->>S: celebrate_victory()
	S->>Sound: play_random_win_sound()
	S->>UI: set win_label text + show
	S->>Tween: animate win_label (scale, rotate, color)
	Tween-->>P: spawn sparkle bursts for foundation top cards
	S->>S: _victory_card_fountain() (after delay)
	_victory_card_fountain->>CardDisplays: animate launches in waves
	CardDisplays->>P: per-card particle explosions
	S->>S: wait for user to dismiss
```

Notes:
- `celebrate_victory()` uses `waiting_for_win_dismiss` to guarantee we don't auto-dismiss the UI until the player clicks. Visual effects are appended as helper calls.

### CardDisplay pooling lifecycle
```mermaid
sequenceDiagram
	participant Pool as card_display_pool
	participant S as Solitaire
	participant D as CardDisplay
	Pool->>S: pre-allocate displays on startup
	S->>Pool: _get_card_display_from_pool()
	Pool->>D: return display
	S->>D: set properties (card, pos)
	S->>UI: show display
	UI->>S: when done, call _return_card_display_to_pool(D)
	Pool->>D: reset state, cancel tweens, hide
```

Notes:
- `card_display_pool` is created early in `bind_layout()` via `_initialize_card_pool()` and reused. This avoids runtime instantiation costs.

## Developer instrumentation & debug steps

1. Quick-console auto-complete: from the running scene in the editor, call:
```gdscript
var sol = get_tree().current_scene.get_node("Solitaire") # path may vary depending on scene layering
sol.start_auto_complete()
```

2. Force showing the win label without finishing the game (manual test)
```gdscript
sol.win_label.visible = true
sol.win_bg_panel.visible = true
sol.celebrate_victory()
```

3. Enable verbose logs for Solitaire
 - `Debug.set_level(Debug.Level.VERBOSE)` or set `debug_level` on the `solitaire` node to expose `_log_debug` entries.