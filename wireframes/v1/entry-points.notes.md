# Entry points notes

## SDK entry points

### React components

#### `<Tldraw />`

**Location:** `packages/tldraw/src/lib/Tldraw.tsx`

The main entry point for most developers:

```typescript
import { Tldraw } from 'tldraw'
import 'tldraw/tldraw.css'

function App() {
  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <Tldraw
        onMount={(editor) => {
          editor.setCurrentTool('draw')
        }}
      />
    </div>
  )
}
```

**Key props:**
- `store` - External store instance
- `shapeUtils` - Additional shape types
- `tools` - Additional tools
- `components` - UI overrides
- `onMount` - Initialization callback
- `persistenceKey` - LocalStorage key for persistence

#### `<TldrawEditor />`

**Location:** `packages/editor/src/lib/TldrawEditor.tsx`

Editor without default UI, shapes, or tools:

```typescript
import { TldrawEditor, createTLStore } from '@tldraw/editor'
import '@tldraw/editor/editor.css'

function CustomApp() {
  const store = createTLStore({
    shapeUtils: [MyShapeUtil],
  })

  return (
    <TldrawEditor
      store={store}
      tools={[MyTool]}
      onMount={handleMount}
    />
  )
}
```

#### `<TldrawImage />`

Static image rendering for exports:

```typescript
import { TldrawImage } from 'tldraw'

function Thumbnail({ snapshot }) {
  return (
    <TldrawImage
      snapshot={snapshot}
      pageId={pageId}
      format="png"
      scale={0.5}
    />
  )
}
```

### React hooks

#### `useEditor()`

Get the current Editor instance from context:

```typescript
function MyComponent() {
  const editor = useEditor()

  return (
    <button onClick={() => editor.setCurrentTool('draw')}>
      Draw
    </button>
  )
}
```

#### `useSync()` / `useSyncDemo()`

Connect to multiplayer server:

```typescript
function MultiplayerApp() {
  const store = useSync({
    uri: 'wss://myserver.com/sync/room-123',
    assets: myAssetStore,
    userInfo: { id: 'user-1', name: 'Alice' }
  })

  if (store.status === 'loading') return <Loading />
  if (store.status === 'error') return <Error error={store.error} />

  return <Tldraw store={store.store} />
}
```

#### `useValue()`

Subscribe to reactive values:

```typescript
function ShapeCount() {
  const count = useValue(
    'shape count',
    () => editor.getCurrentPageShapeIds().size,
    [editor]
  )

  return <div>Shapes: {count}</div>
}
```

### Utility functions

#### `createTLStore()`

Create a store instance manually:

```typescript
const store = createTLStore({
  shapeUtils: [...defaultShapeUtils, MyShapeUtil],
  initialData: savedData,
})
```

#### `getSnapshot()` / `loadSnapshot()`

Serialize/deserialize state:

```typescript
// Save
const snapshot = editor.store.getSnapshot()
localStorage.setItem('drawing', JSON.stringify(snapshot))

// Load
const saved = JSON.parse(localStorage.getItem('drawing'))
editor.store.loadSnapshot(saved)
```

## CLI entry points

### `npm create tldraw`

Scaffolding new projects:

```bash
npm create tldraw@latest my-app
# or
yarn create tldraw my-app
```

Interactive prompts for:
- Framework (Vite, Next.js, etc.)
- TypeScript or JavaScript
- Package manager

### Development commands

```bash
# Start development (examples app)
yarn dev

# Start specific apps
yarn dev-app      # tldraw.com client
yarn dev-docs     # Documentation site
yarn dev-vscode   # VSCode extension

# Build all packages
yarn build

# Run tests in package
cd packages/editor && yarn test run

# Type checking
yarn typecheck

# Linting
yarn lint
```

## API endpoints (tldraw.com)

### File management

**Create file:**
```
POST /app/tldr
Body: { snapshots: [{ name: 'Untitled', data: snapshot }] }
Response: { files: [{ id, slug }] }
```

**Get file:**
```
GET /app/file/:fileId
Response: { file: TlaFile, room: RoomData }
```

### Real-time sync

**Room WebSocket:**
```
WS /app/file/:fileId
Query: ?sessionId=xxx&storeId=yyy
Protocol: TLSyncProtocol messages
```

**User data sync:**
```
WS /app/:userId/connect
Protocol: Zero (Rocicorp) sync protocol
```

### Asset management

**Upload:**
```
POST /app/uploads/:objectName
Body: Binary file data
Response: { url: string }
```

**Get asset:**
```
GET /app/uploads/:objectName
Response: Binary file data (optimized)
```

## Event handlers

### Editor events

