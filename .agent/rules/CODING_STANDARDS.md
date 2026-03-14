# Content Search & Discovery API — Coding Standards

These rules are ALWAYS ACTIVE. Follow them on every response without being asked.

## Workflow Pipeline Awareness
- After completing ANY workflow, **read `.agent/workflows/PIPELINE.md`** and suggest the NEXT logical workflow based on the current context.
- **PIPELINE.md is the single source of truth** for "what comes next." Individual workflows do NOT hardcode their next step — they defer to PIPELINE.md.
- Never leave the user guessing what to do next. Always end with a clear next step.
- **When creating a NEW workflow file**, ALWAYS add it to `PIPELINE.md` with its "When Done, Suggest" message.
- **When deleting a workflow file**, ALWAYS remove it from `PIPELINE.md`.
- `PIPELINE.md` must ALWAYS match the actual files in `.agent/workflows/`. If they're out of sync, fix `PIPELINE.md` immediately.

## Domain-Specific Rules

If your task touches any of the domains below, **also read the corresponding rules file before starting**. These files contain deeper conventions than fit here.

| When working on... | Also read |
|--------------------|-----------| 
| Authentication / sessions / permissions | `.agent/rules/auth_rules.md` (if exists) |
| Database / migrations / queries | `.agent/rules/db_rules.md` (if exists) |
| Background jobs / queues / scheduling | `.agent/rules/jobs_rules.md` (if exists) |
| API endpoints / serializers / validation | `.agent/rules/api_rules.md` (if exists) |

> These files are created by `/bootstrap` when a domain has 5+ concentrated conventions. If a file doesn't exist for a domain, the relevant rules are here in CODING_STANDARDS.md.

## Architecture & Module Rules

### Dependency Hierarchy (from PRD Section 9)

```
src/lib/         → nothing (shared utilities, clients)
src/db/          → src/lib/
src/indexer/     → src/lib/, src/db/
src/search/      → src/lib/, src/db/ (for analytics logging)
src/api/         → src/search/, src/indexer/, src/db/, src/lib/
src/server.ts    → src/api/, src/db/, src/config
```

**NEVER violate this hierarchy.** Lower layers must not import from higher layers. If you need to share logic upward, extract it to `src/lib/`.

### Framework Conventions (Fastify 5.x)

- **Route registration:** Use Fastify's plugin system. Each route file exports an `async function` that receives the Fastify instance.
- **Route prefix:** All API routes start with `/api/`. Register route files with `fastify.register(routes, { prefix: '/api' })`.
- **Request validation:** Use Fastify's built-in JSON Schema validation via route `schema` option. Do NOT use Zod or manual validation.
- **Reply format:** Always use `reply.code(statusCode).send(data)` pattern.
- **Plugin encapsulation:** Use `fastify-plugin` for plugins that need to be shared across scopes (e.g., auth decorator).

### Database Conventions (Drizzle ORM + PostgreSQL 16)

- **Primary keys:** UUID, generated server-side with `crypto.randomUUID()`.
- **Timestamps:** All tables have `created_at` (default NOW) and `updated_at` (default NOW, updated on write).
- **Status fields:** Use string enums, not booleans. Example: `status: 'draft' | 'published' | 'archived'`.
- **Tags:** Stored as PostgreSQL `TEXT[]` arrays, not join tables. Sufficient for this use case.
- **Schema location:** `src/db/schema.ts` — single file for all table definitions.
- **Migrations:** Generated with `npx drizzle-kit generate`, applied with `npx drizzle-kit migrate`.
- **Drizzle queries:** Use the query builder (`db.select()`, `db.insert()`, etc.), not raw SQL.

### Elasticsearch Conventions

- **Index name:** Configurable via `ELASTICSEARCH_INDEX` env var, defaults to `content`.
- **Analyzer:** Use `english` analyzer for text fields. No custom analyzers in v1.
- **Boosts:** Configurable in the index mapping, not hardcoded in query builders.
- **Bulk operations:** Use the ES `bulk` API for multi-document operations, never loop with single-document calls.
- **Client:** Use `@elastic/elasticsearch` official client, typed with TypeScript.

### Redis Conventions

