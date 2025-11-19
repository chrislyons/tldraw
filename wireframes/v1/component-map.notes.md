# Component map notes

## Core component responsibilities

### Editor class

**Location:** `packages/editor/src/lib/editor/Editor.ts`

The central orchestrator that ties everything together:

**Primary responsibilities:**
- Coordinate between store, tools, and rendering
- Provide the main API surface for developers
- Manage camera, viewport, and selection state
- Dispatch events to the tool state machine
- Handle clipboard, drag-drop, and external content

**Key methods developers use:**
```typescript
editor.createShape({ type: 'geo', x: 100, y: 100 })
editor.updateShape(id, { props: { w: 200 } })
editor.setCurrentTool('draw')
editor.zoomToFit()
editor.getSelectedShapes()
```

### TLStore

**Location:** `packages/store/src/lib/Store.ts`

Reactive record database for all document data:

**Primary responsibilities:**
- Store all shapes, pages, assets as typed records
- Provide reactive queries with automatic updates
- Manage change history for undo/redo
- Run side effects on record lifecycle events
- Serialize/deserialize for persistence

**Record types stored:**
- `TLShape` - All shape instances
- `TLPage` - Page definitions
- `TLAsset` - Image/video/bookmark metadata
- `TLDocument` - Document-level settings
- `TLInstancePageState` - Per-page view state
- `TLPointer` - Pointer position
- `TLCamera` - Camera transform

### StateNode

**Location:** `packages/editor/src/lib/editor/tools/StateNode.ts`

Hierarchical state machine for tools:

**Primary responsibilities:**
- Handle user input events (pointer, keyboard, tick)
- Manage state transitions between tool states
- Coordinate child states for complex tools
- Update editor state based on interactions

**Example state hierarchy (SelectTool):**
```
SelectTool
├── Idle
├── PointingCanvas
├── PointingShape
├── PointingHandle
├── Brushing
├── Translating
│   ├── Translating (moving)
│   └── Cloning
├── Resizing
├── Rotating
├── Cropping
│   ├── Idle
│   └── PointingCropHandle
└── EditingShape
```

### ShapeUtil

**Location:** `packages/editor/src/lib/editor/shapes/ShapeUtil.ts`

Abstract base class for shape behavior:

**Primary responsibilities:**
- Define shape geometry for hit testing
- Render shape component and indicator
- Handle resize, rotate, translate interactions
- Define editing capabilities
- Serialize to external formats (SVG, etc.)

**Required methods:**
```typescript
class MyShapeUtil extends ShapeUtil<MyShape> {
  static type = 'my-shape'

  getGeometry(shape) {
    return new Rectangle2d({ width: shape.props.w, height: shape.props.h })
  }

  component(shape) {
    return <div>{shape.props.text}</div>
  }

  indicator(shape) {
    return <rect width={shape.props.w} height={shape.props.h} />
  }
}
```

### BindingUtil

**Location:** `packages/editor/src/lib/editor/bindings/BindingUtil.ts`

Manages relationships between shapes:

**Primary responsibilities:**
- Define binding behavior (e.g., arrow to shape)
- Handle lifecycle (create, update, delete)
- Provide visual indicators

**Example (ArrowBindingUtil):**
- Connects arrow endpoints to shapes
- Updates arrow path when shape moves
- Shows binding indicator on hover

## State management components

### Atom

**Location:** `packages/state/src/lib/Atom.ts`

Mutable reactive state container:

```typescript
const count = atom('count', 0)
count.get() // 0
count.set(5) // Updates all dependents
```

**Key features:**
- Fine-grained reactivity
- History buffer for diffs
- Custom equality checking
- Transaction support

### Computed

**Location:** `packages/state/src/lib/Computed.ts`

Derived reactive value:

```typescript
const doubled = computed('doubled', () => count.get() * 2)
doubled.get() // Only recomputes if count changed
```

**Key features:**
- Lazy evaluation
- Automatic dependency tracking
- Epoch-based dirty checking
- Diff-based incremental updates

### EffectScheduler

**Location:** `packages/state/src/lib/EffectScheduler.ts`

Manages side effects:

```typescript
react('logger', () => {
  console.log(count.get()) // Runs when count changes
})
```

