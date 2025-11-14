# Abilities

Overview
- Abilities are implemented as `Resource`-like data in `res://Abilities/` and grant large functional behavior across VS/adventure mode.
- Key script: `Abilities/Ability.gd` (author resource definitions), `AbilityManager.gd` handles execution in `Scripts/Combat/`.

Key files
- `Abilities/Ability.gd` (resource definition)
- `Scripts/Combat/AbilityManager.gd` (Ability usage, checks, and mana handling)
- `Grid` hooks: `EventBus.ability_preview_requested`

Detailed flow
- `Ability` is a `Resource` describing the ability metadata: `name`, `cost` (mana dictionary), `effects` (Dictionary for EffectResource or flags like "drain"), and `sinker_effects` (effects that trigger when a sinker reaches the bottom).
- Abilities can include `cast_visual_effect` and `sinker_impact_visual_effect` resources — these are used for VFX and fired by `Ability.trigger_visual_effects(phase, params)`; the typical phases are `on_cast` and `on_sinker_bottom`.

How ability execution works
- To use an ability, `GameManager` or UI code calls into `CombatManager.resolve_ability_usage(ability, mana)`. That function:
	- Computes and merges `effects` with current stat modifiers using `get_total_effects()`.
	- Calls `_apply_ability_effects()` which may add damage, drains, mana conversions and apply `EffectResource`s (via `apply_effect_resource(path, amount, context)`).
	- Handles the `cooldown` by adding an ability cooldown to the current player/monster cooldown manager.
	- Triggers `EventBus.do_booster_screen_effect` and `EventBus.wrap_up_booster` for UI.


Example: ability -> effect -> combat pipeline
- `Ability` resource defines the `effects` Dictionary; `CombatManager.resolve_ability_usage()` merges `ability.effects` with active stat modifiers and calls `apply_effect_resource()` for effect entries (e.g., `res://Effects/DrainWithHeal.tres`). `EffectResource.execute()` will push results into the `CombatManager` queue and set `last_log_message` for controlled logging.

Mermaid sequence for abilities

```mermaid
sequenceDiagram
	actor Player
	Player->>UI: press ability button
	UI->>GameManager: request_activate_ability(ability)
	GameManager->>TurnManager: request_player_action(perform)
	TurnManager->>CombatManager: resolve_ability_usage(ability, mana)
	CombatManager->>CombatManager: merge effects & calculate damage
	CombatManager->>EffectResource: apply_effect_resource(path, amount, ctx)
	EffectResource-->>CombatManager: queue animations, set last_log_message
	CombatManager->>EventBus: publish combat logs & ability vfx request
	EventBus->>VFXManager: ability_visual_effect_requested(effect_name, params)
	VFXManager-->>UI: animate and finish
	CombatManager->>GameManager: update_score/check_game_won
```

Combat & VFX hooks
- When an ability uses `EffectResource`, the `EffectResource` can populate `context["grid_cells"]` so the VFX manager knows which tiles to animate. The `Ability` method `trigger_visual_effects()` resolves which visual effect resource to fire and uses `EventBus.ability_visual_effect_requested` to inform the VFX manager.

Testing & debug
- Log templating: `Ability.log_message` allows template strings with `{attacker}`, `{amount}`, etc. Use `Ability.get_formatted_log_message()` to check formatting during unit tests.

How to add a new ability
1. Create a `Resource` file under `Skills/Resources/Abilities/` and set fields: `cost`, `effects`, `visual_effect`, `log_message` templates.
2. Use `EffectResource` entries for spell outcomes (see `res://Effects/` resources like `DrainWithHeal.tres`). Ability code should not directly mutate UI — instead the `EffectResource` should populate `last_log_message` and `last_log_icon` and `CombatManager` will publish the logs.
3. Hook any VFX via `Ability.trigger_visual_effects(phase)` and use `EventBus.ability_visual_effect_requested` to decouple rendering.

Example: create a `Resource` programmatically (tests or runtime generated abilities)

```gdscript
var a = Ability.new()
a.name = "Test Drain"
a.cost = {"blue": 2}
a.effects = {"drain": {"blue": 2}, "drain_with_heal": {}}
ResourceSaver.save("res://Skills/Resources/Abilities/test_drain.tres", a)
```

Common effect keys
- `damage`, `drain` (mana dict), `gain_shield`, `mana_to_shields`, `channel` (color), `radiance`, `shatter`, `bypass` — all recognized by `CombatManager._apply_ability_effects` and `EffectResource` types.

Edge cases
- Some abilities rely on `grid` being present (e.g., sinker effects) and expect `context` entries such as `grid_cells`. Provide these in the `context` if calling `apply_effect_resource()` manually.

Patterns
- Abilities are typically composable via `EffectResource` and `EffectResource.execute(context)`; check `EffectResource` if you want to add new effects.

Extension points
- Register new ability in `GDM.level_info` or embedded in a Level/Monster resource.

LLM indexing tip
- When indexing, mark these: `Ability`, `AbilityManager`, `EffectResource` with one-line descriptions.