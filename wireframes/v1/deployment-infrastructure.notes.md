# Deployment infrastructure notes

## Overview

tldraw.com uses a serverless architecture primarily built on Cloudflare Workers and Vercel, with global edge distribution for low-latency access worldwide.

## Infrastructure components

### Frontend hosting (Vercel)

**tldraw.com client**
- React SPA built with Vite
- Automatic deployments on git push
- Preview deployments for PRs
- Global CDN distribution

**tldraw.dev docs**
- Next.js static site
- Algolia search integration
- SQLite for API documentation

### Edge computing (Cloudflare Workers)

#### sync-worker

The core multiplayer service:

**Durable Objects:**

1. **TLDrawDurableObject** - Room state management
   - Handles WebSocket connections
   - Manages room state in memory
   - Persists to R2 on changes
   - One instance per room

2. **TLUserDurableObject** - User data sync
   - Manages user-specific data
   - Connects to Zero for sync
   - One instance per user

3. **TLPostgresReplicator** - Database replication
   - Streams PostgreSQL changes
   - Distributes to user DOs
   - Ensures consistency

4. **TLLoggerDurableObject** - Debug logging
   - Real-time log streaming
   - WebSocket debug tail

**Configuration:**
```toml
# wrangler.toml
[env.production]
name = "tldraw-multiplayer"

[[env.production.routes]]
zone_name = "tldraw.com"
pattern = "www.tldraw.com/api/*"
```

#### asset-upload-worker

Handles file uploads:
- Validates file types and sizes
- Uploads to R2
- Returns CDN URLs
- Hash-based deduplication

#### image-resize-worker

On-demand image optimization:
- Format conversion (AVIF, WebP)
- Responsive sizing
- Quality optimization
- CDN caching

### Data storage

#### Cloudflare R2

Object storage for large data:

1. **ROOMS** - Room snapshots
   - Primary storage for room state
   - JSON serialized documents

2. **ROOMS_HISTORY_EPHEMERAL** - Version history
   - Timestamped snapshots
   - Auto-cleanup after period

3. **UPLOADS** - User assets
   - Images, videos, files
   - Hash-based naming

4. **ROOM_SNAPSHOTS** - Published files
   - Immutable published versions
   - Separate from editing state

#### Cloudflare KV

Key-value store for indexes:

- **SLUG_TO_READONLY_SLUG** - Map room IDs to readonly slugs
- **SNAPSHOT_SLUG_TO_PARENT_SLUG** - Link snapshots to source files

#### PostgreSQL

Relational data:

**Tables:**
- `user` - User accounts
- `file` - File metadata
- `asset` - Asset associations
- `file_state` - User-specific file state

**Features:**
- Logical replication for change streaming
- Connection pooling for efficiency
- Managed hosting (Neon/Supabase)

### CDN and caching

**Cloudflare CDN:**
- Global edge network
- Automatic SSL/TLS
- DDoS protection
- Asset caching

**Cache strategy:**
- Static assets: Long cache (1 year)
- API responses: No cache
- Images: Cache with optimization

## Environment configuration

### Development

```bash
# Local environment
yarn dev          # Examples app on localhost:5420
yarn dev-app      # tldraw.com client

# Environment variables (.dev.vars)
SUPABASE_URL=...
SUPABASE_KEY=...
CLERK_SECRET_KEY=...
```

### Staging

- URL: staging.tldraw.com
- Separate databases
- Production-like config
- Preview before release

### Production

- URL: www.tldraw.com
- Full monitoring
- Automatic scaling
- Blue-green deployments

## Deployment workflow

### SDK packages

1. **Code changes** - PR to main branch
2. **CI checks** - Tests, types, lint
3. **Build** - LazyRepo incremental build
4. **Publish** - npm publish on release

### tldraw.com

1. **PR created** - Triggers preview deployment
2. **Review** - Test on preview URL
3. **Merge** - Auto-deploy to staging
4. **Release** - Promote to production

### Cloudflare Workers

```bash
# Deploy to environment
yarn wrangler deploy --env production

# Or via GitHub Actions
# Triggers on push to main
```

## Monitoring and observability

### Error tracking (Sentry)

All services report to Sentry:
- Frontend JavaScript errors
- Worker exceptions
- Performance traces
- Release tracking

```typescript
const sentry = createSentry(ctx, env, request)
try {
  return await handler(request)
} catch (err) {
  sentry?.captureException(err)
  throw err
}
```