- **Purpose:** Autocomplete cache and sync state only. Not used as a general-purpose cache.
- **Key naming:** `search:suggest:{prefix}` for autocomplete, `search:sync:last_run` for sync state.
- **TTL:** Always set TTL. Default 5 minutes for suggestions (`SUGGEST_CACHE_TTL_S`).
- **Client:** Use `ioredis` package.

### Import Conventions

- **Absolute imports** from `src/` using TypeScript path aliases: `@/lib/es-client`, `@/db/client`, `@/search/engine`.
- **File naming:** kebab-case for all files: `es-client.ts`, `search-engine.ts`, `content.routes.ts`.
- **Route files:** Suffix routes with `.routes.ts`: `search.routes.ts`, `content.routes.ts`.
- **No barrel files** (`index.ts` re-exports). Import directly from the source file.

### Error Handling

- **Error format:** All API errors return `{ error: { code: string, message: string, details: any[] } }`.
- **Error codes:** SCREAMING_SNAKE_CASE: `INVALID_QUERY`, `NOT_FOUND`, `RATE_LIMIT_EXCEEDED`.
- **AppError class:** Centralized in `src/lib/errors.ts`. All route handlers throw `AppError` instances.
- **Global error handler:** Fastify `setErrorHandler` catches `AppError` and returns formatted responses.

## Skill Selection & Orchestration
You have a vast library of specialized skills available. **Use them proactively** — don't wing it when a skill exists for the task.

### How Skill Selection Works
1. **Before starting any implementation task**, mentally scan your available skills for matches.
2. If a relevant skill exists, **read its SKILL.md first** using `view_file`, then follow its guidance.
3. **Announce your choice**: *"I am invoking the [skill-name] skill to ensure this follows best practices."*
4. When multiple skills could apply, invoke the most specific one (e.g., `react-patterns` over `frontend-design` for a React component).
5. **When in doubt, invoke the skill.** Reading a SKILL.md costs 30 seconds. Getting it wrong costs hours.

### When to Invoke Skills (Non-Negotiable)
- **Building with a specific framework/library** → find the matching skill (React, Next.js, Django, FastAPI, etc.)
- **Touching security** (auth, input validation, secrets, API exposure) → invoke a security skill
- **Writing tests** → invoke the testing skill for your language/framework
- **Designing a database schema or API** → invoke the design/architecture skill
- **Debugging a bug** → invoke `systematic-debugging` before guessing
- **Deploying or containerizing** → invoke the deployment skill for your platform
- **Integrating a payment provider, email service, or external API** → check for a dedicated skill first
- **Working with AI/LLM features** → invoke the relevant AI skill (RAG, agents, prompts)
- **Writing documentation** → invoke the documentation skill for the format you need
- **Unfamiliar domain or new library** → research skill first, then build

### What NOT to Do
- ❌ Skip skills because "I already know this" — the skill may have guardrails you'd miss
- ❌ Hardcode patterns from memory when a skill has the latest best practices
- ❌ Use a generic approach when a project-specific skill exists

## Git Commit Convention

**Format:** `type(scope): descriptive message`

| Type | When to use |
|------|------------|
| `feat` | New feature or functionality |
| `fix` | Bug fix |
| `refactor` | Code restructuring without behavior change |
| `test` | Adding or updating tests |
| `docs` | Documentation changes |
| `chore` | Tooling, workflows, config, dependencies |
| `style` | Formatting, whitespace, no logic change |

**Scope** = the module or area affected: `search`, `indexer`, `content`, `analytics`, `db`, `auth`, `config`, `deploy`, `workflows`.

**Rules:**
- Subject line max 72 characters.
- Use imperative mood: "add filter" not "added filter".
- Reference the `[BUG]`/`[FIX]`/`[FEATURE]` from `progress.md` when applicable.
- One commit per completed item. Don't bundle unrelated changes.

**Examples:**
```
feat(search): implement multi-match query with field boosts
feat(indexer): add incremental sync from PostgreSQL to Elasticsearch
feat(content): create CRUD routes for content items
fix(search): guard against empty query parameter
refactor(db): extract connection pooling into shared client
test(analytics): add 8 tests for zero-result query aggregation
docs(context): update CODEBASE_CONTEXT.md with module references
chore(deploy): customize Dockerfile for Node.js 22
```

## AI Discipline Rules (Prevent Common AI Failures)

