---
name: fix-slowness-make-faster-skill
description: "Detect, diagnose, validate, and fix production slowness, blank pages, DB exhaustion, hot-row contention, bundle regressions, and Coolify/container misconfiguration using the proven Oulang runbook. Use when a site feels slow, login degrades, React does not mount, API TTFB rises, or infra and query tuning need validation."
---

# Fix Slowness Make Faster Skill

Use this skill when any AI agent is asked to investigate, detect, validate, or fix performance problems on `oulang.ai` or any similarly structured production app, with `samihalawa/2026-MANUS-oulang` (local checkout `/Users/samihalawa/git/PROJECTS_ON_PROCESS/2026-MANUS-oulang`) as the reference implementation.

The job is:

1. identify the failing layer first
2. run the verified diagnostics in the right order
3. apply the smallest real fix that matches the known failure pattern
4. validate with commands, logs, bundle checks, and runtime proof
5. prevent recurrence by checking the hard rules before finishing

This skill is operational, not a generic performance guide.

## When To Use

- blank white pages or React not mounting
- slow login, slow category feeds, or high API TTFB
- MySQL `1040 too many connections`
- `SHOW PROCESSLIST` entries with `System lock`
- Coolify application/container drift or duplicate services hitting the same DB
- large frontend bundle regressions, broken lazy loading, or missing eager loading on core routes
- runtime config bootstrapping that blocks app start
- hot-row contention from counters, impressions, clicks, or per-request writes
- validating whether prior performance fixes are still present

Do not use it for unrelated product bugs unless slowness, startup failure, or infrastructure load is part of the issue.

## Hard Rules

- Work in the real repo and real environment, not a mock reproduction.
- Start with diagnosis. Do not patch code before identifying the failing layer. Validate with commands before and after the fix.
- Run the diagnostic commands in order unless there is a strong reason not to.
- Do not assume one slow query explains the whole outage without checking for lock amplification, pool starvation, or abandoned DDL.
- During an active incident, never start schema-changing DDL such as `ALTER TABLE` or `CREATE INDEX` on the hot production table (not even speculatively because an index might help) unless the incident is explicitly a migration task. A cancelled client request does not guarantee the database stopped running it.
- Never treat client-side timeout wrappers as true DB cancellation. If the DB statement itself can keep running, verify and enforce a real statement timeout on the DB session too.
- Never let runtime config fetching block React mount.
- Never keep multiple active Coolify applications/containers attached to the same MySQL pool without an explicit connection budget.
- Never set DB `idleTimeout < 60s`.
- Never use `ORDER BY CASE WHEN` on hot MySQL paths.
- Never do synchronous high-frequency writes in the request path for counters or impressions.
- Never add Redis for sub-30s TTL caches unless you have measured that network RTT still wins.
- Core public routes such as Home and Category stay eager imported.
- Never assume an app is healthy because one top-level endpoint is fast: child homepage queries can still leave the visible surface broken. Never claim success from curl alone when the browser still shows skeletons after a fixed wait.

## Required First Pass

Before editing code, gather the current state:

1. current symptom and exact page or endpoint
2. MySQL process list and connection pressure
3. Coolify application, deployment, container, and routing state
4. public API timing baseline
5. deployed bundle hash and frontend artifact freshness
6. recent Coolify deployment/container logs and Cloudflare error spikes (Cloudflare analytics zone `7f04422b88f9b3264b2e9f4c2e28e51e` when edge errors or cache anomalies are suspected)
7. recent relevant commits touching runtime config, DB pool, listings, ads, auth, or route loading
8. visible browser proof when the symptom is "still loading", skeletons forever, blank sections or partial render: take a production screenshot after 5 seconds, verify whether the exact broken section is still a skeleton, spinner, or empty block, and do not stop at API timing while the browser still shows a broken surface

## Workflow

### 1. Identify The Failing Layer

| Symptom | Suspect |
|---|---|
| blank page / no React mount | DB exhaustion, runtime config or startup fetch blocking client bootstrap, bundle mismatch |
| slow login only / login regression | auth query lost index usage (shape, indexes) or added synchronous post-login write |
| API slow, frontend fast | query plan, locks, pool pressure, Coolify container concurrency |
| frontend slow, API fast | bundle size, eager vs lazy imports, hero image priority, blocking third-party scripts |
| mobile slowness after a refactor | bundle growth, eager third-party boot, broken route split |
| homepage partially renders, some sections stay on skeletons | slow child queries, TRPC batch coupling, missing server fallback, component retry behavior on non-critical home sections |
| `System lock` in MySQL | hot-row contention from per-request counter writes / synchronous increments |
| `1040 too many connections` or connection count near the DB limit | duplicate Coolify applications/containers or pool misuse; inspect immediately |

