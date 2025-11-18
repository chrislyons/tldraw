%% tldraw detailed component breakdown
%% Shows module boundaries, responsibilities, and dependencies
%% Version: 3.15.1

classDiagram
    direction TB

    class Editor {
        <<Core Orchestrator>>
        +store: TLStore
        +root: StateNode
        +history: HistoryManager
        +snaps: SnapManager
        +batch(fn): void
        +createShape(props): TLShape
        +updateShape(id, props): void
        +deleteShape(id): void
        +getShape(id): TLShape
        +getSelectedShapes(): TLShape[]
        +setCurrentTool(id): void
        +zoomIn(): void
        +zoomOut(): void
        +pan(dx, dy): void
    }

    class TLStore {
        <<Reactive Database>>
        +schema: StoreSchema
        +history: Atom~number~
        +query: StoreQueries
        +sideEffects: StoreSideEffects
        +get(id): Record
        +put(records): void
        +update(id, fn): void
        +remove(ids): void
        +listen(fn): Unsubscribe
        +getSnapshot(): StoreSnapshot
        +loadSnapshot(snapshot): void
    }

    class StateNode {
        <<Tool State Machine>>
        +id: string
        +children: Map~string, StateNode~
        +parent: StateNode
        +editor: Editor
        +onEnter(info): void
        +onExit(info): void
        +onPointerDown(info): void
        +onPointerMove(info): void
        +onPointerUp(info): void
        +onKeyDown(info): void
        +transition(id, info): void
    }

    class ShapeUtil~T~ {
        <<Shape Behavior>>
        +type: string
        +getGeometry(shape): Geometry2d
        +component(shape): ReactNode
        +indicator(shape): ReactNode
        +onResize(shape, info): TLShapePartial
        +onRotate(shape, info): TLShapePartial
        +onTranslate(shape, info): TLShapePartial
        +canBind(shape): boolean
        +canEdit(shape): boolean
    }

    class BindingUtil~T~ {
        <<Shape Relationships>>
        +type: string
        +getDefaultProps(): object
        +onAfterCreate(binding): void
        +onAfterChange(binding): void
        +onBeforeDelete(binding): void
    }

    class Atom~T~ {
        <<Mutable Signal>>
        +name: string
        +get(): T
        +set(value): T
        +update(fn): T
        -current: T
        -children: ArraySet
    }

    class Computed~T~ {
        <<Derived Signal>>
        +name: string
        +get(): T
        -derivation: Function
        -parents: Signal[]
        -lastComputedEpoch: number
    }

    class EffectScheduler {
        <<Side Effect Manager>>
        +execute(): void
        +scheduleEffect(fn): void
        +maybeScheduleEffect(): void
    }

    class StoreQueries {
        <<Reactive Indexes>>
        +index(type, property): RSIndex
        +ids(type): QueryIds
        +filterHistory(type): HistoryStream
        +records(type): QueryRecords
    }

    class StoreSideEffects {
        <<Lifecycle Hooks>>
        +registerBeforeCreateHandler(type, fn): void
        +registerAfterCreateHandler(type, fn): void
        +registerBeforeChangeHandler(type, fn): void
        +registerAfterChangeHandler(type, fn): void
        +registerBeforeDeleteHandler(type, fn): void
        +registerAfterDeleteHandler(type, fn): void
    }

    class HistoryManager {
        <<Undo/Redo>>
        +mark(id): void
        +undo(): void
        +redo(): void
        +bail(): void
        +bailToMark(id): void
        +getNumUndos(): number
        +getNumRedos(): number
    }

    class SnapManager {
        <<Shape Snapping>>
        +getSnapGeometry(shapes): SnapGeometry
        +snapTranslate(opts): SnapResult
        +snapResize(opts): SnapResult
        +clear(): void
    }

    class TLSyncClient {
        <<Multiplayer Client>>
        +store: TLStore
        +socket: WebSocketAdapter
        +presence: Signal
        +connect(): void
        +disconnect(): void
        +sendMessage(msg): void
    }

    class TLSocketRoom {
        <<Server Room>>
        +id: string
        +sessions: Map
        +handleSocketConnect(opts): void
        +closeSession(id): void
        +broadcastMessage(msg): void
        +getCurrentSnapshot(): Snapshot
    }

    class TldrawEditor {
        <<React Component>>
        +store: TLStore
        +shapeUtils: ShapeUtil[]
        +tools: StateNode[]
        +components: TLComponents
        +onMount(editor): void
    }

    class TldrawUi {
        <<UI System>>
        +editor: Editor
        +components: TLUiComponents
        +assetUrls: TLUiAssetUrls
        +overrides: TLUiOverrides
    }

    %% Core relationships
    Editor --> TLStore : manages
    Editor --> StateNode : root tool
    Editor --> HistoryManager : undo/redo
    Editor --> SnapManager : snapping
    Editor --> ShapeUtil : shape behavior
    Editor --> BindingUtil : bindings

    %% State relationships
    TLStore --> Atom : built on
    TLStore --> Computed : derived state
    TLStore --> StoreQueries : queries
    TLStore --> StoreSideEffects : lifecycle
    Computed --> Atom : depends on
    EffectScheduler --> Computed : observes

    %% Tool relationships
    StateNode --> StateNode : children
    StateNode --> Editor : uses

    %% Sync relationships
    TLSyncClient --> TLStore : syncs
    TLSyncClient --> TLSocketRoom : connects to

    %% Component relationships
    TldrawEditor --> Editor : creates
    TldrawEditor --> ShapeUtil : registers
    TldrawEditor --> StateNode : registers
    TldrawUi --> TldrawEditor : wraps
