# Patterns & Godot 4 Best Practices

This page documents repeated patterns used across the project and details how to implement them.

## Object Pooling
- Use a pre-allocated pool for expensive nodes (`CardDisplay`) via `_get_card_display_from_pool()` and `_return_card_display_to_pool()`.
- Always `queue_free()` only when you absolutely want to destroy nodes — prefer returning to pool for UI nodes.

## Async Tweening
- Use `create_tween()` and `await tween.finished` to sequentially chain animations safely.
- Use meta keys (e.g., `CARD_TWEEN_META_KEY`) to cancel or track active tweens so they don't conflict.

## Layout & Orientation
- Keep layout metrics in a central `SolitaireLayoutMetrics` resource and call `bind_layout()` to apply them.
- Use `get_global_transform_with_canvas()` and `affine_inverse()` for reliable coordinate transforms between containers.

## Particles
- Prefer `CPUParticles2D` for mobile-friendly effects; use `GPUParticles2D` for high-performance desktop-only effects when appropriate.

## Sound & SFX
- Centralize sound calls via `SoundManager` so you can adjust volume/pitch globally and switch sound sets easily.

## LLM & Doc-friendly metadata
- Each script page should start with `Title:, Path:, Description:, Key functions:` to help LLMs find context.
- Keep consistent naming and short function lists at top of each doc page.

## Testing & maintainability
- For systems like `LevelGenerator`, add a deterministic seed option so unit-tests can assert output.
- For powerful UI changes (e.g., `LayoutBinding`) create a small test scene with `portrait/landscape` toggles to validate.