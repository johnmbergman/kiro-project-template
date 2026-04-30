# Context (Skill Files)

On-demand knowledge files that Kiro loads only when the conversation topic is relevant. This keeps the agent's context lean while still providing deep expertise when needed.

## Files

| File | Trigger Topic | Covers |
|------|---------------|--------|
| `best-practices.md` | API, infrastructure, or backend work | Code standards, API design, security, performance |
| `testing-practices.md` | Writing or debugging tests | Test frameworks, naming conventions, performance budget |
| `commands.md` | Build, test, or deploy tasks | CLI commands for all project tasks |

## How Skill Files Work

Skill files are referenced in agent definitions with the `skill://` prefix:

```json
"resources": [
  "skill://../context/best-practices.md"
]
```

Unlike `file://` resources (steering docs) which are always loaded, `skill://` resources are only injected when Kiro determines the conversation topic matches the skill's `name` and `description` frontmatter.

## Adding a New Skill File

1. Create a markdown file in this directory
2. Add YAML frontmatter with `name` and `description`
3. Reference it in your agent's `resources` array with `skill://` prefix

```markdown
---
name: my-skill
description: When to load this skill. Be specific about the trigger topics.
---

# Skill Content Here
```
