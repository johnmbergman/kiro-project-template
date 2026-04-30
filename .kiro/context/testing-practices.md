---
name: testing-practices
description: Testing conventions and patterns. Use when writing, debugging, or optimizing tests.
---

# Testing Practices

## Performance Budget

- Every individual test must complete in 2 seconds or less.
- Full test suite must finish in 30 seconds or less.
- Avoid heavy setup/teardown and unnecessary I/O.

## Naming Conventions

- Unit tests: `*.test.ts(x)` — co-located with source or under `test/`
- Integration tests: `*.integration.test.ts` — under `test/integration/`
- Property-based tests: `*.property.test.ts(x)`

## Principles

- Test behavior, not implementation. Tests should survive refactors.
- Mock external dependencies (databases, APIs, file system) — never hit real services in unit tests.
- Each test should be independent — no shared mutable state between tests.
- Use descriptive test names that explain the expected behavior: `it('returns 404 when item does not exist')`.
- Prefer `toEqual` for value comparison, `toBe` for identity/primitives.
- Keep test files focused — one test file per source module.
