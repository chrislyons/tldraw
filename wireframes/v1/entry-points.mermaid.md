%% tldraw entry points visualization
%% All ways to interact with the codebase
%% Version: 3.15.1

graph TB
    subgraph SDKEntryPoints["SDK Entry Points"]
        direction TB

        subgraph ReactComponents["React Components"]
            TldrawComp["&lt;Tldraw /&gt;<br/>Complete SDK<br/>UI + Editor + Shapes"]
            TldrawEditorComp["&lt;TldrawEditor /&gt;<br/>Editor Only<br/>No Default UI"]
            TldrawImageComp["&lt;TldrawImage /&gt;<br/>Static Render<br/>Export Only"]
        end

        subgraph Hooks["React Hooks"]
            UseEditor["useEditor()<br/>Get Editor Instance"]
            UseSync["useSync()<br/>Multiplayer Connection"]
            UseSyncDemo["useSyncDemo()<br/>Demo Server"]
            UseTldrawUser["useTldrawUser()<br/>User Preferences"]
            UseValue["useValue()<br/>Reactive Value"]
        end

        subgraph Functions["Utility Functions"]
            CreateTLStore["createTLStore()<br/>Create Store Instance"]
            GetSnapshot["getSnapshot()<br/>Serialize State"]
            LoadSnapshot["loadSnapshot()<br/>Deserialize State"]
            DefaultShapeUtils["defaultShapeUtils<br/>All Shape Types"]
            DefaultTools["defaultTools<br/>All Default Tools"]
        end
    end

    subgraph CLIEntryPoints["CLI Entry Points"]
        direction TB
        CreateTldraw["npm create tldraw<br/>Project Scaffolding"]
        YarnDev["yarn dev<br/>Development Server"]
        YarnBuild["yarn build<br/>Production Build"]
        YarnTest["yarn test<br/>Run Tests"]
    end

    subgraph APIEndpoints["API Endpoints (tldraw.com)"]
        direction TB

        subgraph FileAPI["File Management"]
            CreateFile["POST /app/tldr<br/>Create File"]
            GetFile["GET /app/file/:id<br/>Get File Data"]
            PublishFile["POST /app/publish<br/>Publish File"]
        end

        subgraph SyncAPI["Real-time Sync"]
            WSRoom["WS /app/file/:id<br/>Room Connection"]
            UserSync["WS /app/:userId/connect<br/>User Data Sync"]
        end

        subgraph AssetAPI["Asset Management"]
            Upload["POST /app/uploads/:name<br/>Upload Asset"]
            GetAsset["GET /app/uploads/:name<br/>Get Asset"]
            Unfurl["GET /unfurl<br/>URL Metadata"]
        end

        subgraph LegacyAPI["Legacy Endpoints"]
            RoomJoin["GET /r/:roomId<br/>Join Room"]
            ReadOnly["GET /ro/:roomId<br/>View Only"]
            Snapshot["GET /s/:roomId<br/>Snapshot View"]
        end
    end

    subgraph EventHandlers["Editor Event Handlers"]
        direction TB

        subgraph PointerEvents["Pointer Events"]
            OnPointerDown["onPointerDown<br/>Mouse/Touch Start"]
            OnPointerMove["onPointerMove<br/>Movement"]
            OnPointerUp["onPointerUp<br/>Release"]
        end

        subgraph KeyboardEvents["Keyboard Events"]
            OnKeyDown["onKeyDown<br/>Key Press"]
            OnKeyUp["onKeyUp<br/>Key Release"]
        end

        subgraph LifecycleEvents["Lifecycle Events"]
            OnMount["onMount<br/>Editor Ready"]
            OnChange["onChange<br/>Store Changed"]
            OnError["onError<br/>Error Occurred"]
        end
    end

    subgraph ExtensionPoints["Extension Points"]
        direction TB

        subgraph ShapeExtensions["Shape Extensions"]
            CustomShapeUtil["ShapeUtil Class<br/>New Shape Type"]
            CustomBindingUtil["BindingUtil Class<br/>New Binding Type"]
        end

        subgraph ToolExtensions["Tool Extensions"]
            CustomTool["StateNode Class<br/>New Tool"]
            CustomToolState["Child StateNode<br/>Tool State"]
        end

        subgraph UIExtensions["UI Extensions"]
            ComponentOverrides["components prop<br/>Replace UI Parts"]
            UIOverrides["overrides prop<br/>Customize Actions"]
        end

        subgraph ContentHandlers["Content Handlers"]
            ExternalAssetHandler["registerExternalAssetHandler<br/>Custom Asset Sources"]
            ExternalContentHandler["registerExternalContentHandler<br/>Paste/Drop Handlers"]
        end
    end

    subgraph ConfigurationOptions["Configuration Options"]
        direction TB

        EditorOptions["Editor Options<br/>maxShapes, maxPages<br/>defaultSvgPadding"]
        StoreOptions["Store Options<br/>persistenceKey<br/>initialData"]
        SyncOptions["Sync Options<br/>uri, assets<br/>userInfo"]
        UIOptions["UI Options<br/>assetUrls<br/>translations"]
    end

    %% Entry point flows
    TldrawComp --> UseEditor
    TldrawComp --> DefaultShapeUtils
    TldrawComp --> DefaultTools

    UseSync --> WSRoom
    CreateTLStore --> StoreOptions
    CustomShapeUtil --> TldrawEditorComp
    CustomTool --> TldrawComp

    classDef sdk fill:#e3f2fd,stroke:#1565c0
    classDef cli fill:#f3e5f5,stroke:#7b1fa2
    classDef api fill:#e8f5e9,stroke:#2e7d32
    classDef events fill:#fff3e0,stroke:#ef6c00
    classDef extensions fill:#fce4ec,stroke:#c2185b
    classDef config fill:#f5f5f5,stroke:#616161

    class TldrawComp,TldrawEditorComp,TldrawImageComp,UseEditor,UseSync,UseSyncDemo,UseTldrawUser,UseValue,CreateTLStore,GetSnapshot,LoadSnapshot,DefaultShapeUtils,DefaultTools sdk
    class CreateTldraw,YarnDev,YarnBuild,YarnTest cli
    class CreateFile,GetFile,PublishFile,WSRoom,UserSync,Upload,GetAsset,Unfurl,RoomJoin,ReadOnly,Snapshot api
    class OnPointerDown,OnPointerMove,OnPointerUp,OnKeyDown,OnKeyUp,OnMount,OnChange,OnError events
    class CustomShapeUtil,CustomBindingUtil,CustomTool,CustomToolState,ComponentOverrides,UIOverrides,ExternalAssetHandler,ExternalContentHandler extensions
    class EditorOptions,StoreOptions,SyncOptions,UIOptions config
