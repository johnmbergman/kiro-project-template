# Design: Example Feature

<!-- Technical design for the feature defined in requirements.md -->

## Approach

High-level description of the technical approach.

## Data Model

<!-- Define any new or modified data structures -->

```typescript
interface ExampleItem {
  id: string;
  name: string;
  createdAt: string;
}
```

## API Contract

<!-- Define any new or modified endpoints -->

| Method | Path | Description |
|--------|------|-------------|
| GET | `/v1/examples` | List all examples |
| POST | `/v1/examples` | Create a new example |

## Components

<!-- For frontend features, describe the component hierarchy -->

## Dependencies

<!-- List any new dependencies or cross-cutting concerns -->

None.
