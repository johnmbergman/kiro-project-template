# .kiro/ — AI-Powered Development Configuration

This directory configures [Kiro](https://kiro.dev), an AI-powered IDE, to understand and assist with this project. Everything here shapes how the AI agent behaves when writing code, reviewing changes, and managing specs.

## Directory Structure

```
.kiro/
├── agents/          # Agent definitions
├── context/         # On-demand skill files (loaded when relevant)
├── hooks/           # Automated triggers on file changes
├── prompts/         # Agent system prompts
├── settings/        # CLI and IDE configuration
├── specs/           # Feature specifications (requirements → design → tasks)
└── steering/        # Always-loaded project context (product, tech, structure)
```

## Agents

| File | Purpose |
|------|---------|
| `agents/coder.json` | Primary development agent — handles all coding tasks |

The coder agent loads steering docs on every conversation and pulls in skill files on demand based on relevance.

## Steering (Always Loaded)

These files are injected into every agent conversation to provide baseline project understanding:

| File | Purpose |
|------|---------|
| `steering/product.md` | Product vision, domain model, core behaviors |
| `steering/tech.md` | Tech stack, frameworks, build system |
| `steering/structure.md` | Directory layout, architecture patterns |

## Context / Skills (Loaded On Demand)

Skill files are only loaded when the conversation topic is relevant, keeping context lean:

| File | Trigger Topic | Covers |
|------|---------------|--------|
| `context/best-practices.md` | API, infrastructure, or backend work | API design, database patterns, deployment |
| `context/testing-practices.md` | Writing or debugging tests | Test frameworks, conventions, performance budget |
| `context/commands.md` | Build, test, or deploy tasks | CLI commands for all project tasks |

## Hooks (Automated Triggers)

Hooks run automatically when matching files are edited:

| Hook | Trigger | Action |
|------|---------|--------|
| `kiro-readme-sync` | `.kiro/` config files | Keeps this README in sync with the current config |

## Specs

Feature specifications follow a three-phase workflow: requirements → design → tasks.

See [`specs/README.md`](specs/README.md) for naming conventions and guidelines.

## Settings

| File | Purpose |
|------|---------|
| `settings/cli.json` | Sets `coder` as the default chat agent |
