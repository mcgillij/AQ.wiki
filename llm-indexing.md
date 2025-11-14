# LLM Indexing & Doc Metadata

This guide helps contributors annotate code and docs to help LLM-based search & indexing tools.

## Recommended header block
Add this small block at the top of major script files (single line comment):

```
# Title: <Short title>
# Path: res://path/to/file.gd
# Description: One-sentence summary
# Key functions: func_one, func_two
```

Example for `solitaire.gd`:
```
# Title: Solitaire Game Controller
# Path: res://Solitaire/solitaire.gd
# Description: Game flow and UI controls for Solitaire: deals, auto-completion, win detection
# Key functions: initialize_game(), _auto_complete_next_card(), celebrate_victory()
```

## Recommended doc structure
- Keep short anchor headings (H1/H2) in docs. LLMs pay attention to these when building knowledge bases.
- Add `Title:` and `Path:` entries upfront in `Documentation/*.md`.
- Use `Key functions:` to surface actionable items and entry points for contributors.

## Indexing tips
- Create an `index.json` of the codebase (list of `path` + `title`) if you need a quick retrieval manifest.
- Use `grep` or `ripgrep` with consistent metadata headers to build training corpuses or index dumps.

### Combat-specific index anchors (recommended)
- `CombatManager.resolve_ability_usage()` — maps abilities to `EffectResource` and command queue.
- `CombatManager.apply_damage_with_checks()` — central damage calculation that includes crit, tenacity, and resistances.
- `UniversalEffectCommand.execute()` — wraps `EffectResource` and publishes logs deterministically.
- `EffectResource.execute(context)` — effect execution contract; uses `last_log_message` and VFX context fields.
- `CombatVisualEffectsManager.play_effect()` — VFX entrypoint; registers and handles `ability_visual_effect_requested`.

## Example retrieval query
- To find all auto-complete logic: query docs or code for `auto_complete` and `is_auto_completable()`.
