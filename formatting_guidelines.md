# Documentation Formatting Guidelines

This page provides guidance for writing new documentation pages and maintaining `Documentation/index.md`.

Why this exists
- Consistent docs let contributors and LLMs find what they need quickly.
- Anchor lines (`Title:`, `Path:`) and consistent headings make automated indexing clean.

Basic rules
- File location: Add docs to `Documentation/` at the repo root.
- File naming: Lowercase, dash-separated if multi-word, e.g., `grid_deep_dive.md`, `loot_manager.md`.
- Heading style: Use ATX headers (#, ##) and write short descriptive headings.
- Titles: Add a short `Title:` metadata line at the top of each doc; optionally add a `Path:` line for code mapping.
- Short summary: 1–2 lines under the Title describing the doc scope.
- 'Key functions:' and 'Files:' lists: Add that to help humans and LLMs navigate (always include class names when present).

Example header for indexing
```
Title: Combat Manager
Path: res://Scripts/Combat/CombatManager.gd
Description: Central combat pipeline and command queue; resolves damage and applies effects.
Key functions: apply_affinity_damage, resolve_ability_usage, apply_damage_with_checks
```

Indexing & Table-of-Contents (TOC)
- Maintain `Documentation/index.md` manually: when you add `some_doc.md`, add it to the `Documentation/pages` section of index.
- Keep the TOC concise (top-level files only) — create deep links in the doc (one doc per feature or subsystem).

Automated TOC tip (bash):
- Quick index generator using `head` and `grep` (Linux):

```bash
# Prints filename + Title header if present in files under Documentation/
for f in Documentation/*.md; do echo "- $f"; grep -m1 '^Title:' "$f" | sed 's/Title: /  /'; done
```

- Python small script: (copy to tools or run locally)
```python
# tools/generate_docs_toc.py
import glob
from pathlib import Path
out = []
for p in sorted(glob.glob('Documentation/*.md')):
    with open(p,'r') as fh:
        title = None
        for line in fh:
            if line.strip().startswith('Title:'):
                title = line.strip()[6:]
                break
        title = title or Path(p).stem
    out.append(f'- {p} — {title}')
print('\n'.join(out))
```

LLM-friendly content anchors
- Include the `Title:` and `Path:` tags at the top of each doc.
- Keep `Key functions:` and `Files:` with a short list.
- Add a short (1-line) `Overview` and a `Usage` section with minimal code snippets.

Linking and cross-references
- Use `Documentation/<file>.md` links and inline `res://...` file links to code to ensure the doc's context is clear for humans and tools.
- Consider adding `See also:` section at bottom to link related docs.

Formatting & style
- Use present tense for responsibilities (e.g., `Resolves damage` not `Resolved damage`).
- Keep paragraphs short (2–4 sentences).
- Use bullets & code blocks for clarity — avoid extremely long code blocks unless necessary.
- For longer code examples, include a small usage snippet, not the entire file.

PR & reviewer checklist
- Was the new doc added to `Documentation/index.md`? ✅
- Did you include `Title:` and `Path:` anchors? ✅
- Are Key functions listed? ✅
- Did you run the simple `tools/generate_docs_toc.py` or the bash generator to confirm the title shows? ✅


---

This page is intentionally short — expand with local team policies (e.g., how often to regenerate the LLM index, embedding workflows) as the docs evolve.