# Agents

Agent definitions that configure Kiro's AI behavior for this project.

## Files

| File | Description |
|------|-------------|
| `coder.json` | Primary development agent — handles all coding tasks |

## How Agents Work

Each agent JSON file defines:

- **`name`** — Identifier used to invoke the agent
- **`prompt`** — Path to the system prompt markdown file (in `../prompts/`)
- **`tools`** — Tools the agent can use (file read/write, search, terminal, etc.)
- **`resources`** — Steering docs (`file://`) loaded every conversation, skill files (`skill://`) loaded on demand
- **`hooks`** — Commands to run when the agent starts (e.g., check runtime versions)
- **`welcomeMessage`** — Greeting shown when the agent is activated

## Adding a New Agent

1. Create a prompt file in `.kiro/prompts/my-agent.md`
2. Create an agent definition in `.kiro/agents/my-agent.json`
3. Reference the prompt via `"prompt": "file://../prompts/my-agent.md"`
4. Add relevant steering docs and skill files to `resources`
