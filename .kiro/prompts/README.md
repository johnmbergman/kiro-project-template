# Prompts

System prompts that define agent behavior. Each agent references a prompt file that sets its personality, expertise, and operating rules.

## Files

| File | Used By | Purpose |
|------|---------|---------|
| `coder.md` | `agents/coder.json` | Primary development agent prompt |

## How Prompts Work

Prompts are markdown files referenced from agent definitions:

```json
"prompt": "file://../prompts/coder.md"
```

The prompt content is injected as the agent's system instructions. It should define:

- The agent's role and expertise
- Key principles and constraints
- Project-specific rules (e.g., "don't modify tests unless asked")

## Adding a New Prompt

1. Create a markdown file in this directory
2. Reference it from an agent definition in `.kiro/agents/`
3. Keep prompts focused — general project knowledge belongs in steering docs, not prompts