### 2. Run The Core Commands

Run in this order (the first block is the quick checklist):

```bash
# Quick checklist
mysql -e "SHOW PROCESSLIST" | head -30
curl -sS "$COOLIFY_BASE/api/v1/applications/$OULANG_COOLIFY_APP_UUID" \
  -H "Authorization: Bearer $COOLIFY_TOKEN" | jq '{uuid,name,status,fqdn,git_repository,git_branch}'
curl -w '\nTotal: %{time_total}s\nTTFB: %{time_starttransfer}s\n' -s -o /dev/null https://oulang.ai/api/trpc/categories.list
curl -s https://oulang.ai/ | grep -o 'index-[A-Za-z0-9_-]*\\.js' | head -1
curl -sS "$COOLIFY_BASE/api/v1/deployments?application_uuid=$OULANG_COOLIFY_APP_UUID" \
  -H "Authorization: Bearer $COOLIFY_TOKEN" | jq .

# MySQL health
mysql -e "SHOW VARIABLES LIKE 'wait_timeout'"
mysql -e "SHOW STATUS LIKE 'Threads_connected'"

# Index and schema checks
mysql -e "SHOW INDEX FROM users"
mysql -e "SHOW INDEX FROM listings"
mysql -e "SHOW INDEX FROM advertisements"

# All Coolify applications and full app state
curl -sS "$COOLIFY_BASE/api/v1/applications" \
  -H "Authorization: Bearer $COOLIFY_TOKEN" | jq .
curl -sS "$COOLIFY_BASE/api/v1/applications/$OULANG_COOLIFY_APP_UUID" \
  -H "Authorization: Bearer $COOLIFY_TOKEN" | jq .

# Local build and bundle validation
cd /Users/samihalawa/git/PROJECTS_ON_PROCESS/2026-MANUS-oulang
pnpm build 2>&1 | tail -20
NODE_OPTIONS="--max-old-space-size=4096" npx tsc --noEmit
```

If Redis health matters, validate it directly:

```bash
curl -s https://eminent-gnat-36495.upstash.io \
  -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN" \
  -d '["DBSIZE"]'
```

### 3. Validate Query Shape And Data Speed

For DB-related slowness:

- run `EXPLAIN` on the real query before changing it
- check whether `LOWER()` or other wrappers are disabling indexes
- check for JSON casts or broad `%term%` scans on hot keyword paths
- look for `ORDER BY CASE WHEN`
- look for N+1 reads in runtime config, ads, categories, listings, and auth
- look for synchronous writes on hot paths
- compare "small row count" assumptions against lock state and the actual process list; a query touching only a few thousand rows can still stall under metadata locks or pool starvation

```bash
mysql -e "EXPLAIN SELECT * FROM users WHERE email = 'user@example.com' LIMIT 1"
mysql -e "EXPLAIN SELECT * FROM users WHERE LOWER(email) = LOWER('user@example.com') LIMIT 1"
git log --oneline -20 | grep -i 'perf\\|query\\|fetch\\|runtime\\|auth\\|listing'
rg -n "ORDER BY CASE|LOWER\\(|bootstrapRuntimeConfig|getAllSettings|viewCount = viewCount \\+ 1|clickCount = clickCount \\+ 1" \
  /Users/samihalawa/git/PROJECTS_ON_PROCESS/2026-MANUS-oulang
```

### 4. Check Frontend Loading Path

When API timing is acceptable but the app still feels slow, verify:

- Home and Category routes are eager imported; non-core routes are lazy loaded
- hero images use `fetchpriority="high"` and `loading="eager"` where needed
- analytics, Stripe, and external scripts are deferred or user-triggered
- no runtime config fetch blocks React mount
- child homepage queries are not all coupled into one batched failure domain
- visibly broken non-critical sections have a timeout, stale fallback, or local expiry path instead of infinite skeletons
- retries are not keeping the broken surface in loading state forever

```bash
rg -n "React\\.lazy|lazy\\(|Suspense|fetchpriority|loading=\\\"eager\\\"|bootstrapRuntimeConfig|startTransition|Stripe" \
  /Users/samihalawa/git/PROJECTS_ON_PROCESS/2026-MANUS-oulang/client/src \
  /Users/samihalawa/git/PROJECTS_ON_PROCESS/2026-MANUS-oulang/vite.config.ts
```

