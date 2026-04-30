# Kiro Specs — Organization Guide

## What is a Spec?

A spec is a feature broken into three phases:

1. **`requirements.md`** — What the feature does, acceptance criteria, user stories
2. **`design.md`** — Technical approach, data models, API contracts, component structure
3. **`tasks.md`** — Ordered implementation checklist with checkboxes

## Directory Structure

Each spec lives in its own directory under `.kiro/specs/`:

```
.kiro/specs/
├── my-first-feature/
│   ├── requirements.md
│   ├── design.md
│   └── tasks.md
└── another-feature/
    ├── requirements.md
    ├── design.md
    └── tasks.md
```

## Naming Convention

Use descriptive kebab-case names. For multi-workspace projects, prefix with the target workspace:

```
{workspace}-{feature-name}
```

Examples: `backend-user-auth`, `frontend-dashboard`, `infrastructure-database`

## Rules

1. A spec should only modify files within its target scope.
2. If a feature requires changes in multiple areas, create one spec per area.
3. Completed specs should have all task checkboxes checked.
4. Keep specs to ~10 or fewer top-level tasks. If you need more, split the scope.
5. Use `depends-on: <spec-name>` in `requirements.md` to declare dependencies between specs.

## Spec Inventory

<!-- Specs will be listed here as they are created -->

_No specs yet. Create your first spec to get started._
