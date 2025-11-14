Key functions: generate_level(), LevelNode._init(), BlockFactory.create_block(), LevelEvents.publish()

# Vs Mode (Adventure)

This page provides details for the adventure style, world-map selection and mountain of sharing code with the normal puzzle mode.

## Key files
- `res://Scripts/vs_mode_level_select/LevelGenerator.gd` — procedural level generation and data-driven configs.
- `res://Scripts/vs_mode_level_select/LevelNode.gd` — node wrapper for a level in the world map (holds metadata, spawn points).
- `res://Scripts/vs_mode_level_select/block.gd` — block logic used for both puzzles and adventure map.
- `res://Scripts/vs_mode_level_select/LevelEvents.gd` — central message bus for level events.

## Patterns & Best Practices
- Level generation is declarative: `level_map_config.gd` consists of rules and templates to feed into the generator.
- Use the event bus for decoupling view code from game logic: `LevelEvents.gd` holds signals and helpers for global-level events.
- `BlockFactory` simplifies building of block scenes with consistent data mappings.

## Maintainability notes
- Keep generator deterministic for save/load — seed-based randomness is used.
- Prefer pure functions for tile placement logic to make it testable.

## See also
- `Documentation/abilities.md` — how to define and register ability effects
- `Documentation/monsters.md` — resources and AI integration
- `Documentation/loot_manager.md` — reward and drop management
- `Documentation/level_generation.md` — generator usage and data-driven templates
- `Documentation/ai.md` — VS Mode AI guide (threading & selectors)