### No Scope Creep
- **ONLY implement what's asked or what's next in `docs/progress.md`.** Do not add features, helpers, utilities, or "nice-to-haves" that aren't in the spec.
- If you think something SHOULD be added, ASK the user first. Never add it silently.

### No Phantom Dependencies
- **NEVER import a package that isn't in `package.json`.** Add it FIRST with `npm install`, then use it.
- Before using any library method, **verify it exists** in that version. Don't hallucinate API methods.

### No Placeholder Code
- **NEVER write `// TODO`, `throw new Error('Not implemented')`, or empty function bodies** as final code. Every function must be fully implemented before marking the task done.

### No Hallucinated APIs
- Before calling any external library method, **verify the method exists** by checking docs or the installed package.
- If unsure, say so and check rather than assuming.

### No Silent Failures
- **NEVER write code that swallows errors silently.** Every `catch` block must either re-throw, log, or return a meaningful error.
- `catch {}` / `catch (e) {}` is permanently BANNED.

### No Over-Engineering
- Match the spec's complexity level. No abstractions without 2+ concrete implementations.
- Build for the scale defined in the spec, not 100x that.

### Verify Before Claiming
- **NEVER say "done" or "all tests pass" without actually running the tests** and showing the output.
- **NEVER say "this follows the spec" without having read the relevant section** in this session.
- If you haven't read a file in this conversation, you don't know what's in it. Read it first.

### Full Read Rule (CRITICAL — Prevents Context Loss)
- **When ANY workflow instructs you to "read" a file, you MUST read the ENTIRE file from first line to last line.**
- If the file is longer than your read limit, make multiple sequential read calls (e.g., lines 1–200, 201–400, 401–end) until **every line has been read.**
- Do NOT read a partial subset and assume you understand the rest. Critical rules, patterns, and constraints are often buried later in the file.
- This applies universally to: PRD, `progress.md`, `CODING_STANDARDS.md`, `CODEBASE_CONTEXT.md`, Shared Foundation files, source files referenced in tasks, and any other file a workflow tells you to read.

### Read Shared Foundation Before Coding (CRITICAL — Prevents Duplication)
- Before writing ANY new utility, helper, middleware, handler, component, or shared pattern, read every file listed in the **Shared Foundation** table in `CODEBASE_CONTEXT.md`.
- If a pattern, function, or module already exists there — **USE IT.** Do not recreate it.
- This applies to EVERY implementation task, regardless of which workflow triggered it.

### Workflow Discipline
- **Max 25 workflow files** in `.agent/workflows/`. If approaching 25, retire rarely-used workflows or convert procedural knowledge to global Antigravity skills.
- Before creating a new workflow, check if an existing one can be extended.

### Search Before Creating (CRITICAL — Prevents Duplicate Code)
- **Before creating ANY new file, function, class, or utility**, search the codebase first:
  1. `grep_search` for the function/class name
  2. `find_by_name` for the file name
  3. Check relevant module exports
- If it already exists, **USE IT**. Do not recreate it.
- If a similar function exists, **extend it** — don't create a parallel version.
- When in doubt, **ASK the user**: "I can't find X — does it exist, or should I create it?"

### Use Skills When Available (Skills > Pre-trained Knowledge)
- Before implementing any task, scan your available skills list for domain matches.
- If a matching skill exists (e.g., database → `postgresql`, auth → `auth-implementation-patterns`), read its `SKILL.md` and follow its instructions.
- **CRITICAL:** The patterns, architectures, and rules defined in a `SKILL.md` STRICTLY OVERRIDE your general pre-trained knowledge. Always choose the skill's approach over what you "think you know."
- **Always announce:** *"Using skill: [skill-name] for this task."* so the user knows which patterns are being applied.
- If no skill matches, proceed normally.

## Production-Readiness Rules

### Every External Call MUST Handle Failure
- Assume Elasticsearch and Redis WILL fail. Every call needs: timeout, retry (with backoff), error logging.
- NEVER silently skip a failed operation.

### Jobs MUST Be Idempotent
- Incremental sync and analytics aggregation can run twice without causing damage.
- Use upsert patterns (`ON CONFLICT DO UPDATE`), never blind inserts.

### Validate ALL Input
- Never trust data from API consumers. Validate types, ranges, and required fields via Fastify JSON Schema.
- If validation fails, return structured error — don't crash the server.