```typescript
<Tldraw
  onMount={(editor) => {
    // Editor is ready
    editor.setCurrentTool('select')
  }}
  onChange={(store) => {
    // Store changed
    console.log('Changes:', store)
  }}
/>
```

### Tool event handlers

In custom StateNode classes:

```typescript
class MyTool extends StateNode {
  onEnter(info) {
    // Tool became active
  }

  onExit(info) {
    // Tool became inactive
  }

  onPointerDown(info) {
    // Mouse/touch start
  }

  onPointerMove(info) {
    // Movement
  }

  onPointerUp(info) {
    // Release
  }

  onKeyDown(info) {
    // Keyboard
  }

  onDoubleClick(info) {
    // Double click
  }

  onTick() {
    // Animation frame
  }
}
```

### Store listeners

```typescript
const unsubscribe = editor.store.listen((entry) => {
  // entry.changes - Added/updated/removed records
  // entry.source - 'user' or 'remote'
})
```

## Extension points

### Custom shapes

```typescript
// 1. Define shape type
interface CardShape extends TLBaseShape<'card', {
  w: number
  h: number
  title: string
}> {}

// 2. Create ShapeUtil
class CardShapeUtil extends ShapeUtil<CardShape> {
  static type = 'card'

  getDefaultProps() {
    return { w: 200, h: 100, title: 'Card' }
  }

  getGeometry(shape) {
    return new Rectangle2d({
      width: shape.props.w,
      height: shape.props.h
    })
  }

  component(shape) {
    return (
      <div style={{ width: shape.props.w, height: shape.props.h }}>
        <h3>{shape.props.title}</h3>
      </div>
    )
  }

  indicator(shape) {
    return <rect width={shape.props.w} height={shape.props.h} />
  }
}

// 3. Register
<Tldraw shapeUtils={[CardShapeUtil]} />
```

### Custom tools

```typescript
class StampTool extends StateNode {
  static id = 'stamp'

  onEnter() {
    this.editor.setCursor({ type: 'cross' })
  }

  onPointerDown(info) {
    this.editor.createShape({
      type: 'card',
      x: info.point.x - 100,
      y: info.point.y - 50,
    })
  }
}

<Tldraw tools={[StampTool]} />
```

### UI overrides

```typescript
<Tldraw
  components={{
    // Replace toolbar
    Toolbar: MyToolbar,

    // Hide panels
    StylePanel: null,
    NavigationPanel: null,

    // Custom cursor
    Cursor: MyCursor,
  }}
  overrides={{
    // Add tool to UI
    tools(editor, tools) {
      tools.stamp = {
        id: 'stamp',
        icon: 'stamp-icon',
        label: 'Stamp',
        onSelect() {
          editor.setCurrentTool('stamp')
        }
      }
      return tools
    }
  }}
/>
```

### Content handlers

```typescript
<Tldraw
  onMount={(editor) => {
    // Custom asset source
    editor.registerExternalAssetHandler('url', async ({ url }) => {
      if (url.includes('figma.com')) {
        return await createFigmaEmbed(url)
      }
      return null // Fall through to default
    })

    // Custom paste handler
    editor.registerExternalContentHandler('files', async (content) => {
      for (const file of content.files) {
        if (file.type === 'application/pdf') {
          await importPDF(editor, file)
          return
        }
      }
    })
  }}
/>
```

## Configuration options

### Editor options

```typescript
<TldrawEditor
  options={{
    maxShapes: 4000,
    maxPages: 40,
    defaultSvgPadding: 32,
    animationMediumMs: 320,
  }}
/>
```

### Store options

```typescript
const store = createTLStore({
  shapeUtils: myShapeUtils,
  initialData: savedSnapshot,
  schema: customSchema, // With migrations
})

<Tldraw
  store={store}
  persistenceKey="my-app" // Enable auto-persistence
/>
```

### Sync options

```typescript
const store = useSync({
  uri: 'wss://server/room-id',
  assets: {
    upload: async (asset, file) => {
      // Return { src: url }
    },
    resolve: (asset, context) => {
      // Return optimized URL
    }
  },
  userInfo: {
    id: user.id,
    name: user.name,
    color: user.preferredColor
  }
})
```

### UI options

```typescript
<Tldraw
  assetUrls={{
    fonts: {
      draw: '/fonts/shantell-sans.woff2',
      serif: '/fonts/ibm-plex-serif.woff2',
      // ...
    },
    icons: {
      // Override specific icons
    }
  }}
/>
```

## Environment differences

### Development

- Hot module replacement enabled
- Source maps for debugging
- Verbose logging
- No minification

### Production

- Optimized bundles
- Tree shaking applied
- Compression enabled
- Error tracking (Sentry)

### Testing

- Mock stores available
- TestEditor utility class
- DOM simulation with jsdom
- Playwright for E2E
