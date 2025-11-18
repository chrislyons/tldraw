%% tldraw deployment and infrastructure
%% Shows how tldraw.com runs in production
%% Version: 3.15.1

graph TB
    subgraph Users["End Users"]
        Browser["Web Browser"]
        Mobile["Mobile Browser"]
    end

    subgraph CDN["Cloudflare CDN"]
        direction TB
        CDNEdge["Edge Nodes<br/>Global Distribution"]
        CDNCache["Static Asset Cache<br/>HTML, JS, CSS, Images"]
    end

    subgraph Frontend["Frontend Infrastructure"]
        direction TB
        Vercel["Vercel<br/>React SPA Hosting"]
        DocsVercel["Vercel<br/>Docs (tldraw.dev)"]
    end

    subgraph CloudflareWorkers["Cloudflare Workers"]
        direction TB

        subgraph SyncWorker["sync-worker"]
            SyncRouter["Router<br/>Request Routing"]

            subgraph DurableObjects["Durable Objects"]
                RoomDO["TLDrawDurableObject<br/>Room State"]
                UserDO["TLUserDurableObject<br/>User Data"]
                ReplicatorDO["TLPostgresReplicator<br/>DB Sync"]
                LoggerDO["TLLoggerDurableObject<br/>Debug Logs"]
            end
        end

        AssetWorker["asset-upload-worker<br/>File Uploads"]
        ImageWorker["image-resize-worker<br/>Image Optimization"]
        AnalyticsWorker["analytics-worker<br/>Event Collection"]
        BemoWorker["bemo-worker<br/>Collaboration"]
    end

    subgraph Storage["Data Storage"]
        direction TB

        subgraph R2Storage["Cloudflare R2"]
            RoomsR2["ROOMS Bucket<br/>Room Snapshots"]
            HistoryR2["ROOMS_HISTORY_EPHEMERAL<br/>Version History"]
            UploadsR2["UPLOADS Bucket<br/>User Assets"]
            SnapshotsR2["ROOM_SNAPSHOTS<br/>Published Files"]
        end

        subgraph KVStorage["Cloudflare KV"]
            SlugKV["SLUG_TO_READONLY_SLUG<br/>Slug Mappings"]
            SnapshotKV["SNAPSHOT_SLUG_TO_PARENT<br/>Snapshot Parents"]
        end

        PostgreSQL["PostgreSQL<br/>User Data, Files, Metadata"]
    end

    subgraph ExternalServices["External Services"]
        Clerk["Clerk<br/>Authentication"]
        Sentry["Sentry<br/>Error Tracking"]
        PostHog["PostHog<br/>Analytics"]
        Discord["Discord<br/>Alerts"]
    end

    subgraph Monitoring["Monitoring"]
        HealthWorker["health-worker<br/>Uptime Monitoring"]
        AnalyticsEngine["Analytics Engine<br/>Cloudflare Metrics"]
    end

    %% User flows
    Browser --> CDNEdge
    Mobile --> CDNEdge
    CDNEdge --> CDNCache
    CDNEdge --> Vercel
    CDNEdge --> SyncRouter

    %% Frontend serving
    Vercel --> CDNCache
    DocsVercel --> CDNCache

    %% Worker routing
    SyncRouter --> RoomDO
    SyncRouter --> UserDO
    SyncRouter --> AssetWorker
    SyncRouter --> ImageWorker

    %% Durable Object data
    RoomDO --> RoomsR2
    RoomDO --> HistoryR2
    UserDO --> PostgreSQL
    ReplicatorDO --> PostgreSQL
    ReplicatorDO --> UserDO

    %% Asset flows
    AssetWorker --> UploadsR2
    ImageWorker --> UploadsR2
    ImageWorker --> CDNCache

    %% External service connections
    Vercel --> Clerk
    SyncRouter --> Clerk
    Vercel --> Sentry
    SyncWorker --> Sentry
    Vercel --> PostHog
    HealthWorker --> Discord

    %% Monitoring
    SyncWorker --> AnalyticsEngine
    HealthWorker --> AnalyticsEngine

    classDef users fill:#e3f2fd,stroke:#1565c0
    classDef cdn fill:#f3e5f5,stroke:#7b1fa2
    classDef frontend fill:#e8f5e9,stroke:#2e7d32
    classDef workers fill:#fff3e0,stroke:#ef6c00
    classDef storage fill:#fce4ec,stroke:#c2185b
    classDef external fill:#f5f5f5,stroke:#616161
    classDef monitoring fill:#e0f7fa,stroke:#006064

    class Browser,Mobile users
    class CDNEdge,CDNCache cdn
    class Vercel,DocsVercel frontend
    class SyncRouter,SyncWorker,RoomDO,UserDO,ReplicatorDO,LoggerDO,AssetWorker,ImageWorker,AnalyticsWorker,BemoWorker workers
    class RoomsR2,HistoryR2,UploadsR2,SnapshotsR2,SlugKV,SnapshotKV,PostgreSQL storage
    class Clerk,Sentry,PostHog,Discord external
    class HealthWorker,AnalyticsEngine monitoring
