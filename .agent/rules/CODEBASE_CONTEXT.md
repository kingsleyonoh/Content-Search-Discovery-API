# Content Search & Discovery API — Codebase Context

> Last updated: 2026-03-14
> Template synced: 2026-03-14

## Tech Stack

| Layer | Technology |
|-------|-----------| 
| Language | TypeScript 5.x (strict mode) |
| Runtime | Node.js 22 LTS |
| Framework | Fastify 5.x |
| Primary Database | PostgreSQL 16 |
| Search Engine | Elasticsearch 8.x |
| Cache | Redis 7 (autocomplete cache + sync state) |
| ORM | Drizzle ORM |
| ES Client | @elastic/elasticsearch |
| Testing | Vitest + Supertest |
| Containerization | Docker + Docker Compose |
| Hosting | Docker on Hetzner VPS (search.kingsleyonoh.com) |
| Package Manager | npm |
| Build Tool | TypeScript Compiler (tsc) |

## Project Structure

```
content-search-api/
├── src/
│   ├── server.ts                    # Fastify server entry point
│   ├── config.ts                    # Centralized config from env vars
│   ├── search/
│   │   ├── engine.ts                # Query builder + ES execution
│   │   ├── suggest.ts               # Autocomplete (completion suggester + Redis cache)
│   │   ├── similar.ts               # More Like This recommendations
│   │   └── analytics.ts             # Query logging + aggregation
│   ├── indexer/
│   │   ├── sync.ts                  # PostgreSQL → ES incremental sync
│   │   ├── bulk.ts                  # Bulk indexing operations
│   │   └── mapping.ts               # ES index mapping definition
│   ├── api/
│   │   ├── search.routes.ts         # GET /api/search, GET /api/suggest, GET /api/similar/:id
│   │   ├── content.routes.ts        # CRUD: POST/GET/PUT/DELETE /api/content
│   │   ├── analytics.routes.ts      # GET /api/analytics/popular, /zero-results
│   │   ├── health.routes.ts         # GET /api/health
│   │   └── middleware/
│   │       ├── auth.ts              # API key validation (X-API-Key header)
│   │       ├── error-handler.ts     # Standardized error responses
│   │       └── rate-limit.ts        # Per-endpoint rate limiting
│   ├── db/
│   │   ├── client.ts                # Drizzle client + PG connection pool
│   │   ├── schema.ts                # content_items + search_queries tables
│   │   └── migrations/              # Drizzle-generated migrations
│   └── lib/
│       ├── es-client.ts             # Elasticsearch client
│       ├── redis-client.ts          # Redis client (ioredis)
│       └── errors.ts                # AppError class + error codes
├── tests/
│   ├── search/
│   ├── indexer/
│   ├── api/
│   ├── db/
│   └── helpers/
├── docker-compose.yml               # Dev: PG + ES + Redis
├── docker-compose.prod.yml          # Prod: Traefik routing
├── Dockerfile
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── drizzle.config.ts
├── .env.example
└── docs/
    └── prd.md
```

## Key Modules

| Module | Purpose | Key Files |
|--------|---------|-----------| 
| Search Engine | Full-text search with field boosts + faceted filtering | `src/search/engine.ts` |
| Autocomplete | Prefix suggestions via ES completion + Redis cache | `src/search/suggest.ts` |
| More Like This | Similar content recommendations | `src/search/similar.ts` |
| Search Analytics | Query logging, click tracking, popular/zero-result queries | `src/search/analytics.ts` |
| Content Indexer | PG → ES sync (full, incremental, single-item) | `src/indexer/sync.ts`, `src/indexer/bulk.ts` |
| Content API | CRUD for content items with auto ES sync | `src/api/content.routes.ts` |
| Auth Middleware | API key validation via X-API-Key header | `src/api/middleware/auth.ts` |

## Database Schema

| Table | Purpose | Key Fields |
|-------|---------|-----------| 
| content_items | Source of truth for all content | id (UUID), title, slug (UNIQUE), body, summary, category, tags (TEXT[]), author, status, published_at, metadata (JSONB) |
| search_queries | Search analytics — every query logged | id (UUID), query, filters (JSONB), result_count, clicked_item_id (FK), session_id |

