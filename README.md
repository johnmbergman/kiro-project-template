# Kiro Project Template

A ready-to-use template for [Kiro](https://kiro.dev) spec-driven development projects. Clone it, fill in the placeholders, and start building with AI-assisted workflows from day one.

## Prerequisites

- [Kiro CLI](https://kiro.dev) (`kiro-cli`) installed
- [Node.js](https://nodejs.org/) 22+ and npm 10+ (adjust to your project's runtime)
- [Git](https://git-scm.com/) 2.x+
- A GitHub account (for pull requests and collaboration)

## Getting Started

### 1. Create your project from this template

Click **"Use this template"** on GitHub, or clone directly:

```bash
git clone https://github.com/johnmbergman/kiro-project-template.git my-project
cd my-project
rm -rf .git && git init
```

### 2. Fill in the steering docs

These files are loaded on every Kiro conversation — they teach the agent about your project. Open each one and replace the `TODO` placeholders:

| File | What to fill in |
|------|-----------------|
| [`.kiro/steering/product.md`](.kiro/steering/product.md) | Your product description, domain entities, key behaviors |
| [`.kiro/steering/tech.md`](.kiro/steering/tech.md) | Your tech stack, frameworks, test setup, build system |
| [`.kiro/steering/structure.md`](.kiro/steering/structure.md) | Your directory layout and architecture patterns |

### 3. Customize the skill files

Skill files in `.kiro/context/` are loaded on demand when the topic is relevant. Update them for your stack:

| File | What to customize |
|------|-------------------|
| [`.kiro/context/commands.md`](.kiro/context/commands.md) | Your build, test, lint, and deploy commands |
| [`.kiro/context/best-practices.md`](.kiro/context/best-practices.md) | Coding standards specific to your project |
| [`.kiro/context/testing-practices.md`](.kiro/context/testing-practices.md) | Test frameworks, naming conventions, performance budget |

### 4. Delete the example spec

The `example-feature` spec demonstrates the three-phase workflow. Remove it once you've reviewed it:

```bash
rm -rf .kiro/specs/example-feature
```

### 5. Create your first real spec

```bash
mkdir .kiro/specs/my-first-feature
```

Then create `requirements.md`, `design.md`, and `tasks.md` inside it — or let Kiro generate them for you.

### 6. Start building

From your project directory, start a Kiro chat session:

```bash
cd my-project
kiro-cli
```

The coder agent is pre-configured as the default. It will automatically load your steering docs and pull in skill files as needed.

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