### Analytics

**PostHog:**
- User analytics
- Feature flags
- A/B testing
- Session replay

**Cloudflare Analytics Engine:**
- Real-time metrics
- Custom events
- Room statistics

### Uptime monitoring

**health-worker:**
- Receives updown.io webhooks
- Forwards to Discord
- Team alerts on outages

### Logging

```typescript
// Structured logging
logEvent({
  type: 'client',
  roomId: slug,
  name: 'join',
  instanceId: sessionId,
})

// Debug tail (development)
curl wss://worker/app/__debug-tail
```

## Scaling considerations

### Automatic scaling

Cloudflare Workers scale automatically:
- No cold starts
- Global distribution
- Pay-per-request

### Room limits

```typescript
const MAX_CONNECTIONS = 50 // Per room

if (room.getNumActiveSessions() > MAX_CONNECTIONS) {
  return closeSocket(TLSyncErrorCloseEventReason.ROOM_FULL)
}
```

### Rate limiting

```typescript
const rateLimited = await isRateLimited(env, userId)
if (rateLimited) {
  return closeSocket(TLSyncErrorCloseEventReason.RATE_LIMITED)
}
```

### Data limits

- **Max shapes per room:** 4000
- **Max pages per room:** 40
- **Max asset size:** 10MB

## Security

### Authentication

**Clerk integration:**
- JWT token validation
- Multiple auth providers
- Session management

```typescript
const auth = await getAuth(req, env)
if (!auth && file.ownerId !== null) {
  return closeSocket(TLSyncErrorCloseEventReason.NOT_AUTHENTICATED)
}
```

### Authorization

**File-level permissions:**
```typescript
if (file.ownerId !== auth?.userId) {
  if (!file.shared) {
    return closeSocket(TLSyncErrorCloseEventReason.FORBIDDEN)
  }
  if (file.sharedLinkType === 'view') {
    openMode = ROOM_OPEN_MODE.READ_ONLY
  }
}
```

### Data protection

- HTTPS everywhere
- Encrypted storage
- CORS policies
- Input validation

## Cost optimization

### Storage efficiency

- **Deduplication:** Hash-based asset naming
- **Compression:** Gzip for text data
- **Cleanup:** Auto-delete old history

### Compute efficiency

- **Throttled persistence:** 8-second intervals
- **Connection pooling:** Reuse DB connections
- **Lazy loading:** Only compute when needed

### Bandwidth optimization

- **Image optimization:** WebP/AVIF conversion
- **CDN caching:** Reduce origin requests
- **Delta sync:** Only send changes

## Disaster recovery

### Backup strategy

- **R2:** Versioned objects
- **PostgreSQL:** Point-in-time recovery
- **KV:** Replicated across regions

### Recovery procedures

1. **Room corruption** - Restore from R2 history
2. **Database issue** - Failover to replica
3. **Worker outage** - Automatic rerouting

### Incident response

1. **Alert** - Discord notification
2. **Investigate** - Check Sentry, logs
3. **Mitigate** - Rollback if needed
4. **Resolve** - Fix and deploy
5. **Postmortem** - Document and improve

## Local development setup

### Prerequisites

- Node.js 20+
- Yarn 4
- Docker (for PostgreSQL)

### Steps

```bash
# 1. Clone and install
git clone https://github.com/tldraw/tldraw.git
cd tldraw
yarn install

# 2. Set up environment
cp apps/dotcom/sync-worker/.dev.vars.example apps/dotcom/sync-worker/.dev.vars
# Edit .dev.vars with your credentials

# 3. Start services
yarn dev              # Examples app
# OR
yarn dev-app          # Full tldraw.com

# 4. Run tests
yarn test run         # Unit tests
yarn e2e              # E2E tests
```

### Local workers

```bash
cd apps/dotcom/sync-worker
./dev.sh              # Start worker locally
./reset-db.sh         # Reset database
```

## CI/CD pipeline

### GitHub Actions

**On PR:**
- Type checking
- Lint
- Unit tests
- E2E tests
- Preview deployment

**On merge to main:**
- Full test suite
- Build packages
- Deploy to staging

**On release:**
- Publish to npm
- Deploy to production
- Update documentation

### Quality gates

All must pass before merge:
- `yarn typecheck`
- `yarn lint`
- `yarn test-ci`
- `yarn api-check`
