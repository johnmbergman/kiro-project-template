# Hooks

Automated triggers that run when matching files are edited. Hooks let Kiro react to changes in real time — updating docs, running checks, or flagging issues.

## Files

| Hook | Trigger | Action |
|------|---------|--------|
| `kiro-readme-sync.kiro.hook` | `.kiro/` config files | Keeps `.kiro/README.md` in sync |
| `update-docs-on-change.kiro.hook` | `src/**/*.ts(x)` | Updates docs for meaningful source changes |

## How Hooks Work

Each `.kiro.hook` file is a JSON object with:

- **`enabled`** — `true` or `false` to toggle the hook
- **`name`** — Human-readable name
- **`when.type`** — Trigger type (e.g., `fileEdited`)
- **`when.patterns`** — Glob patterns for files that trigger the hook
- **`then.type`** — Action type (e.g., `askAgent`)
- **`then.prompt`** — Instructions for the agent when triggered

## Adding a New Hook

Create a `.kiro.hook` file in this directory:

```json
{
  "enabled": true,
  "name": "My Hook",
  "description": "What this hook does.",
  "version": "1",
  "when": {
    "type": "fileEdited",
    "patterns": ["src/**/*.ts"]
  },
  "then": {
    "type": "askAgent",
    "prompt": "A file was edited. Do something useful."
  }
}
```
