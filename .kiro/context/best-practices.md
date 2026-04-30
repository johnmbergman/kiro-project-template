---
name: best-practices
description: Development best practices for this project. Use when designing APIs, writing infrastructure, or building features.
---

# Code Standards

## General

- Prefer explicit over implicit. Name things clearly.
- Keep functions small and focused — one responsibility per function.
- Handle errors at the appropriate layer. Don't swallow exceptions silently.
- Use early returns to reduce nesting.
- Validate inputs at system boundaries (API handlers, CLI entry points).

## API Design

- Use nouns for resources, HTTP verbs for actions: `GET /v1/items`, `POST /v1/items`.
- Return appropriate status codes: 200, 201, 204, 400, 401, 403, 404, 409.
- Use consistent error response format: `{ "message": "...", "code": "..." }`.
- Version APIs via URL path prefix (`/v1/`).

## Security

- Authenticate and authorize at the boundary, not deep in business logic.
- Never expose internal IDs or stack traces in error responses.
- Use parameterized queries — never interpolate user input into queries.
- Follow least-privilege for all service permissions.

## Performance

- Minimize dependencies. Import only what you need.
- Avoid premature optimization — measure first, then optimize.
- Use appropriate data structures for the access pattern.
