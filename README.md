# My Project

> Built with [Kiro](https://kiro.dev) spec-driven development.

## Getting Started

1. Clone this repository
2. Open in Kiro IDE
3. Start building — the `.kiro/` directory is pre-configured with agents, steering docs, and hooks

## Project Structure

```
my-project/
├── .kiro/                  # Kiro AI configuration
│   ├── agents/             # Agent definitions
│   ├── context/            # On-demand skill files
│   ├── hooks/              # Automated triggers on file changes
│   ├── prompts/            # Agent system prompts
│   ├── settings/           # CLI and IDE settings
│   ├── specs/              # Feature specifications
│   └── steering/           # Always-loaded project context
├── src/                    # Application source code
├── test/                   # Tests
├── docs/                   # Documentation
└── README.md
```

## Spec-Driven Development

This project uses Kiro's spec-driven workflow:

1. **Requirements** — Define what the feature does and acceptance criteria
2. **Design** — Technical approach, data models, API contracts
3. **Tasks** — Ordered implementation checklist

Create new specs under `.kiro/specs/{feature-name}/` with `requirements.md`, `design.md`, and `tasks.md`.

See [`.kiro/specs/README.md`](.kiro/specs/README.md) for naming conventions and guidelines.

## License

[MIT](LICENSE)