For page-level audits, use Lighthouse CLI:

```bash
cd /Users/samihalawa/git/PROJECTS_ON_PROCESS/2026-MANUS-oulang
pnpm dlx lighthouse https://oulang.ai --view --preset=desktop
pnpm dlx lighthouse https://oulang.ai/category/<slug> --preset=mobile
```

If the environment uses another CLI such as "playhouse" by local convention, verify the exact binary first with `which playhouse` and `playhouse --help` before relying on it.

### 5. Apply The Fix Pattern That Matches

- missing indexes: add the index and rewrite the query to stay index-friendly
- slow login: remove `LOWER()` from indexed auth lookups; move non-critical timestamp writes off the critical path
- blank page from config: batch settings reads with `getAllSettings()`; add a hard client timeout and safe defaults; mount React regardless of config status
- homepage sidecar queries stuck:
  - unbatch the critical child queries if one slow home query can stall the visible group
  - add server timeout or stale fallback for non-core home data such as promo, assured-services, or teaser content
  - disable retries on visibly broken loaders when retrying keeps the UI in skeleton state
  - add a short local skeleton expiry for non-critical sections when the fallback content is acceptable
- connection exhaustion: stop redundant Coolify applications/containers after proving they are not serving an intended domain or worker role; keep only the intended web application active unless a deliberate connection budget exists
- metadata lock incident: inspect `SHOW PROCESSLIST` for verified long-running DDL or blocked writers before assuming the original slow query is still the primary blocker; only kill statements you have identified as the active lock source
- `System lock` on counters: replace per-request writes with in-memory buffering and timed flush; add client deduplication for repeated impressions
- large bundle: route-split non-core screens; keep Home and Category eager; remove blocking third-party bootstraps from initial render

### 6. Re-Validate After The Fix

After every real change:

```bash
NODE_OPTIONS="--max-old-space-size=4096" npx tsc --noEmit
pnpm build
curl -w '\nTotal: %{time_total}s\nTTFB: %{time_starttransfer}s\n' -s -o /dev/null https://oulang.ai/api/trpc/categories.list
curl -sS "$COOLIFY_BASE/api/v1/deployments?application_uuid=$OULANG_COOLIFY_APP_UUID" \
  -H "Authorization: Bearer $COOLIFY_TOKEN" | jq .
```

If the issue was frontend-visible, also verify on the real page with browser tooling. For homepage or feed incidents, use a fixed-wait browser proof: open the real production page, wait 5 seconds, capture a screenshot, and confirm the exact previously broken blocks render fallback or real content rather than skeletons.

## Known Good Targets

Treat these as the safe baseline unless newer verified evidence supersedes them:

```text
MySQL pool:
- connectionLimit=10
- maxIdle=2
- idleTimeout=300000

Cache:
- listingListCache: 15s in-memory only
- listingCountCache: 300s + Redis L2
- categoriesCache / regionsCache: 300s + Redis L2
- cachedPublicAdvertisements: 60s
- recommendedListingsCache: 30s

Ad writes:
- in-memory buffer
- flush every 5 seconds
- session deduplication
- atomic single-statement increment

Runtime config:
- single batch settings query
- hard timeout
- safe fallback defaults
- React mount must not wait indefinitely

Homepage resilience:
- critical child queries can be unbatched from the general TRPC batch when one slow query keeps visible blocks unresolved
- non-critical home sections degrade to fallback content instead of showing infinite skeletons
- client timeout wrappers alone are insufficient if the server query keeps running; pair them with a real DB statement timeout
```

## Finish State

A task using this skill is complete only when:

1. the failing layer is identified with evidence
2. the actual fix matches the known root-cause pattern
3. command-line validation proves improvement or restored stability; the critical endpoint or route is measurably faster or at least stable
4. local typecheck and build pass for code changes
5. deployment and runtime state are checked when production was touched: the deployed JS bundle hash is current, and any Coolify application/container change actually routed traffic to the intended deployment and domain
6. `SHOW PROCESSLIST` no longer shows the same pathological pattern, connection count is not drifting back toward the service limit, and no abandoned DDL or other long-running maintenance statement still holds production metadata locks
7. if the symptom was visible on the homepage, a 5-second production screenshot no longer shows the broken skeletons
8. the fix did not reintroduce lazy loading on core public routes or add a new sync write in the hot path
