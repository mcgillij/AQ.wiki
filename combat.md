# Combat

Overview
- Central components: `CombatManager.gd`, `BuffManager.gd`, `CooldownManager.gd`, `UniversalEffectCommand.gd`, `EffectCommand.gd`/`DamageCommand.gd`, and the `res://Scripts/Combat/EffectResource.gd` resource. Combat flows are deterministic and queue-driven for predictable logs and VFX.

Key files
- `res://Scripts/Combat/CombatManager.gd` — main combat orchestration. Important methods: `resolve_ability_usage`, `apply_effect_resource`, `queue_command`, `process_queue`, `apply_damage_with_checks`, `drain_mana`, and `resolve_dot`.
- `res://Scripts/Combat/EffectResource.gd` — data-driven effect resource; `execute(context)` is called by commands. Resources populate `last_log_message` and `last_log_icon` for queued logging.
- `Documentation/effect_resource.md` — deep-dive on `EffectResource` templating, logging contract, grid canonical targets, and example usage.
- `res://Scripts/Combat/EffectResource.gd` — data-driven effect resource; `execute(context)` is called by commands. Resources populate `last_log_message` and `last_log_icon` for queued logging.
- `res://Scripts/Combat/UniversalEffectCommand.gd` — wrapper around `EffectResource` used to enqueue effects and publish logs in queue order.
- `res://Scripts/Combat/BuffManager.gd` — buff lifecycle and signal emission; see `add_buff`, `process_turn`, `notify_damage_taken`.
- `res://Scripts/Combat/CooldownManager.gd` — ability cooldowns; key methods: `add_ability`, `decrement_cooldowns`, `reset_cooldowns`.

LLM-friendly anchors
- `CombatManager.resolve_ability_usage(ability, mana)` — top-level ability invocation.
- `CombatManager.apply_effect_resource(path, amount, context)` — enqueues and normalizes res.
- `CombatManager.process_queue()` — command runner; ensure thread-safety.
- `UniversalEffectCommand.execute()` — this attaches contexts and publishes `EventBus.publish_combat_log`.
- `BuffManager.add_buff(buff)` — places a buff on `active_buffs`.

Sequence diagram (recommended addition)
```mermaid
sequenceDiagram
    participant UI
    participant CombatManager
    participant Queue as CommandQueue
    participant Effect as EffectResource
    UI->>CombatManager: CombatManager.resolve_ability_usage(ability, mana)
    CombatManager->>CombatManager: merge_effects()
    CombatManager->>CombatManager: update_cooldowns()
    CombatManager->>Queue: queue_command(UniversalEffectCommand(res, ctx))
    CombatManager->>Queue: process_queue()
    Queue->>Effect: EffectResource.execute(context)
    Effect-->>CombatManager: apply_damage_with_checks()
    CombatManager->>EventBus: publish_combat_log("…")
```

Note: If your viewer doesn't support Mermaid diagram rendering, here's a plain sequence of the same steps.

- UI calls `CombatManager.resolve_ability_usage(ability, mana)`
- `CombatManager` runs `merge_effects()` then `update_cooldowns()`
- `CombatManager` enqueues `UniversalEffectCommand(EffectResource, ctx)` and calls `process_queue()`
- `CommandQueue` processes the command and calls `EffectResource.execute(context)`
- `EffectResource` runs effects which call `apply_damage_with_checks()` on `CombatManager` and then `CombatManager` publishes combat logs


More detailed command -> resource sequence:
```mermaid
sequenceDiagram
    participant CM as CombatManager
    participant Queue
    participant Cmd as UniversalEffectCommand
    participant Res as EffectResource
    CM->>Queue: queue_command(Cmd(Res, ctx))
    Queue->>Cmd: process()
    Cmd->>Res: execute(ctx)
    Res->>GDM: apply states (damage, shields)
    Cmd->>EventBus: publish_combat_log(Res.last_log_message)
```

Gap checklist (possible expansions)
- [ ] Diagram for `EffectResource -> CombatManager -> VFXManager` pipeline and event flows.

Related docs
- `Documentation/effects.md`
- `Documentation/abilities.md`
- `Documentation/buffs.md`

```