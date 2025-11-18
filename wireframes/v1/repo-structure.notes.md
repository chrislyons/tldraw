# Repository structure notes

## Overview

The tldraw monorepo is organized using Yarn Berry workspaces with a custom incremental build system called LazyRepo. The codebase supports both the open-source SDK and the commercial tldraw.com application.

## Directory structure rationale

### apps/ - Production applications

This directory contains all deployable applications:

- **dotcom/** - The complete tldraw.com stack, organized as microservices:
  - `client/` - React SPA with Vite, handles all user interactions
  - `sync-worker/` - Core multiplayer engine using Cloudflare Durable Objects
  - `asset-upload-worker/` - Handles file uploads to R2 storage
  - `image-resize-worker/` - On-demand image optimization (AVIF/WebP)
  - `zero-cache/` - Rocicorp Zero for optimistic client-server sync
  - `fairy-worker/` - AI features powered by Claude

- **examples/** - The primary development environment with 130+ examples demonstrating SDK capabilities. This is where most SDK development and testing happens.

- **docs/** - Documentation site at tldraw.dev, built with Next.js

- **vscode/** - VSCode extension for editing .tldr files directly

### packages/ - Core SDK libraries

Organized in dependency layers:

1. **Reactive state layer** (foundation):
   - `state/` - Custom signals implementation (Atom, Computed)
   - `state-react/` - React bindings for state
   - `store/` - Reactive record database built on state

2. **Schema layer**:
   - `tlschema/` - Type definitions with validators and migrations
   - `validate/` - Lightweight runtime validation

3. **Core SDK layer**:
   - `editor/` - Pure canvas engine without UI or shapes
   - `tldraw/` - Complete SDK with all features

4. **Sync layer**:
   - `sync-core/` - Protocol implementation
   - `sync/` - React hooks for multiplayer

### templates/ - Starter projects

Framework-specific templates for developers:
- `vite/` - Fastest way to start (recommended)
- `nextjs/` - Server-side rendering support
- `sync-cloudflare/` - Reference multiplayer implementation

### internal/ - Development infrastructure

Build automation, shared configs, and monitoring tools not published to npm.

## Key architectural decisions

### Package layering

The packages are carefully layered to minimize coupling:
- `state` has zero tldraw dependencies
- `store` depends only on `state`
- `editor` depends on `store`, `state`, `tlschema`
- `tldraw` depends on everything but wraps it cleanly

This allows developers to use lower-level packages for custom implementations.

### Monorepo benefits

1. **Atomic changes** - Update SDK and apps together
2. **Shared tooling** - One ESLint, TypeScript, test config
3. **Integration testing** - Test SDK changes against real apps
4. **Version consistency** - All packages at 3.15.1

### Build system (LazyRepo)

Custom incremental build with:
- File-based cache invalidation
- Parallel execution where possible
- Automatic dependency ordering
- Fast rebuilds during development

## Where to find things

### Adding a new shape
Look at `packages/tldraw/src/lib/shapes/` for examples. Each shape has:
- `ShapeUtil.tsx` - Rendering and behavior
- `ShapeTool.ts` - Creation tool
- Tool states (Idle, Pointing, etc.)

### Adding a new tool
Look at `packages/tldraw/src/lib/tools/`. Tools are StateNode hierarchies with event handlers.

### Modifying the UI
All UI components are in `packages/tldraw/src/lib/ui/`. Every component can be overridden via the `components` prop.

### Working on multiplayer
- Client-side: `packages/sync/`
- Server-side: `apps/dotcom/sync-worker/`

### Configuration files
- `lazy.config.ts` - Build system configuration
- `package.json` (root) - Workspace definitions
- `tsconfig.json` files throughout for TypeScript

## Development workflow

1. `yarn install` - Install all dependencies
2. `yarn dev` - Start examples app (main development)
3. Make changes in packages
4. Changes hot-reload in examples app
5. `yarn typecheck` - Validate types before committing
6. `yarn test run` - Run tests from package directory

## Common patterns

### CONTEXT.md files
Each significant directory has a CONTEXT.md file explaining its purpose and architecture. Always read these when working in a new area.

### Test location
Tests are colocated with source files as `*.test.ts` or in `src/test/` directories.

### Asset management
All icons, fonts, and translations are centralized in `packages/assets/`. Run `yarn refresh-assets` after changes.