## External Integrations

| Service | Purpose | Auth Method |
|---------|---------|------------|
| Elasticsearch 8.x | Search index (local Docker) | None (dev) |
| Redis 7 | Autocomplete cache + sync state (local Docker) | None (dev) |
| BetterStack | Uptime monitoring on /api/health | External dashboard |

## Environment Variables

| Variable | Purpose | Source |
|----------|---------|--------|
| PORT | Server port (default 3000) | `.env` |
| HOST | Bind address (default 0.0.0.0) | `.env` |
| NODE_ENV | Environment mode | `.env` |
| API_KEYS | Comma-separated valid API keys | `.env` |
| DATABASE_URL | PostgreSQL connection string | `.env` |
| ELASTICSEARCH_URL | Elasticsearch connection URL | `.env` |
| ELASTICSEARCH_INDEX | ES index name (default: content) | `.env` |
| REDIS_URL | Redis connection URL | `.env` |
| SYNC_INTERVAL_MS | Incremental sync interval (default 300000) | `.env` |
| SUGGEST_CACHE_TTL_S | Autocomplete cache TTL (default 300) | `.env` |
| MAX_SEARCH_RESULTS | Max results per search (default 50) | `.env` |
| LOG_LEVEL | Pino log level (default: info) | `.env` |

## Commands

| Action | Command |
|--------|---------| 
| Dev server | `npm run dev` |
| Run tests | `npm test` |
| Run tests (watch) | `npm run test:watch` |
| Type check | `npx tsc --noEmit` |
| Build | `npm run build` |
| Migrate DB | `npx drizzle-kit migrate` |
| Generate migration | `npx drizzle-kit generate` |
| Seed data | `npm run seed` |
| Full reindex | `npm run reindex` |
| Docker dev services | `docker compose up -d` |

## Key Patterns & Conventions

- File naming: kebab-case (`es-client.ts`, `content.routes.ts`)
- Route files: suffixed `.routes.ts`, registered as Fastify plugins with `/api/` prefix
- Import style: path aliases (`@/lib/`, `@/db/`, `@/search/`)
- Error handling: `AppError` class → global Fastify error handler → `{ error: { code, message, details } }`
- Validation: Fastify JSON Schema on route `schema` option
- Logging: Pino structured JSON to stdout
- IDs: UUID generated server-side with `crypto.randomUUID()`
- Timestamps: `created_at` (default NOW), `updated_at` (default NOW, updated on write)

## Shared Foundation (MUST READ before any implementation)

> These files define the project's shared patterns, configuration, and utilities.
> The AI MUST read these **in full** before writing ANY new code. Never recreate what exists here.
> Populated by `/bootstrap` (from PRD). Updated by `/sync-context`.

| Category | File(s) | What it establishes |
|----------|---------|-------------------| 
| Config | `src/config.ts` | Centralized env var loading with defaults and validation |
| DB Client | `src/db/client.ts` | Drizzle ORM client with PG connection pooling |
| DB Schema | `src/db/schema.ts` | All table definitions (content_items, search_queries) |
| ES Client | `src/lib/es-client.ts` | Elasticsearch client singleton |
| Redis Client | `src/lib/redis-client.ts` | Redis (ioredis) client singleton |
| Error Handling | `src/lib/errors.ts` | AppError class, error codes, error response format |
| Auth Middleware | `src/api/middleware/auth.ts` | API key validation, public route exclusions |
| Error Handler | `src/api/middleware/error-handler.ts` | Global Fastify error handler |
| Rate Limiter | `src/api/middleware/rate-limit.ts` | Per-endpoint rate limiting |

## Deep References

> For detailed implementation patterns, read the source directly — don't embed here.

| Topic | Where to look |
|-------|--------------| 
| Search engine | `src/search/` |
| Indexer (PG → ES sync) | `src/indexer/` |
| API routes | `src/api/` |
| Database schema | `src/db/schema.ts` |
| Middleware | `src/api/middleware/` |
| Test patterns | `tests/` |
| ES index mapping | `src/indexer/mapping.ts` |
