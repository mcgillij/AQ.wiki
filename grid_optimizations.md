# Grid optimizations (Normal Mode)

This page focuses on Normal Mode (player-only) and how to ensure the grid (tile/piece logic and visuals) is performant and robust at scale. Use in conjunction with `Documentation/normal_mode.md` which explains the high-level logic.

## Goals
- Keep 60fps (or target device refresh) with minimal frame hitches.
- Avoid excessive memory churn (avoid allocating lots of objects every frame).
- Scale VFX and particle counts to device performance.
- Keep `Grid.find_matches()`/`refill_columns()` deterministic and efficient.

## Performance profiling first ✅
- Use the Godot Profiler (Debug > Profiler) to understand hotspots. Look for long function calls and frame time spikes.
- Check the Rendering -> Overdraw and GPU metrics for particle-heavy scenes.
- Use the Remote Scene Tree to watch how many nodes are created and retained; excessive child creation is often the cause of GC spikes.

## Algorithm & data-structure tips
- Minimize dynamic allocation inside loops. Reuse arrays and dictionaries where possible — the repo already uses `GDM.make_2d_array()` in `Grid` to avoid re-allocating arrays for grid data.
- Optimize `find_matches()`:
  - When performing a query-only `find_matches(true)`, short-circuit as soon as a match is found.
  - Avoid nested list appends in hot loops; instead mark visited tiles in a `PackedInt32Array` or `PackedVector2Array` and post-process.

Example: reduce allocations by reusing a `visited` array:

```gdscript
# Place on Grid.gd as a reusable field to reduce allocations
var _visited_tiles: PackedBoolArray = PackedBoolArray()

func _ensure_visited(width: int, height: int):
    var needed = width * height
    if _visited_tiles.size() != needed:
        _visited_tiles.resize(needed)
    for i in needed:
        _visited_tiles[i] = false

func _mark_visited(x:int, y:int):
    _visited_tiles[x + y * GDM.grid.width] = true

func _is_visited(x:int, y:int) -> bool:
    return _visited_tiles[x + y * GDM.grid.width]
```

## Visuals & particles
- Prefer `CPUParticles2D` for mobile because it's more predictable and doesn't break on some integrated GPUs. `GPUParticles2D` is fine for desktop where supported.
- Pool particle nodes and reuse them instead of creating a new particle scene every VFX event with `make_effect()`.
- Reduce particle lifetime and emission counts on low-end devices.
- Use a single multi-sprite emitter per effect type and change `emission_shape` / `amount` at runtime instead of many small emitters.

Pooling pattern example (VFX pool):

```gdscript
# FXPool.gd (singleton or node attached to Grid)
var _pool: Dictionary = {}

func preload_fx(scene: PackedScene, count: int = 6):
    if !_pool.has(scene):
        _pool[scene] = []
    for i in count:
        var node = scene.instantiate()
        node.visible = false
        add_child(node)
        _pool[scene].append(node)

func get_fx(scene: PackedScene) -> Node:
    if _pool.has(scene) and _pool[scene].size() > 0:
        var node = _pool[scene].pop_back()
        node.visible = true
        return node
    var node = scene.instantiate()
    add_child(node)
    return node

func return_fx(scene: PackedScene, node: Node) -> void:
    node.visible = false
    node.stop() if node.has_method("stop") else null
    _pool[scene].append(node)
```

Use `FXPool.get_fx()` in `Grid.make_effect()` and call `FXPool.return_fx()` when the effect finishes.

## MultiMesh / sprite batching
- For very large counts of identical sprites (radial debris, many sparkles), use `MultiMeshInstance2D` — it reduces draw call overhead. The `MultiMesh` API allows you to instance a single sprite texture many times in a single draw call.
- MultiMesh is most useful for decorative effects; it doesn't handle behaviors well, but is cheap GPU-wise.

## Avoid per-frame GC and node churn
- If you have small UI overlays that appear often (e.g., highlight overlays in `create_bomb_pulse_effect()`), pool them instead of new ColorRect nodes.
- Avoid calling `new()` within `_process(delta)`; instead pre-allocate and toggle visibility.
- If you're frequently creating `Color` or `Vector2` in loops, consider reusing local variables or inline math to reduce allocations.

## Timers and sequencing
- `Grid` already uses timers: `$destroy_timer`, `$collapse_timer`, `$refill_timer`. Use these to space heavy operations to different frames — this avoids a single frame doing all the heavy work.
- When chaining tweens and effects, avoid launching many tweens in parallel at the exact same frame. Stagger them with small `tween_interval` delays.

## Headless & automated performance tests
- Add a debug harness to call `Grid._stress_test_vfx(num_explosions: int)` — this will spawn a random distribution of visual effects and measure performance in the profiler.
- Example test snippet:

```gdscript
func _stress_test_vfx(count: int = 50):
    for i in count:
        var pos = Vector2(randf_range(0, GDM.grid.width), randf_range(0, GDM.grid.height))
        make_effect(particle_effect, int(pos.x), int(pos.y))
        if i % 5 == 0:
            await get_tree().process_frame

    # After this, review Profiler to see memory & draw call spikes
```

## Resolution and device detection for dynamic LOD
- Use `OS.get_name()` and `OS.get_screen_count()` to detect hardware heuristics, but prefer a runtime frame-budget test: if average FPS < threshold, reduce particle counts and FX detail.
- Consider adding a `Settings` toggle for `performance_mode` that adjusts emission amounts and disables non-critical VFX.

## Misc optimizations & micro-tips
- Preload `PackedScene`s and reuse them (already done in many places). Avoid `load()` in hot loops.
- For `find_matches()` optimization: use `GridUtils.group_contiguous_matches()` and precomputed directions to avoid repeated code.
- Avoid deep recursion or heavy sorts on tile arrays; prefer stable linear-time algorithms.

## Summary
- Profile first; pool VFX and expensive nodes; use MultiMesh for repeated sprites; reuse arrays and avoid allocations in hot loops.
- Keep the `Grid` deterministic and move time-consuming tasks off the single frame by staggering via timers.