**Key features:**
- Automatic dependency tracking
- Pluggable scheduling (immediate, RAF)
- Cleanup on disposal

## Store infrastructure

### StoreQueries

**Location:** `packages/store/src/lib/StoreQueries.ts`

Reactive indexes for efficient querying:

```typescript
// Get all shapes by type
const geoShapes = store.query.ids('shape')

// Index shapes by parentId
const byParent = store.query.index('shape', 'parentId')
```

**Key features:**
- Incremental index updates via diffs
- Type-safe queries
- Reactive results

### StoreSideEffects

**Location:** `packages/store/src/lib/StoreSideEffects.ts`

Lifecycle hooks for records:

```typescript
store.sideEffects.registerAfterCreateHandler('shape', (shape) => {
  // Update related data when shape created
})
```

**Use cases:**
- Auto-update binding targets
- Validate constraints
- Sync external state

### HistoryManager

**Location:** `packages/editor/src/lib/editor/managers/HistoryManager.ts`

Undo/redo functionality:

```typescript
editor.history.mark('before-operation')
// ... make changes
editor.history.undo() // Reverts to mark
```

**Key features:**
- Named marks for semantic points
- Bail to mark (discard pending changes)
- Separate command/document history

## Sync components

### TLSyncClient

**Location:** `packages/sync-core/src/lib/TLSyncClient.ts`

Client-side sync manager:

**Primary responsibilities:**
- Maintain WebSocket connection
- Send local changes to server
- Apply remote changes to store
- Manage presence (cursor, selection)

### TLSocketRoom

**Location:** `apps/dotcom/sync-worker/src/TLDrawDurableObject.ts`

Server-side room manager:

**Primary responsibilities:**
- Accept WebSocket connections
- Broadcast changes to all clients
- Persist room state to R2
- Manage sessions and cleanup

## UI components

### TldrawEditor

**Location:** `packages/editor/src/lib/TldrawEditor.tsx`

Main React component for editor:

```typescript
<TldrawEditor
  store={myStore}
  shapeUtils={[MyShapeUtil]}
  tools={[MyTool]}
  onMount={(editor) => {
    editor.setCurrentTool('select')
  }}
/>
```

### TldrawUi

**Location:** `packages/tldraw/src/lib/ui/TldrawUi.tsx`

Complete UI system:

```typescript
<Tldraw
  components={{
    Toolbar: MyCustomToolbar, // Override
    StylePanel: null, // Hide
  }}
/>
```

**Overridable components:**
- Toolbar, ContextMenu, KeyboardShortcuts
- StylePanel, ActionsMenu, PageMenu
- NavigationPanel, Minimap
- HelpMenu, MainMenu
- Toasts, Dialogs

## Common patterns

### Creating a custom shape

```typescript
// 1. Define type
interface MyShape extends TLBaseShape<'my-shape', { w: number; h: number; text: string }> {}

// 2. Create ShapeUtil
class MyShapeUtil extends ShapeUtil<MyShape> {
  static type = 'my-shape'

  getDefaultProps() {
    return { w: 100, h: 100, text: '' }
  }

  getGeometry(shape) {
    return new Rectangle2d({ width: shape.props.w, height: shape.props.h })
  }

  component(shape) {
    return <div style={{ width: shape.props.w, height: shape.props.h }}>{shape.props.text}</div>
  }

  indicator(shape) {
    return <rect width={shape.props.w} height={shape.props.h} />
  }
}

// 3. Register
<Tldraw shapeUtils={[MyShapeUtil]} />
```

### Creating a custom tool

```typescript
class StampTool extends StateNode {
  static id = 'stamp'

  onEnter() {
    this.editor.setCursor({ type: 'cross' })
  }

  onPointerDown(info) {
    this.editor.createShape({
      type: 'my-shape',
      x: info.point.x - 50,
      y: info.point.y - 50,
    })
  }
}

// Register
<Tldraw tools={[StampTool]} />
```

### Subscribing to changes

```typescript
// Using store listener
editor.store.listen((entry) => {
  for (const record of Object.values(entry.changes.added)) {
    console.log('Added:', record)
  }
})

// Using computed
const shapeCount = computed('shapeCount', () => {
  return editor.getCurrentPageShapeIds().size
})
```