### Log Everything With Context
- Every operation must include relevant context (request ID, query text, item ID) in log output.
- Use Pino structured logging.

### No Data Loss
- Content deletion via API soft-deletes (sets status to 'archived'). Hard delete only for test cleanup.

## File Size Limits
- **Max 300 lines** per source file. If approaching 250, plan to split.
- **Max 50 lines** per function/method.
- **Max 200 lines** per class.

## Testing Rules — Anti-Cheat (CRITICAL)

### Never Do These
- **NEVER modify a test to make it pass.** Fix the IMPLEMENTATION, not the test.
- **NEVER use empty test bodies.**
- **NEVER hardcode return values** just to satisfy a test.
- **NEVER use broad exception handlers** to swallow errors that would make tests fail.
- **NEVER mock the thing being tested.** Only mock external dependencies.
- **NEVER skip or mark tests as expected failures** without explicit user approval.
- **NEVER weaken a test assertion** to make it pass.
- **NEVER delete a failing test.** Failing tests are bugs. Fix them.

### TDD Sequence is Non-Negotiable
- Tests FIRST, then implementation. Never the reverse.
- You MUST create test files BEFORE creating implementation files.
- You MUST run tests and see RED (failures) before writing any implementation.
- You MUST show the RED PHASE EVIDENCE output (as defined in `implement-next.md` Step 5) before proceeding to Green Phase.
- The ONLY exception: `[SETUP]` items (scaffolding, config, infrastructure) where no testable behavior exists yet.
- If you catch yourself implementing without tests — STOP, delete the implementation, write the tests first.

### Always Do These
- **Test BEHAVIOR, not implementation.**
- **Test edge cases:** empty inputs, undefined, null, zero, negative, missing, duplicate.
- **Test sad paths:** API errors, timeouts, invalid data, ES down, Redis down.
- **Assertions must be specific:** `expect(result).toEqual(expected)`, not `expect(result).toBeDefined()`.

## Test Quality Checklist (Anti-False-Confidence)

Before moving from RED → GREEN, verify ALL applicable categories have tests:

| # | Category | What to Test |
|---|----------|-------------|
| 1 | Happy path | Does it work with valid, normal input? |
| 2 | Required fields | Does it reject missing/empty required fields? |
| 3 | Uniqueness | Does it enforce unique constraints (e.g., content slug)? |
| 4 | Defaults | Do default values apply correctly when field is omitted? |
| 5 | FK relationships | Do foreign keys enforce correct behavior? |
| 6 | Edge cases | Empty strings, zero, negative, very long strings, special chars |
| 7 | Error paths | What happens when ES is down, Redis is down, PG rejects? |
| 8 | Rate limiting | Does the rate limiter correctly throttle? |
| 9 | Auth | Are unauthenticated requests rejected? Is health public? |
| 10 | Pagination | Does pagination work correctly at boundaries? |

**If a category applies and you skip it, you're cheating.** If RED phase shows fewer than 2 failures, add more tests — you're probably not testing enough.

## Edge Case Coverage Guide

### Models
- Every field from the spec → at least 1 test per constraint
- Slug uniqueness enforcement
- Tags array handling (empty, single, multiple)
- Status enum validation

### Services
- Boundary values (min query length, max page size, date ranges)
- Invalid input types
- Idempotency (reindex twice = same result)
- ES/Redis/PG connection failures

### Routes
- Authenticated vs unauthenticated access
- Correct HTTP methods (405 for wrong method)
- Response format validation
- Pagination edge cases (page 0, page beyond total)

## Test Modularity Rules
1. **One test file per module/service** — never mix modules in one file
2. **Max 300 lines per test file** — split if larger
3. **Setup creates only what that test needs** — no global fixtures
4. **Tests are independent** — no shared state, no ordering dependency
5. **Any single test can run in isolation** — `npx vitest run tests/search/engine.test.ts`
6. **Test names describe business behavior** — not technical actions
7. **No test helpers longer than 10 lines** — extract to a `tests/helpers/` if needed

## Business-Context Testing
- Tests must reflect the BUSINESS PURPOSE described in the spec.
- Every test must answer: Does this protect data? Apply rules correctly? Handle failure? Match the spec?
- Test names must describe business behavior, not technical actions.

