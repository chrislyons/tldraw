# Architecture overview notes

## Core design philosophy

The tldraw architecture follows a **layered approach** where each layer has a single responsibility and depends only on layers below it. This enables:

1. **Incremental adoption** - Use just the editor, or the full SDK
2. **Extensibility** - Custom shapes, tools, and UI at any layer
3. **Performance** - Fine-grained reactivity with minimal re-renders
4. **Testability** - Each layer can be tested independently

## Layer breakdown

### User interface layer

Entry points for users:
- **Web browser** - Main React application
- **VSCode extension** - Embedded editor for .tldr files
- **Mobile browser** - Responsive touch-optimized interface

### SDK layer (@tldraw/tldraw)

The "batteries included" package that most developers use:

**UI System**
- Complete responsive UI with toolbar, panels, menus
- WebGL-accelerated minimap for large documents
- Fully customizable via `components` prop

**Shape System**
- 12+ default shape types (text, draw, geo, arrow, note, frame, etc.)
- Each shape has a `ShapeUtil` class defining:
  - Geometry calculation
  - React component rendering
  - Interaction handlers (resize, rotate)
  - Serialization and validation

**Tool System**
- Hierarchical state machines (`StateNode`)
- Event-driven with pointer, keyboard, tick handlers
- SelectTool has 10+ child states for different interactions

### Editor core (@tldraw/editor)

The foundational canvas engine:

**Editor Class**
- Central orchestrator for all functionality
- Event emitter for state changes
- API surface for programmatic control

**Manager System**
- `HistoryManager` - Undo/redo with branching
- `SnapManager` - Grid and shape snapping
- `FocusManager` - Keyboard event routing
- `TextManager` - Text measurement and rendering
- `ClickManager` - Multi-click detection

**Geometry System**
- `Vec` - 2D vector math operations
- `Mat` - 2D transformation matrices
- `Geometry2d` classes for hit testing and bounds

**Binding System**
- Relationships between shapes (arrows to targets)
- Automatic updates when connected shapes change
- Visual indicators for binding states

### Reactive state layer

**Signals System (@tldraw/state)**

Custom reactivity implementation similar to MobX/SolidJS:

```typescript
const count = atom('count', 0)
const doubled = computed('doubled', () => count.get() * 2)
react('logger', () => console.log(doubled.get()))
```

Key features:
- **Atoms** - Mutable state containers
- **Computed** - Lazily evaluated derived values
- **Effects** - Side effects that react to changes
- **Transactions** - Atomic batched updates

**Store System (@tldraw/store)**

Reactive record database built on signals:
- Type-safe record storage with validation
- Reactive queries with automatic index updates
- Side effects for lifecycle hooks
- Migration system for schema evolution

### Collaboration layer

**Client-side (@tldraw/sync)**

React hooks for multiplayer:
- `useSync` - Production server integration
- `useSyncDemo` - Quick prototyping with demo server
- Connection state management
- Presence system (cursors, selections)

**Server-side (sync-worker)**

Cloudflare Workers infrastructure:
- **Durable Objects** - Stateful room management
- **WebSocket server** - Real-time message handling
- **PostgresReplicator** - Database change streaming

**Data storage**
- **PostgreSQL** - User accounts, file metadata
- **R2** - Room snapshots, uploaded assets
- **KV** - Indexes and mappings

## Key architectural patterns

### Reactive updates

All state changes flow through the reactive system:
1. User action updates an Atom
2. Computed values invalidate lazily
3. Effects run when their dependencies change
4. React components re-render via `useComputed`

This ensures minimal work on each update.

### State machine tools

Tools use hierarchical state machines:
```
SelectTool
├── Idle (default state)
├── Brushing (drag selection)
├── Translating (moving shapes)
├── Resizing (resize handles)
├── Rotating (rotation handle)
└── EditingShape (text editing)
```

Each state handles its own events and transitions.

### Component override system

Every UI component can be replaced:
```typescript
<Tldraw
  components={{
    Toolbar: MyCustomToolbar,
    StylePanel: null, // Hide entirely
  }}
/>
```

### Store record pattern

All data is stored as typed records:
```typescript
interface TLShape extends BaseRecord<'shape'> {
  type: string
  x: number
  y: number
  rotation: number
  props: object
}
```

This enables:
- Type-safe queries
- Automatic validation
- Schema migrations
- Efficient diffing

## Technology choices

### Why custom signals?

Built specifically for tldraw's needs:
- Fine-grained dependency tracking
- Memory-efficient for large documents
- History buffer support for undo/redo
- No external dependencies

### Why Cloudflare Workers?

For sync infrastructure:
- Global edge deployment (low latency)
- Durable Objects for stateful compute
- Built-in WebSocket support
- R2 for cost-effective storage

### Why React?

Primary UI framework:
- Large ecosystem
- Component model fits well
- Good TypeScript support
- Team expertise

## Performance considerations

### Rendering

- **Viewport culling** - Only render visible shapes
- **Geometry caching** - Memoize expensive calculations
- **React.memo** - Prevent unnecessary component re-renders
- **WebGL minimap** - Hardware-accelerated overview

### State updates

- **Batched transactions** - Combine multiple updates
- **Lazy computation** - Compute only when accessed
- **Efficient diffing** - Track only changed records

### Network

- **Binary protocol** - Efficient message encoding
- **Differential sync** - Only send changes
- **Presence throttling** - Limit cursor updates

## Extensibility points

### Adding custom shapes

1. Define type in schema
2. Create ShapeUtil class
3. Create tool (optional)
4. Register with editor

### Adding custom tools

1. Create StateNode class
2. Define state machine
3. Handle events
4. Register with editor

### Customizing UI

1. Create replacement component
2. Pass via `components` prop
3. Use tldraw hooks for state access

### Integrating with backend

1. Implement asset store interface
2. Create server compatible with sync protocol
3. Use `useSync` hook with custom URI
