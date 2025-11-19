%% tldraw high-level system architecture
%% Shows the complete tldraw ecosystem and how components interact
%% Version: 3.15.1

graph TB
    subgraph UserLayer["User Interface Layer"]
        direction LR
        Browser["Web Browser<br/>React 18+ App"]
        VSCodeExt["VSCode Extension<br/>.tldr Files"]
        MobileApp["Mobile Browser<br/>Responsive UI"]
    end

    subgraph SDKLayer["SDK Layer - @tldraw/tldraw"]
        direction TB

        subgraph UISystem["UI System"]
            TldrawUI["TldrawUI<br/>Complete UI Components"]
            Toolbar["Toolbar<br/>Tool Selection"]
            StylePanel["StylePanel<br/>Shape Styling"]
            MenuPanel["MenuPanel<br/>Actions & Menus"]
            Minimap["Minimap<br/>WebGL Overview"]
        end

        subgraph ShapeSystem["Shape System"]
            ShapeUtils["ShapeUtil Classes<br/>Shape Behavior"]
            DefaultShapes["Default Shapes<br/>Text, Draw, Geo, Arrow<br/>Note, Frame, Image, Video"]
            CustomShapes["Custom Shapes<br/>User Defined"]
        end

        subgraph ToolSystem["Tool System"]
            StateNodes["StateNode Machines<br/>Tool Behavior"]
            SelectTool["SelectTool<br/>Complex Selection"]
            ShapeTools["Shape Tools<br/>Creation Tools"]
            HandTool["HandTool<br/>Pan/Navigate"]
        end
    end

    subgraph EditorLayer["Editor Core - @tldraw/editor"]
        direction TB

        EditorClass["Editor Class<br/>Central Orchestrator"]

        subgraph Managers["Manager System"]
            HistoryMgr["HistoryManager<br/>Undo/Redo"]
            SnapMgr["SnapManager<br/>Shape Snapping"]
            FocusMgr["FocusManager<br/>Keyboard Focus"]
            TextMgr["TextManager<br/>Text Rendering"]
            ClickMgr["ClickManager<br/>Multi-click"]
        end

        subgraph Geometry["Geometry System"]
            Vec["Vec<br/>2D Vectors"]
            Mat["Mat<br/>Transform Matrices"]
            Geometry2D["Geometry2d<br/>Hit Testing"]
        end

        subgraph Bindings["Binding System"]
            BindingUtils["BindingUtil Classes<br/>Shape Relationships"]
            ArrowBindings["Arrow Bindings<br/>Connect Shapes"]
        end
    end

    subgraph StateLayer["Reactive State Layer"]
        direction TB

        subgraph SignalSystem["@tldraw/state"]
            Atoms["Atoms<br/>Mutable State"]
            Computed["Computed<br/>Derived Values"]
            Effects["Effects<br/>Side Effects"]
            Transactions["Transactions<br/>Atomic Updates"]
        end

        subgraph StoreSystem["@tldraw/store"]
            TLStore["TLStore<br/>Record Database"]
            StoreQueries["StoreQueries<br/>Reactive Indexes"]
            StoreSideEffects["StoreSideEffects<br/>Lifecycle Hooks"]
            Migrations["Migrations<br/>Schema Evolution"]
        end
    end

    subgraph SyncLayer["Collaboration Layer"]
        direction TB

        subgraph ClientSync["@tldraw/sync"]
            UseSync["useSync Hook<br/>Production Multiplayer"]
            UseSyncDemo["useSyncDemo<br/>Demo Server"]
            SyncClient["TLSyncClient<br/>Connection Manager"]
        end

        subgraph ServerSync["sync-worker"]
            DurableObjects["Durable Objects<br/>Room State"]
            WebSockets["WebSocket Server<br/>Real-time Sync"]
            Replicator["PostgresReplicator<br/>DB Sync"]
        end

        subgraph DataStore["Data Storage"]
            PostgreSQL["PostgreSQL<br/>User & File Metadata"]
            R2["R2 Storage<br/>Room Snapshots & Assets"]
            KV["KV Store<br/>Indexes & Mappings"]
        end
    end

    subgraph ExternalServices["External Services"]
        Clerk["Clerk<br/>Authentication"]
        Sentry["Sentry<br/>Error Tracking"]
        Analytics["PostHog<br/>Analytics"]
        CDN["Cloudflare CDN<br/>Asset Delivery"]
    end

    %% User layer connections
    Browser --> TldrawUI
    VSCodeExt --> EditorClass
    MobileApp --> TldrawUI

    %% SDK layer connections
    TldrawUI --> Toolbar
    TldrawUI --> StylePanel
    TldrawUI --> MenuPanel
    TldrawUI --> Minimap
    TldrawUI --> ShapeUtils
    ShapeUtils --> DefaultShapes
    ShapeUtils --> CustomShapes
    TldrawUI --> StateNodes
    StateNodes --> SelectTool
    StateNodes --> ShapeTools
    StateNodes --> HandTool

    %% Editor layer connections
    TldrawUI --> EditorClass
    EditorClass --> Managers
    EditorClass --> Geometry
    EditorClass --> Bindings
    Managers --> HistoryMgr
    Managers --> SnapMgr

    %% State layer connections
    EditorClass --> TLStore
    TLStore --> Atoms
    TLStore --> Computed
    TLStore --> StoreQueries
    StoreQueries --> StoreSideEffects

    %% Sync layer connections
    TLStore --> SyncClient
    SyncClient --> WebSockets
    WebSockets --> DurableObjects
    DurableObjects --> R2
    DurableObjects --> PostgreSQL
    Replicator --> PostgreSQL

    %% External service connections
    Browser --> Clerk
    Browser --> Sentry
    Browser --> Analytics
    R2 --> CDN

    classDef userLayer fill:#e3f2fd,stroke:#1565c0
    classDef sdkLayer fill:#f3e5f5,stroke:#7b1fa2
    classDef editorLayer fill:#e8f5e9,stroke:#2e7d32
    classDef stateLayer fill:#fff3e0,stroke:#ef6c00
    classDef syncLayer fill:#fce4ec,stroke:#c2185b
    classDef external fill:#f5f5f5,stroke:#616161

    class Browser,VSCodeExt,MobileApp userLayer
    class TldrawUI,Toolbar,StylePanel,MenuPanel,Minimap,ShapeUtils,DefaultShapes,CustomShapes,StateNodes,SelectTool,ShapeTools,HandTool sdkLayer
    class EditorClass,HistoryMgr,SnapMgr,FocusMgr,TextMgr,ClickMgr,Vec,Mat,Geometry2D,BindingUtils,ArrowBindings editorLayer
    class Atoms,Computed,Effects,Transactions,TLStore,StoreQueries,StoreSideEffects,Migrations stateLayer
    class UseSync,UseSyncDemo,SyncClient,DurableObjects,WebSockets,Replicator,PostgreSQL,R2,KV syncLayer
    class Clerk,Sentry,Analytics,CDN external
