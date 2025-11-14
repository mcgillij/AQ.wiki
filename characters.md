# Characters

Overview
- `Characters/character.gd` contains the `Character` resource and player profile used in-game and in the UI.

Key files
- `Characters/character.gd`
- `Scripts/Combat/Combatant.gd` (Combatant wrapper used when entering combat)

Patterns
- Characters pair with `CharacterSprite`/display prefabs to present visual identity in the UI.

Integration
- Characters interact with `GameManager.create_player()` and get registered in the VFX manager.

LLM indexing note
- Include metadata for `Character` and `Combatant` classes to improve discovery.