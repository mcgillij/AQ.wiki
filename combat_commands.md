# Combat Commands & Queues

Overview
- Combat uses a queue-based command pattern to ensure deterministic ordering for effect execution and log publishing. Commands are `Resource` objects with an `execute()` and `can_execute()` API.
- The queue is owned by `CombatManager` (`command_queue`) and processed by `CombatManager.process_queue()` which pops commands and calls `execute()` in order.

Key classes
- `EffectCommand` (`res://Scripts/Combat/EffectCommand.gd`) — base class. Key methods: `execute()`, `can_execute()`, `_to_string()`.
- `DamageCommand` (`res://Scripts/Combat/DamageCommand.gd`) — concrete command used for bypass/queued damage. Stores `amount`, `reason`, `attacker_is_player`, and `bypass`. Call `queue_command(DamageCommand.new(...))` to enqueue.
- `UniversalEffectCommand` (`res://Scripts/Combat/UniversalEffectCommand.gd`) — wraps an `EffectResource` and `context` to let resource code run in the queue. This is the canonical way to enqueue effects.

How it works
1. When an ability is resolved (`CombatManager.resolve_ability_usage`), it computes `effects` and calls `apply_effect_resource(path, amount, context)` which creates `UniversalEffectCommand(effect_resource, context)` and `queue_command`.
2. Calling `CombatManager.process_queue()` executes queued commands in FIFO order; `UniversalEffectCommand` calls `effect_resource.execute(context)`, then publishes `last_log_message` as `EventBus.publish_combat_log`.
3. The `CombatLogBus` subscribes to low-level publish events to format final strings and merge events (e.g., multiple shield gains aggregated).

Design guidelines
- Do not emit `EventBus.publish_combat_log` inside the `EffectResource` itself — instead, populate `last_log_message` and let the `UniversalEffectCommand` publish it. This ensures logs remain in queue order.
- Use `DamageCommand` for damage that should be delayed or grouped into the same queue; bypass flag bypasses shields.
- Use `can_execute()` for commands that depend on ephemeral game conditions.

Testing
- To test command ordering, queue multiple `UniversalEffectCommand` instances on `CombatManager.command_queue`, call `process_queue()`, and assert that `CombatLogManager` receives messages in the expected order.

LLM Anchors (index these)
- `EffectCommand.execute()` — override hook
- `EffectCommand.can_execute()` — precondition hook
- `DamageCommand.execute()` — specialized damage application
- `UniversalEffectCommand.execute()` — wraps `EffectResource.execute(context)` and publishes `last_log_message`

Example: enqueue a custom command
```gdscript
var cmd = DamageCommand.new(42, "crushing blow", true, false)
CombatManager.queue_command(cmd)
# Later: CombatManager.process_queue()
```

Example: enqueue an effect
```gdscript
CombatManager.apply_effect_resource("res://Effects/DamageOverTime.tres", 10, {"is_player_turn": true})
# This will create a UniversalEffectCommand that wraps the effect and run it in queue order
```