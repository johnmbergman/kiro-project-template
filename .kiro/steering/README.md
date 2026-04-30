# Steering Docs

Always-loaded project context that is injected into every agent conversation. These files give the agent baseline understanding of your product, tech stack, and codebase structure.

## Files

| File | Purpose |
|------|---------|
| `product.md` | Product vision, domain model, core behaviors |
| `tech.md` | Tech stack, frameworks, build system, testing |
| `structure.md` | Directory layout, architecture patterns |

## How Steering Docs Work

Steering docs are referenced in agent definitions with the `file://` prefix:

```json
"resources": [
  "file://../steering/product.md",
  "file://../steering/tech.md",
  "file://../steering/structure.md"
]
```

Unlike skill files (`skill://`), steering docs are loaded on **every** conversation. Keep them concise and high-signal — they consume context window on every interaction.

## Guidelines

- Keep each file focused on one concern (product, tech, or structure)
- Use tables and lists for quick scanning — the agent reads these on every turn
- Update these when your stack, architecture, or domain model changes
- Avoid duplicating information across files
