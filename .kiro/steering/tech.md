# Tech Stack & Build System

<!-- TODO: Replace with your actual tech stack -->

## Language & Runtime

- TypeScript ~5.x, targeting ES2020
- Node.js 22+

## Project Structure

| Directory | Purpose |
|-----------|---------|
| `src/` | Application source code |
| `test/` | Tests |
| `docs/` | Documentation |

## Testing

<!-- TODO: Define your test framework and conventions -->

| Scope | Framework | Config |
|-------|-----------|--------|
| Unit | Jest / Vitest | `jest.config.js` or `vite.config.ts` |

### Test Performance Requirements

- Every individual test must complete in 2 seconds or less.
- The full test suite must finish in 30 seconds or less.

## Common Commands

See `.kiro/context/commands.md` for the full command reference.
