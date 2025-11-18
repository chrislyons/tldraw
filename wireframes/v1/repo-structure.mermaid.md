%% tldraw monorepo structure visualization
%% Version: 3.15.1
%% Last updated: 2024

graph TB
    subgraph Root["tldraw Monorepo"]
        direction TB

        subgraph Apps["apps/ - Applications"]
            direction TB

            subgraph DotcomStack["dotcom/ - tldraw.com Stack"]
                DC_Client["client/<br/>React SPA Frontend<br/>Vite + React Router + Clerk"]
                DC_Sync["sync-worker/<br/>Multiplayer Backend<br/>Cloudflare Workers + Durable Objects"]
                DC_Asset["asset-upload-worker/<br/>Media Uploads<br/>R2 Storage"]
                DC_Image["image-resize-worker/<br/>Image Optimization<br/>AVIF/WebP Conversion"]
                DC_Zero["zero-cache/<br/>Database Sync Layer<br/>Rocicorp Zero + PostgreSQL"]
                DC_Fairy["fairy-worker/<br/>AI Features<br/>Claude Integration"]
            end

            Examples["examples/<br/>SDK Demos & Development<br/>130+ Examples"]
            Docs["docs/<br/>Documentation Site<br/>Next.js + tldraw.dev"]
            VSCode["vscode/<br/>VSCode Extension<br/>.tldr File Support"]
            Analytics["analytics/<br/>Tracking Service<br/>GDPR Compliant"]
            Bemo["bemo-worker/<br/>Collaboration Service<br/>Asset Management"]
        end

        subgraph Packages["packages/ - Core Libraries"]
            direction TB

            subgraph CoreSDK["Core SDK Layer"]
                Editor["editor/<br/>Canvas Engine<br/>No UI/Shapes"]
                Tldraw["tldraw/<br/>Complete SDK<br/>Batteries Included"]
            end

            subgraph StateLayer["Reactive State Layer"]
                State["state/<br/>Signals System<br/>Atoms + Computed"]
                StateReact["state-react/<br/>React Integration<br/>Hooks + Components"]
                Store["store/<br/>Record Database<br/>Reactive Storage"]
            end

            subgraph SchemaLayer["Schema & Validation"]
                TLSchema["tlschema/<br/>Type Definitions<br/>Validators + Migrations"]
                Validate["validate/<br/>Validation Library<br/>Runtime Checks"]
            end

            subgraph SyncLayer["Sync & Collaboration"]
                Sync["sync/<br/>Multiplayer Hooks<br/>React Integration"]
                SyncCore["sync-core/<br/>Core Sync Logic<br/>Protocol Implementation"]
            end

            subgraph UtilityLayer["Utilities"]
                Utils["utils/<br/>Shared Utilities<br/>Common Functions"]
                Assets["assets/<br/>Icons/Fonts/i18n<br/>80+ Icons, 40+ Languages"]
                DotcomShared["dotcom-shared/<br/>Dotcom Utilities<br/>Shared Types"]
                WorkerShared["worker-shared/<br/>Worker Utilities<br/>Cloudflare Helpers"]
            end

            CreateTldraw["create-tldraw/<br/>CLI Tool<br/>npm create tldraw"]
            Namespaced["namespaced-tldraw/<br/>Namespaced Components<br/>Isolation Support"]
        end

        subgraph Templates["templates/ - Starter Projects"]
            direction TB
            T_Vite["vite/<br/>Vite Starter"]
            T_Next["nextjs/<br/>Next.js + SSR"]
            T_Vue["vue/<br/>Vue Integration"]
            T_Sync["sync-cloudflare/<br/>Multiplayer Setup"]
            T_AI["ai/<br/>AI Integration"]
            T_Workflow["workflow/<br/>Visual Programming"]
            T_BranchChat["branching-chat/<br/>Chat Trees"]
        end

        subgraph Internal["internal/ - Dev Infrastructure"]
            direction TB
            Scripts["scripts/<br/>Build & Deploy<br/>Automation"]
            Config["config/<br/>Shared Configs<br/>TS/API/Test"]
            DevTools["dev-tools/<br/>Debug Helpers<br/>Git Bisect"]
            Health["health-worker/<br/>Monitoring<br/>Discord Alerts"]
        end

        subgraph RootConfig["Root Configuration"]
            direction LR
            PackageJSON["package.json<br/>Workspace Config"]
            LazyConfig["lazy.config.ts<br/>Build System"]
            TSConfig["tsconfig.json<br/>TypeScript"]
            ESLint["eslint.config.mjs<br/>Linting"]
        end
    end

    %% Package relationships
    Tldraw --> Editor
    Editor --> Store
    Editor --> State
    Store --> State
    Store --> TLSchema
    Sync --> SyncCore
    Sync --> Tldraw
    StateReact --> State

    %% App relationships
    DC_Client --> Tldraw
    DC_Client --> Sync
    DC_Sync --> SyncCore
    Examples --> Tldraw
    Docs --> Tldraw
    VSCode --> Tldraw

    classDef coreSDK fill:#e1f5fe,stroke:#01579b
    classDef stateLayer fill:#f3e5f5,stroke:#4a148c
    classDef syncLayer fill:#e8f5e9,stroke:#1b5e20
    classDef apps fill:#fff3e0,stroke:#e65100
    classDef templates fill:#fce4ec,stroke:#880e4f
    classDef internal fill:#f5f5f5,stroke:#424242

    class Editor,Tldraw coreSDK
    class State,StateReact,Store stateLayer
    class Sync,SyncCore syncLayer
    class DC_Client,DC_Sync,DC_Asset,DC_Image,DC_Zero,DC_Fairy,Examples,Docs,VSCode,Analytics,Bemo apps
    class T_Vite,T_Next,T_Vue,T_Sync,T_AI,T_Workflow,T_BranchChat templates
    class Scripts,Config,DevTools,Health internal