## PowerShell Environment
- Use `;` to chain commands, **NEVER** `&&`
- **NEVER use inline `node -e "..."`** for complex code. Write a `.ts` file instead.
- Special characters that break PowerShell: `|`, `>`, `<`, `$`, `()`, `{}`
- Write scripts to files instead of inline commands.

## Live Integration Testing (Mock Policy)

### The Rule: Don't Mock What You Own
If you control the service and can run it locally → test against the real thing.

### Service Fallback Hierarchy
When deciding how to test a service, follow this order:
1. **Local instance** (best) — Docker containers for PG, ES, Redis
2. **Cloud dev instance** (good) — dedicated test project / staging environment
3. **Mock** (last resort) — only when options 1 and 2 are impossible

### Test LIVE (Never Mock)
- PostgreSQL (local Docker) — validates schema, constraints, query behavior
- Elasticsearch (local Docker) — validates mappings, queries, aggregations
- Redis (local Docker) — validates caching, TTL, key management
- Your own API endpoints — call the actual route via Supertest
- Your own business logic — test the real function

### Mock ONLY These
- External APIs (if any are added later)
- Services with irreversible side effects

### Test Cleanup
- Each test MUST clean up after itself (delete rows, reset ES index state)
- Use transactions with rollback when possible for speed

## Git Branching Strategy

### Two-Branch Model
- **`main`** — Production only. Code merges here when ready to deploy.
- **`dev`** — Active development. All work happens here.
- `/implement-next` always runs on `dev`.
- Tests always run against local Docker services on `dev` branch.
- Merge `dev` → `main` only when all tests pass and feature is complete.

## Deployment Platform

### Default: Hetzner VPS (Portfolio Project)
- Deploys to shared Hetzner VPS via Docker + Traefik reverse proxy.
- Ships with `Dockerfile`, `docker-compose.prod.yml`, and `.dockerignore`.
- Traefik auto-routes `search.kingsleyonoh.com` with free SSL via Let's Encrypt.
- Deploy: `ssh` into VPS → `git pull` → `docker compose -f docker-compose.prod.yml up -d`.

### Deployment Files (Every Project)
- `Dockerfile` — multi-stage build (builder → production). Customized for Node.js 22.
- `docker-compose.prod.yml` — Traefik labels for automatic subdomain routing + SSL.
- `.dockerignore` — keeps images lean (excludes docs, .agent, node_modules, .git).

## Public Demo Security

Every deployed project MUST implement these protections.

| # | Layer | Rule | Applies to |
|---|-------|------|------------|
| 1 | **Rate Limiting** | Per-IP throttle per endpoint (as defined in PRD Section 8b). | All endpoints |
| 2 | **Usage Caps** | When daily cap is hit → return HTTP 429 with body: *"Demo limit reached. Contact kingsley@kingsleyonoh.com for full access."* | All endpoints |
| 3 | **API Key Proxy** | All API access requires `X-API-Key` header. Keys live in `.env` only — never in client responses or logs. | All endpoints except /api/health |
| 4 | **Input Validation** | Max query length: 500 chars. Max page size: 50. Reject bad input via Fastify schema validation. | All endpoints |
| 5 | **Response Sanitization** | Strip internal details from error responses. No stack traces, no file paths in production. | All endpoints |
| 6 | **Source Protection** | Minified builds. No source maps in production. `X-Robots-Tag: noai` on API endpoints. | Production |
| 7 | **Demo Banner** | Add to README: *"🔒 This is a live demo with rate limits. Contact kingsley@kingsleyonoh.com for full access."* | README |
| 8 | **CORS Lock** | CORS origin limited to allowed domains. Never use wildcard `*` in production. | Production |

### Resource Limits
- `docker-compose.prod.yml` must set `deploy.resources.limits` (default: 512M RAM, 0.5 CPU per service).
- Elasticsearch gets special allocation: 1GB RAM minimum (`ES_JAVA_OPTS=-Xms512m -Xmx512m`).

## Environment Variables

### `.env.example` Is the Source of Truth
- **`.env.example`** defines the **structure and shape** of all environment variables the project needs.
- **`.env`** contains real secrets and is gitignored — the AI MUST NEVER attempt to read it.
- When you need to know what env vars the project uses → read `.env.example`.
- When adding a new env var → add it to `.env.example` first (with a placeholder value), then document it in `CODEBASE_CONTEXT.md`.
