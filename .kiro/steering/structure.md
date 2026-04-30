# Project Structure

<!-- TODO: Replace with your actual project layout -->

```
my-project/
├── src/                    # Application source code
│   ├── controllers/        # Request handlers
│   ├── models/             # Data models
│   ├── services/           # Business logic
│   └── utils/              # Shared utilities
├── test/                   # Tests
├── docs/                   # Documentation
└── README.md
```

## Architecture Patterns

<!-- TODO: Define your architecture conventions -->

- Controllers handle HTTP concerns (validation, response codes).
- Services contain business logic.
- Models define data structures and database interactions.
- Keep layers separated — controllers should not access the database directly.
