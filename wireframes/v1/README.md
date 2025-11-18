# tldraw architecture wireframes (v1)

Comprehensive Mermaid diagram documentation for the tldraw codebase. These diagrams are designed to help developers understand the architecture and get involved in development decisions.

## How to use

Each topic has two files:
- **`.mermaid.md`** - Pure Mermaid syntax for visualization
- **`.notes.md`** - Detailed explanations and context

### Viewing diagrams

The `.mermaid.md` files work directly in:
- [mermaid.live](https://mermaid.live) - Paste contents for interactive viewing
- GitHub - Renders automatically in markdown preview
- VS Code - With Mermaid preview extension

## Contents

| Topic | Description |
|-------|-------------|
| [repo-structure](./repo-structure.mermaid.md) | Complete directory tree and organization |
| [architecture-overview](./architecture-overview.mermaid.md) | High-level system design and layers |
| [component-map](./component-map.mermaid.md) | Detailed component breakdown with APIs |
| [data-flow](./data-flow.mermaid.md) | How data moves through the system |
| [entry-points](./entry-points.mermaid.md) | All ways to interact with the codebase |
| [deployment-infrastructure](./deployment-infrastructure.mermaid.md) | Production infrastructure |

## Version info

- **tldraw version:** 3.15.1
- **Created:** 2024
- **Based on:** CONTEXT.md files throughout the repository

## Quick reference

### Core packages

```
@tldraw/tldraw  → Complete SDK with UI
@tldraw/editor  → Canvas engine only
@tldraw/store   → Reactive database
@tldraw/state   → Signals system
```

### Key patterns

1. **Reactive state** - All state is observable via signals
2. **State machines** - Tools are hierarchical state machines
3. **Record storage** - All data stored as typed records
4. **Layered architecture** - Clear separation of concerns

### Getting started

```bash
# Development
yarn dev              # Start examples app

# Testing
yarn typecheck        # Type checking
yarn test run         # Unit tests

# Building
yarn build            # Build all packages
```

## Contributing

When updating these diagrams:
1. Keep diagrams simple and readable
2. Update both `.mermaid.md` and `.notes.md` files
3. Increment version folder for major changes
4. Test diagrams in mermaid.live before committing

## Related resources

- [CONTEXT.md files](../) - Detailed package documentation
- [tldraw.dev](https://tldraw.dev) - Official documentation
- [examples](../apps/examples) - Code examples
