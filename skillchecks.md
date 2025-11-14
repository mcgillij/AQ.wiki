# SkillChecks — Developer Deep Dive

SkillChecks are small mini-games used across Adventure/Vs Mode events (for example: opening a chest, triggered traps, or interactive environmental checks). They combine a `SkillCheckRes` resource (data), a UI (`SkillCheck` control), and an asynchronous runner `SkillCheckLogic` for awaiting dice results.

## Key files
- `SkillCheck/SkillCheckRes.gd` — data resource holding which stat to check, color, target and difficulty.
- `SkillCheck/skill_check.gd` — UI control used in various event prefabs; emits and listens to EventBus signals for dice rolls.
- `SkillCheck/SkillCheckLogic.gd` — asynchronous handler to kick off a skill check and wait for the dice result while managing global state (timeouts and flags).

---

## SkillCheckRes (data resource)
- Fields:
	- `skill_name` (String) — the stat checked (e.g., `luck`, `dexterity`); matches `GDM.player.stats` key when lowercased.
	- `color` (Color) — visual tint used by the UI.
	- `target` (int) — numeric target for roll + stat to equal or beat for success.
	- `difficulty` (enum DIFF) — used to compute XP rewards via `get_xp_value()`.

Example: create a skill check resource for an event

```gdscript
var skill_check_res = SkillCheckRes.new()
skill_check_res.skill_name = "luck"
skill_check_res.target = 55
skill_check_res.color = Color(0.945, 0.98, 0.549, 1.0)
```

The `skill_check_res` is commonly attached to `event_choices`. See `Events/Resources/treasure_event.gd` as an example.

---

## UI — `SkillCheck` control
- `SkillCheck` (Control) responsibilities:
	- Display the skill name, player stat, and target.
	- Provide a `roll_dice_button` to start the dice sequence.
	- Connect to `EventBus.dice_roll_result` and call `show_skill_check_result()` to animate results.
	- Prevent re-entrance using `GDM.skill_check_in_progress` and `GDM.player_action_in_progress`.

Important notes:
- `setup(skill_p: SkillCheckRes, level_name_p: String)` initializes UI with the provided resource.
- `_on_roll_dice_button_pressed()` sets the global flags, emits `EventBus.show_dice`, waits a couple frames, then emits `EventBus.trigger_roll(level_name)`.

---

## Logic — `SkillCheckLogic` (asynchronous runner)
Use `SkillCheckLogic.perform_skill_check_async(skill_res, level_name)` when you need to trigger a skill check from code and `await` the result. The helper:
- Adds a temporary `SkillCheckLogic` node to the scene tree.
- Emits `EventBus.show_dice` and `EventBus.trigger_roll(level_name)`.
- Awaits `EventBus.dice_roll_result` and returns a dictionary with: `success`, `roll`, `total`, `stat_value`, `target`.
- Sets global flags to prevent other player actions and uses a timeout to avoid hangs.

Example usage:

```gdscript
var result = await SkillCheckLogic.perform_skill_check_async(skill_res, "event_skill_check")
if result.success:
		# reward player
else:
		# apply failure effect
```

---

## EventBus signals & dice flow
SkillChecks rely on the `EventBus` signals:
- `EventBus.show_dice` — make dice viewport visible; the dice UI listens for it (see `Transmogrify/transmogrify.gd`).
- `EventBus.trigger_roll` — signals the dice viewport to start physics/animation; it includes a `level_name` so multiple instances don't collide.
- `EventBus.dice_roll_result` — emitted with `(roll_value, roll_for)` when roll completes.

Sequence diagram (mermaid):

```mermaid
sequenceDiagram
		participant Event as Event
		participant Logic as SkillCheckLogic
		participant UI as DiceUI
		Event->>Logic: perform_skill_check_async(skill_res)
		Logic->>EventBus: show_dice
		Logic->>EventBus: trigger_roll(level_name)
		UI->>EventBus: dice_roll_result(roll, level)
		EventBus->>Logic: dice_roll_result
		Logic->>Event: returns result dict
```

---

## Global flags & state
- `GDM.skill_check_in_progress` — avoid concurrent skill checks.
- `GDM.player_action_in_progress` — prevent unrelated actions while the dice UI is active.

Both flags are set by UI/Logic and always cleared on results or timeouts. `SkillCheckLogic` includes a 10s fallback timer and clears flags on `_exit_tree`.

---

## Where it's used
- `Events/Resources/treasure_event.gd` — example choice that includes a `skill_check`.
- `Transmogrify/transmogrify.gd` — shows dice viewport on `EventBus.show_dice`.

---

## Best practices & testing
- Prefer `SkillCheckLogic.perform_skill_check_async` for programmatic checks — it encapsulates event flow and locking.
- If building custom skill-check scenes, reuse `SkillCheckRes` for consistency and `level_name` to avoid collisions.
- For UI tests, stub `EventBus.dice_roll_result` to simulate success/failure and verify reward flows.