%% tldraw data flow visualization
%% Shows how data moves through the system
%% Version: 3.15.1

sequenceDiagram
    participant User
    participant DOM
    participant Editor
    participant StateNode
    participant TLStore
    participant Atoms
    participant Computed
    participant React
    participant SyncClient
    participant Server

    Note over User,Server: User Interaction Flow

    User->>DOM: Mouse click on canvas
    DOM->>Editor: onPointerDown event
    Editor->>Editor: Convert to page coordinates
    Editor->>Editor: Determine hit target
    Editor->>StateNode: dispatch('onPointerDown', info)

    Note over StateNode: Tool handles interaction

    StateNode->>StateNode: Current state processes event
    StateNode->>Editor: editor.createShape({...})

    Note over Editor,Atoms: Store Update Flow

    Editor->>TLStore: store.put([newShape])
    TLStore->>TLStore: Validate record
    TLStore->>Atoms: atomMap.set(id, shape)
    Atoms->>Atoms: Increment global epoch
    Atoms->>Computed: Invalidate dependents

    Note over Computed,React: Reactive Update Flow

    Computed->>Computed: Mark as dirty
    React->>Computed: Component calls get()
    Computed->>Computed: Recompute if dirty
    Computed->>React: Return new value
    React->>DOM: Re-render component

    Note over TLStore,Server: Sync Flow (Multiplayer)

    TLStore->>SyncClient: History change event
    SyncClient->>SyncClient: Create diff message
    SyncClient->>Server: WebSocket send
    Server->>Server: Apply to room state
    Server->>SyncClient: Broadcast to others
    SyncClient->>TLStore: Apply remote changes
