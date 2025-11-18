# Data flow notes

## Overview

Data flows through tldraw in a unidirectional pattern, similar to Redux but with fine-grained reactivity. Understanding this flow is essential for debugging and extending tldraw.

## Primary data flows

### 1. User input flow

When a user interacts with the canvas:

```
DOM Event → Editor → StateNode → Store Update → Reactive Update → Re-render
```

**Detailed steps:**

1. **DOM capture** - Browser fires pointer/keyboard event
2. **Editor processing** - Converts screen to page coordinates, determines hit target
3. **Tool dispatch** - Sends event to current tool's StateNode
4. **State handling** - Tool processes event, may transition states
5. **Store mutation** - Tool calls editor methods that update store
6. **Reactive cascade** - Atoms update, computed invalidate
7. **Component update** - React components re-render

### 2. Reactive update flow

When any atom changes:

```
Atom.set() → Epoch increment → Computed invalidation → Effect scheduling → React update
```

**Key concepts:**

- **Epoch** - Global counter that increments on any change
- **Dirty checking** - Computed compares epochs to know if stale
- **Lazy evaluation** - Computed only recalculates when accessed

**Example:**
```typescript
const shapes = atom('shapes', [])
const shapeCount = computed('count', () => shapes.get().length)
const hasShapes = computed('hasShapes', () => shapeCount.get() > 0)

shapes.set([...]) // Epoch: 1 → 2
// shapeCount is now dirty but not computed
// hasShapes is now dirty but not computed

shapeCount.get() // Recomputes, returns new value
// hasShapes is still dirty

hasShapes.get() // Recomputes using cached shapeCount
```

### 3. Store change flow

When records are added/updated/removed:

```
Store method → Validation → AtomMap update → Side effects → History update → Listeners
```

**Side effect order:**
1. `beforeCreate/Change/Delete` - Can modify or reject
2. Record actually stored
3. `afterCreate/Change/Delete` - React to change
4. History accumulator captures diff
5. Listeners notified

### 4. Multiplayer sync flow

For real-time collaboration:

**Outgoing (local → server):**
```
Store change → History listener → Diff creation → WebSocket send → Server apply → Broadcast
```

**Incoming (server → local):**
```
WebSocket receive → Deserialize → Conflict resolution → Store apply → UI update
```

**Presence flow (cursors, selections):**
- Separate from document sync
- Throttled to reduce bandwidth
- Not persisted to history

### 5. Undo/redo flow

When user triggers undo:

```
HistoryManager.undo() → Get previous diff → Reverse changes → Apply to store → UI update
```

**Mark system:**
```typescript
editor.history.mark('before-delete')
editor.deleteShapes(selectedIds)
// User can now undo back to 'before-delete' mark
```

## State transformation points

### Event normalization

Raw DOM events are transformed to tldraw event format:

```typescript
// DOM event
{ clientX: 150, clientY: 200, button: 0 }

// Tldraw event
{
  type: 'pointer',
  name: 'pointer_down',
  target: 'shape',
  shape: shapeUnderPoint,
  point: { x: 100, y: 150 }, // Page coordinates
  pointerId: 1,
  button: 0,
  altKey: false,
  shiftKey: false,
  ctrlKey: false,
}
```

### Coordinate systems

Multiple coordinate systems in use:

1. **Screen** - Browser viewport pixels
2. **Client** - Canvas element relative
3. **Page** - Document space (affected by camera)

**Transformations:**
```typescript
const pagePoint = editor.screenToPage(screenPoint)
const screenPoint = editor.pageToScreen(pagePoint)
```

### Shape props vs. geometry

Shapes store props, geometry is derived:

```typescript
// Stored in record
shape.props = { w: 100, h: 50 }

// Computed on demand
const geometry = shapeUtil.getGeometry(shape)
// Returns Rectangle2d with bounds, center, vertices, etc.
```

## Data storage locations

### Client-side

1. **TLStore (memory)** - All active document data
2. **IndexedDB** - Persisted snapshots for offline
3. **URL params** - Camera position, selected shapes

### Server-side

1. **Durable Objects** - Active room state (memory)
2. **R2** - Persisted room snapshots
3. **PostgreSQL** - User accounts, file metadata
4. **KV** - Indexes, mappings

## Common data flow patterns

### Creating a shape

```typescript
// 1. User clicks with draw tool
onPointerDown(info) {
  // 2. Create shape via editor
  this.editor.createShape({
    type: 'draw',
    x: info.point.x,
    y: info.point.y,
    props: { segments: [], size: 'm', color: 'black' }
  })
}

// 3. Store validates and stores
store.put([shape])

// 4. Side effects run (e.g., add to page)
sideEffects.afterCreate(shape)

// 5. Computed values update (bounds, etc.)
currentPageShapeIds.get() // Invalidated

// 6. React re-renders
<Shape shape={shape} /> // New component instance
```

### Updating selection

```typescript
// 1. User clicks shape with select tool
onPointerDown(info) {
  // 2. Update selection atom
  this.editor.select(info.shape.id)
}

// 3. Selection atom updates
selectedShapeIds.set(new Set([shapeId]))

// 4. Computed values cascade
selectedShapes.get() // Invalidated
selectionBounds.get() // Invalidated

// 5. UI components update
<SelectionBox /> // Re-renders with new bounds
<StylePanel /> // Shows selected shape styles
```

### Syncing with server

```typescript
// 1. Local change
editor.updateShape(id, { props: { color: 'red' } })

// 2. Store creates diff
const diff = { updated: { [id]: [oldShape, newShape] } }

// 3. Sync client sends
syncClient.sendMessage({ type: 'push', diff })

// 4. Server applies and broadcasts
room.broadcastMessage({ type: 'push', diff, clientId: sender })

// 5. Other clients receive
// Skip if from self, otherwise apply
store.applyDiff(diff)
```

## Debugging data flow

### Tracing reactive updates

```typescript
// In a computed derivation
const result = computed('myComputed', () => {
  whyAmIRunning() // Prints dependency tree
  return expensiveCalculation()
})
```

### Monitoring store changes

```typescript
editor.store.listen((entry) => {
  console.log('Changes:', entry.changes)
  console.log('Source:', entry.source) // 'user' or 'remote'
})
```

### Inspecting tool state

```typescript
console.log(editor.root.path) // Current tool state path
// e.g., "select.idle" or "draw.drawing"
```

## Performance considerations

### Batching updates

Multiple changes should be batched:

```typescript
// Bad - triggers multiple updates
shapes.forEach(id => editor.updateShape(id, { props }))

// Good - single update
editor.batch(() => {
  shapes.forEach(id => editor.updateShape(id, { props }))
})
```

### Avoiding unnecessary computation

Use `__unsafe__getWithoutCapture` for reads that shouldn't create dependencies:

```typescript
const result = computed('result', () => {
  const important = importantAtom.get() // Dependency

  // Don't recreate when metadata changes
  const metadata = unsafe__withoutCapture(() => metadataAtom.get())

  return calculate(important, metadata)
})
```

### Efficient queries

Use indexes for frequent lookups:

```typescript
// Instead of filtering all shapes
const arrows = shapes.filter(s => s.type === 'arrow')

// Use indexed query
const arrows = store.query.ids('shape').get()
```
