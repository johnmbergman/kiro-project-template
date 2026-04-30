# Settings

Configuration files for Kiro CLI and IDE behavior.

## Files

| File | Purpose |
|------|---------|
| `cli.json` | Sets the default chat agent for `kiro-cli chat` |

## cli.json

```json
{
  "chat.defaultAgent": "coder"
}
```

This tells Kiro CLI to use the `coder` agent by default when starting a chat session.
